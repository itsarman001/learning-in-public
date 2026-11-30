# Requirements

## Platform & Environment Requirements

- **GNOME Shell:** Versions `47`, `48`, `49`, `50`, `51` (declared in `metadata.json`; minimum 47 because `org.gnome.desktop.interface accent-color` was introduced in GNOME 47).
  - Tested on **Fedora Workstation with GNOME 51**; versions 47–50 are declared compatible but untested.
- **Runtime:** GJS with ES Module (`import`) support, GTK 4, and `libadwaita` (`Adw`) for the preferences window.
- **Schema compilation tool:** `glib-compile-schemas` (invoked by `install.sh` to compile `schemas/org.gnome.shell.extensions.gnome-theme-manager.gschema.xml`).
- **Optional dependency:** [User Themes](https://extensions.gnome.org/extension/19/user-themes/) (`gnome-shell-extension-user-theme` on Fedora), required only if switching GNOME Shell themes via `org.gnome.shell.extensions.user-theme`.

## Functional Requirements

### 1. Independent Light & Dark Profiles

Each mode (`light` and `dark`) must store its own independent profile in GSettings (`org.gnome.shell.extensions.gnome-theme-manager`):

- **Accent Color** (`light-accent` / `dark-accent`)
- **Background** (`light-background` / `dark-background`)
- **Cursor** (`light-cursor` / `dark-cursor`)
- **Icons** (`light-icons` / `dark-icons`)
- **Shell** (`light-shell` / `dark-shell`)
- **Legacy Applications** (`light-legacy` / `dark-legacy`)

### 2. Non-destructive "Unchanged" Semantics

- Every setting defaults to `''` (**Unchanged**).
- Empty settings must never overwrite the user's current GNOME configuration.
- For **Shell**, a distinct **Default** option (`__default__`) must reset `org.gnome.shell.extensions.user-theme` `name` to `''` without treating it as "Unchanged".

### 3. Theme & Asset Discovery

Asset scanning in `lib.js` follows standard GNOME Tweaks conventions across user and system data directories:

| Asset type | Search bases | Detection rule |
|---|---|---|
| **Accent colors** | `org.gnome.desktop.interface` schema range | Reads enum range of `accent-color`; falls back to 9 built-in colors (`blue`, `teal`, `green`, `yellow`, `orange`, `red`, `pink`, `purple`, `slate`) |
| **Cursor themes** | `~/.icons`, `$XDG_DATA_HOME/icons`, `$XDG_DATA_DIRS/icons` | Subdirectory contains a `cursors/` directory |
| **Icon themes** | `~/.icons`, `$XDG_DATA_HOME/icons`, `$XDG_DATA_DIRS/icons` | Subdirectory is not `hicolor` and `index.theme` contains `Directories=` |
| **Shell themes** | `~/.themes`, `$XDG_DATA_HOME/themes`, `$XDG_DATA_DIRS/themes` | Subdirectory contains `gnome-shell/gnome-shell.css` |
| **Legacy GTK themes** | `~/.themes`, `$XDG_DATA_HOME/themes`, `$XDG_DATA_DIRS/themes` | Subdirectory contains `gtk-3.0/gtk.css` or `gtk-4.0/gtk.css`, plus built-in GTK3 themes (`Adwaita`, `Adwaita-dark`, `HighContrast`, `HighContrastInverse`) |
| **Wallpapers** | File chooser (`Gtk.FileDialog`) | Filtered to `image/*` MIME types, defaulting to `XDG_PICTURES_DIR` |

### 4. Profile Application Triggers

- Apply active mode's profile on extension `enable()` (session login).
- Apply active mode's profile whenever `org.gnome.desktop.interface` `color-scheme` changes (`prefer-dark` → `dark`, otherwise `light`).
- Debounce profile application (`400 ms`) so rapid preference edits or simultaneous key updates coalesce cleanly.
- Skip writing to a target GSettings key if its value already matches the target value.

### 5. Auto Mode Scheduling

- Toggleable via `auto-enabled` (boolean, default `false`).
- Configurable `light-time` (default `'07:00'`) and `dark-time` (default `'19:00'`) in `HH:MM` 24-hour format using the local system clock (`GLib.DateTime.new_now_local()`).
- Must support both daytime schedules (`light-time < dark-time`) and inverted/overnight schedules (`dark-time < light-time`), while treating `light-time === dark-time` as a no-op (`null`).
- Must enforce the schedule on login (`enable()`) and whenever schedule keys change, then only switch on boundary crossings during periodic `20 s` ticks so mid-period manual switches in Quick Settings are preserved.
- Must catch up cleanly after system suspend/resume.

### 6. Preferences UI (`prefs.js`)

- Three tabs inside a `600×860` `Adw.PreferencesWindow`: **Light**, **Dark**, and **Auto Mode**.
- Live `Preview` widget on **Light** and **Dark** tabs displaying wallpaper (falling back to GNOME's current `picture-uri` / `picture-uri-dark` if set to Unchanged), accent color indicator dot, and active theme names.
- Graceful handling of missing themes: if a saved theme name is no longer installed on disk, keep it selectable as `<name> (not found)` rather than resetting the setting.
- Display a helpful subtitle on the **Shell** row when `org.gnome.shell.extensions.user-theme` is not installed.
- Disable time-picker rows when `auto-enabled` is `false`.
