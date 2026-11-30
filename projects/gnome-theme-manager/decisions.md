# Decisions

Design decisions inferred directly from the implementation in `extension.js`, `lib.js`, `prefs.js`, `install.sh`, and the GSettings schema.

## 1. Empty string (`''`) as "Unchanged" + sentinel `'__default__'` for Shell theme
- **Context:** Users may only want to swap wallpaper and accent color between light and dark modes while leaving icons, cursor, or GTK themes alone. However, `org.gnome.shell.extensions.user-theme` uses `''` to mean GNOME Shell's built-in default theme.
- **Decision:** Store `''` across all 12 profile keys (`light-*` / `dark-*`) to mean **Unchanged** (skip writing the target key), and introduce `SHELL_DEFAULT = '__default__'` in `lib.js` to distinguish *"reset Shell theme to GNOME's default"* from *"do not touch Shell theme"*.
- **Trade-off:** Clean schema using plain string keys without parallel boolean "override" flags per setting.

## 2. Boundary-crossing schedule (`_tick()` + `_lastPeriod`) instead of continuous enforcement
- **Context:** If a periodic timer constantly forced `color-scheme` to match the clock, any manual toggle in GNOME Quick Settings would be reverted within seconds.
- **Decision:** Separate `_enforceSchedule()` (runs at login and when Auto Mode settings are edited) from `_tick()` (runs every `20 s`). `_tick()` tracks `_lastPeriod` and only writes `color-scheme` when `_scheduledMode()` transitions across a boundary (`mode !== this._lastPeriod`).
- **Outcome:** Manual overrides mid-period stay intact until the next scheduled transition, and waking from suspend after missing a boundary still triggers a catch-up switch on the next tick.

## 3. `400 ms` debounce on profile application (`_queueApply`)
- **Context:** Changing multiple settings rapidly in Preferences (or changing schedule keys alongside `color-scheme`) emits multiple GSettings `changed` signals in quick succession.
- **Decision:** Coalesce calls in `_queueApply()` with `GLib.timeout_add(..., 400, ...)` instead of applying synchronously on every `changed` event.
- **Outcome:** Reduces redundant GSettings reads/writes and prevents Shell UI stutter when adjusting spin buttons or switching tabs/options rapidly.

## 4. Guarded writes (`gs.get_string(key) !== value`)
- **Context:** Writing identical values to `org.gnome.desktop.interface` or `org.gnome.desktop.background` can still emit change notifications in desktop components.
- **Decision:** Both `_setColorScheme()` in `extension.js` and `set()` / shell application in `lib.js` check the current value first and skip `set_string` if unchanged.
- **Outcome:** Avoids feedback loops and unnecessary desktop redraws when only one or two profile fields differ.

## 5. Setting both `picture-uri` and `picture-uri-dark` for wallpaper
- **Context:** GNOME stores separate wallpaper keys for light (`picture-uri`) and dark (`picture-uri-dark`) modes.
- **Decision:** When applying a profile's `background`, `applyProfile()` writes the same URI to both `picture-uri` and `picture-uri-dark`.
- **Why:** Ensures the selected profile wallpaper displays reliably regardless of how GNOME resolves the active color scheme, because GNOME Theme Manager itself owns the per-mode wallpaper distinction in `light-background` vs `dark-background`.

## 6. Dynamic `accent-color` schema lookup with fallback
- **Context:** `accent-color` was added in GNOME 47 and its allowed enum values live in `org.gnome.desktop.interface`.
- **Decision:** `listAccents()` inspects `Gio.SettingsSchemaSource.get_default().lookup('org.gnome.desktop.interface', true)` and reads the key's `get_range()` variant dynamically, falling back to `FALLBACK_ACCENTS` (9 standard Adwaita colors) if unavailable.
- **Outcome:** Forward-compatible if GNOME adds or modifies accent names, without failing in older or non-standard environments.

## 7. Shared `lib.js` with zero UI imports
- **Context:** GNOME Shell (`extension.js`) and Extension Preferences (`prefs.js`) run in separate processes; importing `Gtk` or `Adw` inside the GNOME Shell process is prohibited/unsafe.
- **Decision:** Keep `lib.js` strictly limited to `gi://Gio` and `gi://GLib`, exporting `applyProfile()`, `schemaExists()`, `getSystemSettings()`, `list*()`, `SHELL_DEFAULT`, and `ACCENT_HEX` for both entry points.

## 8. Preserving missing themes in `comboRow` as `<name> (not found)`
- **Context:** A user might uninstall a cursor/icon/GTK/Shell theme while its name is still saved in GSettings.
- **Decision:** If `cur !== ''` and is missing from the scanned entries, `comboRow()` appends `{label: `${cur} (not found)`, value: cur}` instead of resetting `selected` to index `0` ("Unchanged").
- **Outcome:** Prevents opening Preferences from silently wiping a saved profile setting.

## 9. Local `install.sh` deployment instead of Meson/Makefile build
- **Context:** All source files are plain ES modules with a single XML GSettings schema.
- **Decision:** Keep the repository flat (source files in the root) and use a 14-line Bash script (`install.sh`) to copy files to `~/.local/share/gnome-shell/extensions/gnome-theme-manager@itsarman001/` and run `glib-compile-schemas`.
