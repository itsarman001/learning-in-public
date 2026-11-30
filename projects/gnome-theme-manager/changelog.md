# Changelog

Dated development and documentation log for **GNOME Theme Manager**, derived from the project's Git history and workspace updates.

---

## Nov 22, 2026 - Repository Repurposed
- Cleaned up an earlier Vue/Notely playground template (`afc3a97`) to reuse the repository for the GNOME Shell extension.

## Nov 23, 2026 - Initial Implementation & Rename (`gnome-theme-manager`)
- **Initial extension implementation** (early baseline commits `19ee142` / `6696b8c`, originally under `auto-theme-switcher` schema naming):
  - Implemented `extension.js` with `color-scheme` listener, `400 ms` debounced profile application, and `20 s` boundary-crossing schedule timer.
  - Implemented `lib.js` with XDG theme/icon/cursor/shell/legacy scanning, dynamic `accent-color` schema range lookup, and `applyProfile()`.
  - Implemented `prefs.js` with **Light**, **Dark**, and **Auto Mode** tabs, `Preview` overlay widget, `Gtk.FileDialog` wallpaper picker, and `HH:MM` spin-button schedule rows.
  - Added `install.sh` and GSettings XML schema.
- **Initial release commit (`4b90395`) — GNOME Theme Manager:**
  - Finalized project identity as `gnome-theme-manager@itsarman001` (`metadata.json`, `org.gnome.shell.extensions.gnome-theme-manager.gschema.xml`, `gnome-theme-manager.png`).
  - Added `README.md` (with GNOME 47–51 compatibility notes, tested on Fedora Workstation with GNOME 51), `.gitignore`, and `GPL-2.0-or-later` `LICENSE`.

## Dec 1, 2026 - Project Documentation in Knowledge Base
- Documented the project into `learning-in-public/projects/gnome-theme-manager/` (`overview.md`, `requirements.md`, `architecture.md`, `decisions.md`, `challenges.md`, `learnings.md`, `changelog.md`) and added the preferences screenshot (`gnome-theme-manager.png`).
