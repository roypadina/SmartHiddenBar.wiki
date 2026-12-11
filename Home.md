# SmartHiddenBar

**Hide the menu bar clutter, reach it in one click.** A small native macOS 27 menu-bar app that hides every menu-bar item to the left of its icon, shows them again in a tidy icon bar on demand, and lets you use a hidden item's menu without unhiding anything.

```bash
brew install --cask roypadina/tap/smarthiddenbar
```

## Pages

- **[Installation](Installation)**: Homebrew, first launch (not notarized), upgrade, uninstall.
- **[Usage](Usage)**: clicks and shortcuts, the icon bar, and every Settings control.
- **[Permissions](Permissions)**: Accessibility (required), Screen Recording (optional), what to do after an update.
- **[How it works](How-it-works)**: the allow-list, the Accessibility inventory, menu mirroring, real icons, macOS 27 findings.
- **[Troubleshooting](Troubleshooting)**: icon hidden, permission lost, nothing hides, conflicts with other menu bar apps.
- **[FAQ](FAQ)**: per app vs per icon, always-hidden apps, safety, Apple's own items.
- **[Building from source](Building-from-source)**: `build.sh`, signing, release zip, log path.
- **[Architecture](Architecture)**: source files and what each one does.
- **[Credits & Support](Credits-and-Support)**: Hidden Bar, license, Ko-fi.
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.

## Quick start

1. Install with the command above and move/keep the app in `/Applications`. It must run from there.
2. Open it. The **Welcome** window explains the basics and asks for **Accessibility** (System Settings → Privacy & Security → Accessibility). See [Permissions](Permissions).
3. First run: **⌘-drag** the SmartHiddenBar icon to the right of the items you want hidden. Everything left of it hides.
4. **Click** the icon to hide or show them (the click mode is set per display in Settings). **⌥-click** or the icon bar shortcut (default ⌃⌥B) opens the icon bar with everything currently off the bar.
5. **Right-click** the icon for Show Items / Hide Items, Disable/Enable, Menu Bar Apps, Settings, About, Support and Quit.

## What it does

- Hides every menu bar item left of its own icon. Click to toggle.
- Icon bar: a row of icons under the SmartHiddenBar icon for everything currently off the bar. Click one to use its menu, hover for its name; icon size is adjustable.
- Menu mirroring: a hidden item's menu pops up under SmartHiddenBar's icon, and your pick is replayed on the real menu.
- Optional real menu bar icons (Screen Recording), auto-rehide, Open at Login. A warning triangle on the icon tells you when it can't hide (no Accessibility, or hiding failed).
- Network: the opt-in update check, one anonymous usage report a day (off in Settings → Usage Data; see the [README](https://github.com/roypadina/SmartHiddenBar#privacy)) and the bug reports or feature requests you send from the app. It writes a log to `~/Library/Logs/SmartHiddenBar.log` and preferences to the defaults domain `com.roypadina.SmartHiddenBar`.

## Limits worth knowing

- **macOS 27 or later, Apple Silicon only** (`LSMinimumSystemVersion` is 27.0; macOS 27 does not run on Intel Macs). Hiding uses a **private API** that Apple can change in any update. If it is missing, the app says so and leaves everything visible.
- Hiding is **per app, not per icon**.
- Apple's own items (Control Center, Wi-Fi, clock) are never hidden.

## Support

If SmartHiddenBar tidies your menu bar, you can support its development — it's optional and always appreciated.

Once in a while, SmartHiddenBar asks too. A small receipt card shows up about 10 seconds after you tidy the bar: you showed the hidden items, used one, and they were hidden again, by you or by auto-rehide. It only appears after more than 40 of those tidy-ups, and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. If a SmartHiddenBar window, update prompt or the icon bar opens while the card is still open, it closes and counts as a snooze; one left unanswered for 5 minutes, or when you step away (2 minutes without input, sleep or screen lock), fades and counts as a snooze too. It never shows while a SmartHiddenBar window, update prompt, the icon bar or any app's menu is open, never takes keyboard focus, and its count stays on your Mac.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)

A ⭐ on the repo helps just as much.

---

Repo: [github.com/roypadina/SmartHiddenBar](https://github.com/roypadina/SmartHiddenBar) · MIT © Roy Padina
