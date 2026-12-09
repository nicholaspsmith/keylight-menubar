# Changelog

Every push to `main` is a release. Before pushing, add a `## [X.Y.Z] - YYYY-MM-DD`
section at the top with `- ` entries (minor for features, patch for fixes); if an
`## [Unreleased]` section is waiting, turn it into that section. GitHub tags it
and publishes the section as the release notes; a push or pull request
without one is refused (`[no release]` in the tip commit is the only exception).
Versions follow [Semantic Versioning](https://semver.org/). The full rule:
[StatusItemKit — Releases](https://github.com/nicholaspsmith/StatusItemKit#releases-every-push-is-one).

## [1.23.1] - 2026-12-09

- Updated StatusItemKit to 0.40.1
- Nothing noticeable in KeyLight.

## [1.23.0] - 2026-11-10

- Updated StatusItemKit to 0.40.0
- `IconTilePicker` can space its tiles evenly: given a `columnWidth` (`IconTilePicker.columnWidth(for:)` spreads them across the form) each tile sits in a column of that width whatever its name, and a long name shrinks slightly to fit instead of being cut off.

## [1.22.0] - 2026-11-10

- Updated StatusItemKit to 0.39.0
- New `MeterColor.healthAdaptive` (and `healthOnDark`): the usage ramp for a menu's bars and text. It is bright on a dark menu and deep on a light one, so it reads on both.
- The owl's pupils stand out from his eyes at every usage. The green-to-red ramp is now a brighter green (`#00860B`) deepening through orange to a strong red (`#A50000`), in place of a light orange-red that washed out against a tired, pink eye.

## [1.21.2] - 2026-11-03

- Updated StatusItemKit to 0.38.4
- A folding menu section with read-only rows (Battery Stats) no longer widens the menu when it opens. The menu starts just wide enough for the section's longest line, so its width stays the same whether the section is open or folded.

## [1.21.1] - 2026-11-03

- Updated StatusItemKit to 0.38.3
- Fixed a bug where clicking a folding menu heading did nothing in menus that auto-enable their items.

## [1.21.0] - 2026-11-03

- The status dot in the keep-open menu now aligns with other items instead of shifting the title to the right.
- Long menu rows with a status dot are no longer clipped at the end.
- The Settings submenu has been replaced by a standard Preferences window (⌘,) with a grouped form layout.
- Selecting an option in the keep-open menu no longer closes the menu, allowing for easier multiple selections.
- Menu sections can now be folded away using a chevron heading.
- Read-only information rows in the menu are now always displayed in grey text.

## [1.20.0] - 2026-11-03

- KeyLight Preferences now matches Mac Daddy's and the other Menumon apps' window: a grouped form with General first (Start at Login, Function Keys on Other Keyboards), then the backlight shortcuts and the Menu Bar Icon tiles, with the version centred at the foot. Esc or ⌘W closes it.
- The Menu Bar Icon tiles show each style as it looks in a dark menu bar.
- Picking a Backlight Timeout moves the tick and leaves the menu open; only Quit and the "…" items close it.
- Rows you can't click (backlight unavailable, lid closed) draw grey, and the timeouts grey out when there is no backlight to time out.
- A shortcut recording left running stops when the Preferences window closes.

## [1.19.0] - 2026-11-02

- Holding modifier keys like ⌘⌥ now registers correctly for navigation keys (arrows, Home, End, Page Up, Page Down, Forward Delete, Help) without requiring the fn key.
- The Apollo Monitor icon in the menu bar now displays the current level in grey when Accessibility permissions are missing or the engine is unreachable, instead of going dark.

## [1.18.0] - 2026-11-02

### Changed

- The icon picker moves from the menu's Icon ▸ into the Preferences window, as Menu Bar Icon: one tile per style (Key, Gauge, Arc, Pie, Wedge), each previewing itself. The menu is now the slider, Backlight Timeout ▸, Preferences… and Quit KeyLight

## [1.17.0] - 2026-11-02

- No user-visible changes.

## [1.16.0] - 2026-11-02

### Changed

- The Settings submenu is gone. The menu is now the slider, then Backlight Timeout ▸, Preferences… (⌘,), Icon ▸ and Quit KeyLight
- Function Keys on Other Keyboards, Start at Login and the version move into the Preferences window, under General

## [1.15.0] - 2026-11-01

- No user-visible changes.

## [1.14.0] - 2026-10-20

### Changed

- Icon ▸ (Key, Gauge, Arc, Pie, Wedge) moves out of Settings ▸ into the main menu, directly below Settings and above Quit KeyLight. Settings keeps Preferences…, Function Keys on Other Keyboards, Backlight Timeout, Start at Login and the version. Needs StatusItemKit 0.35.0 (`SettingsMenu.addFooter(belowSettings:)`)

## [1.13.1] - 2026-10-20

- `install.sh` now hands the install to parity on a Mac parity syncs, instead of building a second copy of the app that macOS could launch in place of parity's. `PARITY=off ./install.sh` still builds it locally.

## [1.13.0] - 2026-10-20

- Menu bar icons now update with significantly less CPU usage, reducing background activity while the app is running.

## [1.12.0] - 2026-10-15

- The menu bar owl icon now supports custom pupil colors, allowing you to choose a color instead of the default green-to-red gradient.

## [1.11.0] - 2026-10-15

- Carol now sleeps in the menu bar, with her eyes closing, body breathing, and Zs floating above her.

## [1.10.0] - 2026-10-15

- Carol's headband no longer gets cut off at the top of the icon, and her head movement is now smoother and stays within the menu bar space.
- Carol's walking animation is now more responsive to intensity changes, with smoother transitions and higher frame rates for a more fluid appearance.

## [1.9.0] - 2026-10-15

- The caterpillar icon now supports a walking animation, featuring a smooth, rolling motion that is distinct from its previous running animation.

## [1.8.0] - 2026-10-09

- No user-visible changes.

## [1.7.0] - 2026-10-08

- No user-visible changes.

## [1.6.0] - 2026-10-07

- No user-visible changes.

## [1.5.3] - 2026-10-06

- Function Keys on Other Keyboards now works in Safari and password fields: F1/F2 brightness and F10–F12 mute/volume on a third-party keyboard are remapped in the keyboard driver, where Secure Event Input can't block them

## [1.5.2] - 2026-10-06

- Ticking a checkbox in the menu no longer closes it: Settings ▸ Function Keys on Other Keyboards stays open when you tick it

## [1.5.1] - 2026-10-05

- New app icon: Lumen as he looks in the menu bar

## [1.5.0] - 2026-10-05

- feat: a Settings submenu holds Preferences…, Function Keys on Other Keyboards, Backlight Timeout and Icon, along with Start at Login and the version; the top level keeps the brightness slider and Quit

## [1.4.0] - 2026-10-05

- Once a minute, while the backlight is on, a gleam sweeps round Lumen's rays: each lit ray flares as it passes and the unlit ones glow faintly. He takes his turn after Apollo when several Menumon mascots are running, and sits still under Reduce Motion

## [1.3.0] - 2026-10-01

- Lumen's menu-bar icon is now his illustrated keycap; the rays light up with the backlight level

## [1.2.1] - 2026-09-29

- Fixed: after the keyboard backlight turned off from inactivity, KeyLight's slider and hotkeys did nothing until a key was pressed. Adjusting now relights the keys, and they turn off again once the timeout passes with no input
- Fixed: the menu said "Backlight suppressed (lid closed)" with the lid open whenever macOS had turned the backlight off for inactivity; it now says that only when the lid is actually closed, and shows the slider otherwise

## [1.2.0] - 2026-09-28

- The menu-bar icon hides itself while there is no keyboard backlight to control — lid closed on an external display, or no backlight API — and comes back when there is

## [1.1.1] - 2026-09-28

- `install.sh` now asks whether to turn on Start at Login (skipped when it is already on, or when there is no terminal to ask in) instead of turning it on unasked, then relaunches the app, quitting any running copy first so the new build takes over
- docs: README shows the version and how releases carry the changelog

## [1.1.0] - 2026-09-26

### Dimmer than macOS allows

The keyboard backlight now goes below macOS's lowest level. Under 1/16, each press steps through macOS's floor (1/128) and then eight more levels KeyLight adds beneath it, down to a single PWM tick: 1/54 of the floor. Then off.

macOS clamps every brightness above zero to its floor, so KeyLight holds these levels itself by steering CoreBrightness's own fade and reading the backlight's actual duty from the IO registry. The hardware keeps running at 25 kHz, so nothing flickers.

While a sub-floor level is held:
- **Backlight Timeout still works:** KeyLight runs the timeout itself with the same setting.
- **Auto-brightness is paused,** and back on when you leave the sub-floor range or quit.
- **A change made elsewhere wins:** Control Center or another app setting the backlight takes over.
- **Quitting** leaves the keys at macOS's floor with everything restored; the level returns at the next launch. After a crash, the next launch cleans up first.

The cost is a CoreBrightness preference flip about once a second at the lowest levels. Nothing extra runs at macOS's own levels.

### Backlight Timeout

**Menu ▸ Backlight Timeout** sets how long the keys stay lit without input: 1–5 seconds, 1, 2, 5 or 10 minutes, or never. System Settings only offers 5 seconds and up.

### Also
- SIGTERM, SIGINT and SIGHUP quit KeyLight cleanly.

Merged in #3. Design notes: `docs/superpowers/specs/2026-09-25-sub-floor-backlight-design.md`.

## [1.0.0] - 2026-09-23

The first release of KeyLight, a standalone menu-bar app for the MacBook keyboard backlight. It replaces a BetterTouchTool setup.

### Features
- **Ctrl + brightness keys** step the keyboard backlight up and down in 1/16 steps; the display brightness doesn't change.
- **Brightness slider** at the top of the menu.
- **Third-party keyboards:** F1/F2 become brightness, F10–F12 mute and volume, as on an Apple keyboard, for non-Apple keyboards only. Ctrl + F1/F2 drive the backlight on any keyboard.
- **Menu-bar icon:** a keycap whose rays light with the backlight level. Gauge, Arc, Pie or Wedge meters are available from **Icon**. The icon turns grey while macOS suppresses the backlight (lid closed) or Accessibility isn't granted.
- **Start at Login** from the menu, or `KeyLight --login on|off|status`; the installer turns it on.
- **Rebindable** backlight shortcuts in Preferences.
- Steps aside while Barn reveals hidden menu-bar icons.
- The event tap re-asserts itself every poll, so other apps can't leapfrog it.
- Stable local code signing, so the Accessibility grant survives rebuilds.
- The menu shows the version it was built from.

Licensed under the Mozilla Public License 2.0.
