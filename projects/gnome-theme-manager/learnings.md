# Learnings

Key technical takeaways from building **GNOME Theme Manager**:

## 1. GNOME Shell Extension Process Model (Shell vs. Prefs)
- Modern GNOME Shell extensions (45+) use standard ES Modules (`import` / `export default class`), split cleanly across two runtime contexts:
  - `extension.js` runs inside the **GNOME Shell process** (`Extension` from `resource:///org/gnome/shell/extensions/extension.js`) and must never import `Gtk` or `Adw`.
  - `prefs.js` runs in a separate **GTK 4 / libadwaita preferences process** (`ExtensionPreferences` from `resource:///org/gnome/Shell/Extensions/js/extensions/prefs.js`).
- A shared module (`lib.js`) using only `gi://Gio` and `gi://GLib` works cleanly in both processes, while GSettings acts as the reactive IPC layer between them.

## 2. Defensive GSettings Usage in GJS
- Always probe optional or version-specific schemas with `Gio.SettingsSchemaSource.get_default().lookup(id, true)` before constructing `new Gio.Settings({schema_id: id})`, otherwise missing optional extensions (like `user-theme`) crash at runtime.
- Schema keys also expose metadata: `schema.get_key('accent-color').get_range()` lets you read allowed enum values (`get_strv()`) dynamically instead of hardcoding them permanently.
- Always disconnect `Gio.Settings` signals and remove `GLib` timeout sources (`GLib.source_remove`) in `disable()` (and on `window` `close-request` in `prefs.js`) to avoid leaks across enable/disable cycles.

## 3. How GNOME Discovers Themes & Icons (GNOME Tweaks Rules)
- Theme and icon assets are searched across `$HOME` (`.icons`, `.themes`), `$XDG_DATA_HOME` (`GLib.get_user_data_dir()`), and `$XDG_DATA_DIRS` (`GLib.get_system_data_dirs()`).
- Each asset type has a distinct structural marker:
  - **Cursors:** `<base>/<name>/cursors` directory
  - **Icons:** `<base>/<name>/index.theme` containing `Directories=` (excluding `hicolor`)
  - **Shell themes:** `<base>/<name>/gnome-shell/gnome-shell.css`
  - **Legacy GTK themes:** `<base>/<name>/gtk-3.0/gtk.css` or `gtk-4.0/gtk.css`, plus built-in GTK3 themes (`Adwaita`, `Adwaita-dark`, `HighContrast`, `HighContrastInverse`)

## 4. GTK 4 & libadwaita Preferences Patterns
- `Adw.PreferencesPage`, `Adw.PreferencesGroup`, `Adw.ComboRow`, `Adw.ActionRow`, and `Adw.SwitchRow` eliminate boilerplate when building native GNOME settings UIs.
- `Gio.Settings.bind(...)` can bind both switch state (`DEFAULT`) and dependent row sensitivity (`GET`) declaratively in one line.
- `Gtk.FileDialog` (with `Gtk.FileFilter` and `Gio.ListStore`) replaces older GTK3 file chooser dialogs cleanly with async callbacks (`open_finish`).
- Dynamic per-widget styling in GTK 4 works neatly with `Gtk.CssProvider.load_from_string(...)` registered on `Gdk.Display.get_default()`.

## 5. GNOME 47+ `accent-color` & `color-scheme` Behavior
- `org.gnome.desktop.interface` `accent-color` was introduced in GNOME 47, which sets the floor for declared extension compatibility (`47`–`51`).
- `color-scheme` uses `'prefer-dark'` for dark mode and `'default'` for light mode—treating anything other than `'prefer-dark'` as `'light'` handles `'prefer-light'` and `'default'` consistently.
