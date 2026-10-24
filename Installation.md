# Installation

## Requirements

macOS 27 or later · Apple Silicon only (macOS 27 does not run on Intel Macs)

The app declares `LSMinimumSystemVersion` 27.0 and relies on a private macOS 27 menu bar API.

## Homebrew (recommended)

```bash
brew install --cask roypadina/tap/smarthiddenbar
```

This puts **SmartHiddenBar.app** in `/Applications`. Keep it there: the app must run from `/Applications` (see [How it works](How-it-works#why-it-must-run-from-applications)). If you run another copy, it shows "Move SmartHiddenBar to /Applications and open it from there." and quits.

## First launch (not notarized)

SmartHiddenBar releases are **self-signed with a stable identity, so permissions survive updates (not notarized, so first launch still needs Open Anyway)**, so macOS may block the first launch. Either:

- open System Settings → Privacy & Security, scroll down and click **Open Anyway** (right-click → Open no longer works on macOS 15+), or
- clear the quarantine flag once:

```bash
xattr -dr com.apple.quarantine "/Applications/SmartHiddenBar.app"
```

Then grant **Accessibility** (required). See [Permissions](Permissions).

## First run

Nothing sits left of the icon yet, so nothing hides. The app shows a one-time hint: **⌘-drag the SmartHiddenBar icon to the right**; everything left of it hides.

## Upgrade

```bash
brew upgrade --cask smarthiddenbar
```

**Re-grant Accessibility after every update.** Release builds are ad-hoc signed, so the signature changes with each build and macOS drops the grant. Toggle SmartHiddenBar off and on in Accessibility, or run:

```bash
tccutil reset Accessibility com.roypadina.SmartHiddenBar
```

and grant it again. Details: [Permissions](Permissions#after-an-update).

## Uninstall

```bash
brew uninstall --zap --cask smarthiddenbar
```

Or quit the app, drag `/Applications/SmartHiddenBar.app` to the Trash and remove it from Login Items. Quitting restores the full menu bar immediately.

## From source

See [Building from source](Building-from-source).
