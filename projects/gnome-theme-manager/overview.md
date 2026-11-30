# GNOME Theme Manager

**Status:** Initial release (`main`) | **Stack:** GJS (ES Modules), GNOME Shell 47–51, GTK 4, libadwaita (`Adw`), Gio/GSettings, GLib | **Repo:** [github.com/itsarman001/gnome-theme-manager](https://github.com/itsarman001/gnome-theme-manager) | **License:** GPL-2.0-or-later

A GNOME Shell extension (`gnome-theme-manager@itsarman001`) that applies a saved theme profile whenever GNOME switches between **light** and **dark** mode—whether triggered manually from Quick Settings / GNOME Settings or automatically on a system-clock schedule.

![GNOME Theme Manager preferences preview](./gnome-theme-manager.png)

## Why I built this

GNOME's built-in light/dark toggle switches `color-scheme` (and libadwaita appearance), but it does not automatically swap accent colors, wallpapers, icon packs, cursor themes, GNOME Shell themes, or legacy GTK3 themes together as a cohesive profile. GNOME Theme Manager bridges that gap with separate **Light** and **Dark** profiles plus an optional **Auto Mode** time scheduler.

## Features

Each of the **Light** and **Dark** tabs in Preferences stores an independent profile:

| Setting | Target GSettings / Behavior |
|---|---|
| **Preview** | Live card + wallpaper preview (`Gtk.Overlay` + `Gtk.Picture`) of the chosen profile (display only) |
| **Accent Color** | `org.gnome.desktop.interface` → `accent-color` |
| **Background** | `org.gnome.desktop.background` → `picture-uri` and `picture-uri-dark` |
| **Cursor** | `org.gnome.desktop.interface` → `cursor-theme` |
| **Icons** | `org.gnome.desktop.interface` → `icon-theme` |
| **Shell** | `org.gnome.shell.extensions.user-theme` → `name` (requires the User Themes extension) |
| **Legacy Applications** | `org.gnome.desktop.interface` → `gtk-theme` (GTK3 / legacy apps) |

- Every profile field supports an **Unchanged** option (stored as `''`) so the extension only touches the settings you explicitly configure.
- **Shell** also offers a **Default** option (`__default__`), which clears `user-theme` back to GNOME Shell's built-in theme.
- The **Auto Mode** tab provides an enable toggle plus **Light Theme Switch Time** (`light-time`) and **Dark Theme Switch Time** (`dark-time`) based on the local system clock.

## When profiles are applied

1. **At login** — `enable()` enforces the schedule (if Auto Mode is on) and queues applying the active mode's profile.
2. **On color-scheme changes** — reacting to `changed::color-scheme` on `org.gnome.desktop.interface` (from Quick Settings, GNOME Settings, or Auto Mode).
3. **When editing preferences** — changes to extension settings trigger a debounced (`400 ms`) re-apply of the current mode, and schedule key edits immediately re-enforce the schedule.
4. **On schedule boundary crossings** — a `20 s` timer checks the local clock and switches `color-scheme` only when crossing from one scheduled period into another (preventing manual overrides from being reverted mid-period, while still catching up after suspend/resume).

## Documentation index

- [Requirements](./requirements.md) — Functional scope, platform compatibility, and theme lookup rules
- [Architecture](./architecture.md) — Process model, GSettings schema, module breakdown, and flow diagrams
- [Decisions](./decisions.md) — Design choices and trade-offs observed in the implementation
- [Challenges](./challenges.md) — Platform constraints, edge cases, and quirks handled
- [Learnings](./learnings.md) — Key takeaways from building a GNOME Shell 47–51 extension
- [Changelog](./changelog.md) — Dated development and documentation log

## Quick start (local install)

```bash
git clone https://github.com/itsarman001/gnome-theme-manager.git
cd gnome-theme-manager
./install.sh
```

Log out and back in (required on Wayland), then enable and open preferences:

```bash
gnome-extensions enable gnome-theme-manager@itsarman001
gnome-extensions prefs gnome-theme-manager@itsarman001
```

Inspect runtime logs in GNOME Shell:

```bash
journalctl -f -o cat /usr/bin/gnome-shell
```

## Known limitations

- **Shell theme switching** is a no-op unless the [User Themes](https://extensions.gnome.org/extension/19/user-themes/) extension (`org.gnome.shell.extensions.user-theme`) is installed and enabled.
- **GTK4 / libadwaita apps** follow `color-scheme` and `accent-color` automatically, but ignore custom `gtk-theme` values; only GTK3 / legacy applications use `gtk-theme`.
- **Wayland reloads** — changes to `extension.js`, `lib.js`, `metadata.json`, or the compiled GSettings schema require logging out and back in; changes to `prefs.js` only require reopening the preferences window.
