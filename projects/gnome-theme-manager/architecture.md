# Architecture

## Tech Stack

- **Language / Runtime:** JavaScript (ES Modules) on GJS (GNOME JavaScript)
- **Extension API:** GNOME Shell `Extension` (`extension.js`) and `ExtensionPreferences` (`prefs.js`) for GNOME Shell 47–51
- **UI Toolkit (Preferences):** GTK 4 (`Gtk`) + libadwaita (`Adw`) + `Gdk`
- **System Integration:** `Gio.Settings` (GSettings), `Gio.File`, `GLib` timers and `GLib.DateTime`
- **Packaging / Install:** Bash installer (`install.sh`) + `glib-compile-schemas`

## Repository Structure

```text
gnome-theme-manager/
├── extension.js                 # Shell-process lifecycle, signal listeners, debounce & 20s schedule timer
├── prefs.js                     # Preferences process UI (Light, Dark, Auto Mode pages + live Preview)
├── lib.js                       # Shared ESM helpers: schema lookup, XDG theme scanning, applyProfile()
├── metadata.json                # Extension UUID, compatible Shell versions (47-51), schema ID
├── install.sh                   # Copies files to ~/.local/share/gnome-shell/extensions/ & compiles schemas
├── gnome-theme-manager.png      # Preferences UI screenshot
├── LICENSE                      # GPL-2.0-or-later
├── README.md                    # Usage, install, and development guide
└── schemas/
    └── org.gnome.shell.extensions.gnome-theme-manager.gschema.xml
```

## Process Separation & Component Diagram

GNOME Shell runs `extension.js` inside the **compositor / Shell process**, while `prefs.js` runs in a separate **GTK 4 / Adwaita preferences process**. Both communicate indirectly via **GSettings** (`org.gnome.shell.extensions.gnome-theme-manager`) and share pure helper logic from `lib.js` (keeping `Adw`/`Gtk` imports strictly inside `prefs.js`).

```mermaid
flowchart TD
    subgraph PrefsProcess["Preferences Process (GTK 4 / Adw)"]
        PREFS["prefs.js<br/>GnomeThemeManagerPrefs"]
        PREVIEW["Preview Widget<br/>Gtk.Overlay + Gtk.CssProvider"]
        PREFS --> PREVIEW
    end

    subgraph Shared["Shared ES Module"]
        LIB["lib.js<br/>scan(), list*(), applyProfile()"]
    end

    subgraph GSettings["GSettings"]
        EXT_GS[("org.gnome.shell.extensions.<br/>gnome-theme-manager")]
        IFACE_GS[("org.gnome.desktop.interface<br/>color-scheme, accent-color,<br/>cursor-theme, icon-theme, gtk-theme")]
        BG_GS[("org.gnome.desktop.background<br/>picture-uri, picture-uri-dark")]
        USER_GS[("org.gnome.shell.extensions.<br/>user-theme (optional)<br/>name")]
    end

    subgraph ShellProcess["GNOME Shell Process"]
        EXT["extension.js<br/>GnomeThemeManager"]
        TIMER["GLib 20s Timer (_tick)<br/>+ 400ms Debounce (_queueApply)"]
        EXT --> TIMER
    end

    PREFS -->|imports| LIB
    EXT -->|imports| LIB
    PREFS <-->|read / write| EXT_GS
    EXT -->|listens changed| EXT_GS
    EXT <-->|reads & sets color-scheme| IFACE_GS
    LIB -->|writes profile| IFACE_GS
    LIB -->|writes wallpaper URI| BG_GS
    LIB -->|writes shell theme| USER_GS
    PREVIEW -. fallback wallpaper read .-> BG_GS
```

## Runtime Data Flow

```mermaid
sequenceDiagram
    participant Clock as GLib 20s Timer
    participant Ext as extension.js
    participant Iface as org.gnome.desktop.interface
    participant Lib as lib.js (applyProfile)
    participant Targets as interface / background / user-theme

    Note over Ext: enable() at login
    Ext->>Ext: _enforceSchedule()
    Ext->>Ext: _queueApply() (400ms debounce)

    loop Every 20 seconds
        Clock->>Ext: _tick()
        Ext->>Ext: _scheduledMode() vs _lastPeriod
        alt Boundary crossed
            Ext->>Iface: set color-scheme ('prefer-dark' or 'default')
            Iface-->>Ext: changed::color-scheme
            Ext->>Ext: _queueApply()
        end
    end

    Note over Ext,Targets: 400ms debounce fires
    Ext->>Iface: read color-scheme ('prefer-dark' -> 'dark', else 'light')
    Ext->>Lib: applyProfile(settings, mode)
    Lib->>Targets: write non-empty keys if value changed
```

## GSettings Schema

