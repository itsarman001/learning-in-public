# Challenges & Edge Cases

Technical constraints and edge cases addressed in the GNOME Theme Manager codebase.

## 1. Shell theme switching requires an external extension schema
- **Problem:** GNOME Shell does not expose a user-customizable Shell theme setting out of the box. Attempting to instantiate `new Gio.Settings({schema_id: 'org.gnome.shell.extensions.user-theme'})` when the **User Themes** extension is not installed throws/aborts in GLib.
- **Resolution:**
  - Added `schemaExists(id)` and `getSystemSettings(id)` in `lib.js` using `Gio.SettingsSchemaSource.get_default().lookup(id, true)` before creating `Gio.Settings`.
  - In `prefs.js`, when `org.gnome.shell.extensions.user-theme` is missing, the **Shell** `Adw.ComboRow` displays the subtitle: `Requires the User Themes extension (gnome-shell-extension-user-theme)`.
  - In `lib.js`, `applyProfile()` skips setting the shell theme if `user` is `null`.

## 2. Built-in GTK3 themes do not live on disk
- **Problem:** Scanning `~/.themes`, `$XDG_DATA_HOME/themes`, and `$XDG_DATA_DIRS/themes` for `gtk-3.0/gtk.css` or `gtk-4.0/gtk.css` misses built-in GTK3 themes compiled into GTK itself (`Adwaita`, `Adwaita-dark`, `HighContrast`, `HighContrastInverse`).
- **Resolution:** `listLegacyThemes()` in `lib.js` explicitly injects those four built-in names if they are not already in the scanned set, then sorts the combined list with `localeCompare`.

## 3. libadwaita (GTK4) apps ignore `gtk-theme`
- **Problem:** Modern GNOME / GTK4 applications built with `libadwaita` follow `color-scheme` and `accent-color` natively and ignore `org.gnome.desktop.interface gtk-theme`.
- **Resolution:** Documented clearly in the UI label (**Legacy Applications**) and `README.md` Known Limitations so users know `gtk-theme` targets GTK3 / legacy applications.

## 4. Overnight Auto Mode schedules (`dark-time < light-time`) & equal times
- **Problem:** A naive `t >= light && t < dark` check breaks if a user sets e.g. `light-time = 08:00` and `dark-time = 06:00` (or swaps them in an inverted schedule), and equal times (`light === dark`) have no unambiguous active period.
- **Resolution:** `_scheduledMode()` in `extension.js` handles all three cases:
  - `light === dark` → returns `null` (no switch).
  - `light < dark` → `'light'` when `t >= light && t < dark`, else `'dark'`.
  - `dark < light` → `'dark'` when `t >= dark && t < light`, else `'light'`.

## 5. Preserving manual switches & catching up after suspend
- **Problem:** Continuous polling would fight manual dark/light toggles in Quick Settings, while one-shot timers scheduled for a target timestamp can drift or miss triggers when the system suspends.
- **Resolution:** A `20 s` `GLib.timeout_add_seconds` interval checks `_scheduledMode()` against `_lastPeriod` and only switches `color-scheme` when the mode crosses a boundary (`mode && mode !== this._lastPeriod`). That leaves manual mid-period overrides untouched and automatically catches up within 20 seconds after waking from suspend.

## 6. Live Preview wallpaper when profile Background is "Unchanged"
- **Problem:** If a user leaves `light-background` or `dark-background` empty (`''`), the preview widget would render blank even though GNOME already has a desktop wallpaper set.
- **Resolution:** `Preview.update()` in `prefs.js` falls back to reading `org.gnome.desktop.background` (`picture-uri` for light, `picture-uri-dark` for dark) and resolves its local path via `Gio.File.new_for_uri(uri).get_path()`, verifying existence with `GLib.file_test(..., GLib.FileTest.EXISTS)`.

## 7. Wayland extension reload cycle
- **Problem:** On Wayland, GNOME Shell runs inside the compositor session and caches loaded extension JS modules and compiled schemas until the user logs out and back in.
- **Resolution:** Documented the reload matrix in `README.md`: `prefs.js` reloads by reopening Preferences, while `extension.js`, `lib.js`, `metadata.json`, and `.gschema.xml` changes require re-login (after running `glib-compile-schemas` / `./install.sh`).

## 8. Project rename cleanup (`auto-theme-switcher` → `gnome-theme-manager`)
- **Context (from git history):** Earlier baseline commits (`19ee142`, `6696b8c`) used `org.gnome.shell.extensions.auto-theme-switcher.gschema.xml` and `image.png`. Before the initial release commit (`4b90395`), the schema, screenshot, metadata, and install target were renamed to `gnome-theme-manager`.
- **Leftover note:** `prefs.js` still uses `ats-preview-*`, `ats-wall-*`, `ats-dot-*`, and `ats-card-*` CSS class prefixes (`ats` = Auto Theme Switcher) for its dynamic `Gtk.CssProvider` styling—functional and scoped to the preview widget, though worth knowing when reading `prefs.js`.