Defined in [org.gnome.shell.extensions.gnome-theme-manager.gschema.xml](file:///home/arman/Projects/playground/gnome-theme-manager/schemas/org.gnome.shell.extensions.gnome-theme-manager.gschema.xml) under schema ID `org.gnome.shell.extensions.gnome-theme-manager`:

| Key pattern | Type | Default | Purpose |
|---|---|---|---|
| `light-accent`, `dark-accent` | `s` | `''` | Accent color name (e.g., `blue`, `teal`), or `''` for Unchanged |
| `light-background`, `dark-background` | `s` | `''` | Local filesystem path to wallpaper image |
| `light-cursor`, `dark-cursor` | `s` | `''` | Cursor theme directory name |
| `light-icons`, `dark-icons` | `s` | `''` | Icon theme directory name |
| `light-shell`, `dark-shell` | `s` | `''` | Shell theme name, `'__default__'`, or `''` for Unchanged |
| `light-legacy`, `dark-legacy` | `s` | `''` | GTK3 / legacy application theme name |
| `auto-enabled` | `b` | `false` | Enables or disables time-based Auto Mode |
| `light-time` | `s` | `'07:00'` | 24-hour local switch time for light mode (`HH:MM`) |
| `dark-time` | `s` | `'19:00'` | 24-hour local switch time for dark mode (`HH:MM`) |

## Module Breakdown

### 1. `extension.js` (Shell Process)
- **`enable()` / `disable()`**: Acquires extension settings and `org.gnome.desktop.interface`, connects `changed::color-scheme` and extension `changed` signals, starts the `20 s` `GLib.timeout_add_seconds` loop, and cleanly removes sources and disconnects signals on disable.
- **`_queueApply()`**: Debounces `applyProfile(this._settings, this._currentMode())` by `DEBOUNCE_MS = 400`, wrapping execution in `try/catch` so errors log to `journalctl` without crashing Shell.
- **`_scheduledMode()`**: Computes current minute-of-day via `GLib.DateTime.new_now_local()`.
  - Returns `null` if `light-time === dark-time`.
  - Normal range (`light < dark`): `'light'` when `light <= t < dark`, otherwise `'dark'`.
  - Overnight range (`dark < light`): `'dark'` when `dark <= t < light`, otherwise `'light'`.
- **`_enforceSchedule()` vs `_tick()`**: `_enforceSchedule()` runs at login and when schedule settings change, unconditionally syncing `_lastPeriod` and `color-scheme`. `_tick()` only updates `color-scheme` when `mode !== this._lastPeriod`, preserving manual overrides made mid-period.

### 2. `lib.js` (Shared Helpers)
- **Schema helpers**: `schemaExists(id)` inspects `Gio.SettingsSchemaSource.get_default().lookup(id, true)` before constructing `Gio.Settings`, preventing crashes if optional schemas (such as `user-theme`) or newer keys (`accent-color`) are missing.
- **Directory scanning**: `scan(bases, test)` walks user and system XDG directories in priority order, deduplicating with a `Set` and sorting via `localeCompare`.
- **Listing functions**: `listAccents()`, `listCursorThemes()`, `listIconThemes()`, `listShellThemes()`, `listLegacyThemes()`.
- **`applyProfile(settings, mode)`**:
  - Converts wallpaper paths to `file://` URIs via `Gio.File.new_for_path(wall).get_uri()` and updates both `picture-uri` and `picture-uri-dark`.
  - Translates `SHELL_DEFAULT` (`'__default__'`) to `''` for `org.gnome.shell.extensions.user-theme` `name`.

### 3. `prefs.js` (Preferences UI)
- **`GnomeThemeManagerPrefs`**: Extends `ExtensionPreferences`, opens a `600×860` window with three `Adw.PreferencesPage` tabs (**Light**, **Dark**, **Auto Mode**).
- **`Preview`**: Renders a rounded `Gtk.Overlay` containing a `Gtk.Picture` (`ContentFit.COVER`, `height_request: 200`) and a translucent dark overlay card styled dynamically via `Gtk.CssProvider` using `ACCENT_HEX`.
- **`comboRow()`**: Binds `Adw.ComboRow` to a GSettings string key; injects a `<cur> (not found)` option if the persisted theme is missing from disk.
- **Wallpaper picker**: `Gtk.FileDialog` with an `image/*` `Gtk.FileFilter` starting in `DIRECTORY_PICTURES`, paired with a clear (`edit-clear-symbolic`) button.
- **Auto Mode page**: `Adw.SwitchRow` bound to `auto-enabled` (`Gio.SettingsBindFlags.DEFAULT`) plus two custom `HH:MM` vertical `Gtk.SpinButton` rows whose `sensitive` property is bound to `auto-enabled`.
