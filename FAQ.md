# FAQ

## Hiding is per app, not per icon

Yes. The macOS 27 allow-list works on bundle ids, not individual items. An app with several items (iStat Menus, for example) hides or shows them together. See [How it works](How-it-works#hiding-the-allow-list).

If an app has items on **both sides** of the SmartHiddenBar icon, Settings → General → **Apps on both sides of the icon** decides what happens while items are hidden:

- **Show** (default): all of that app's items stay visible.
- **Hide**: all of them hide, including the ones right of the icon.

To keep some of an app's items and hide others, there is no way: ⌘-drag all of its items to one side of the icon instead.

## What does "Always hidden" mean?

Apps you switch on in Settings → **Always hidden** stay off the bar even while items are shown. They, and items macOS itself keeps off the bar (no room, behind the notch), are in the icon bar (⌥-click, the click mode or the shortcut).

## Why can't I open Notification Center?

macOS blocks Notification Center while the hiding allow-list is active, even if Notification Center is allowed. SmartHiddenBar works around it: a click on the clock lifts hiding until Notification Center closes, so hidden items show meanwhile.

## Does quitting restore my menu bar?

Yes. The hiding lasts only while the app holds the allow-list. Quit, crash, **Disable SmartHiddenBar** or **Show Items** and the full bar comes back.

## Is it safe? Does it phone home?

Open source (MIT), no accounts. The update check runs only if you allow it when asked. Release builds also send one anonymous usage report a day (app and macOS version, which settings are on, counts such as tidy-ups, which of my other apps are installed; never the names of any other apps) and the bug reports and feature requests you send from the app. Turn the usage data off in Settings → Usage Data; details in the [README](https://github.com/roypadina/SmartHiddenBar#privacy). It writes a log and preferences locally. It does use a **private macOS API**, so a macOS update can break hiding; the app then leaves everything visible.

## Why does it need Accessibility?

To read other apps' menu bar items and menus, and to press them. Without it nothing can be listed or mirrored. See [Permissions](Permissions).

## Why do I have to re-grant Accessibility after every update?

Releases are self-signed with a stable identity, so permissions survive updates (not notarized, so first launch still needs Open Anyway); releases before 1.3.2 were ad-hoc signed and lost it. See [Permissions](Permissions#after-an-update).

## Why isn't it notarized?

Notarization needs a paid Apple Developer ID. Until then the first launch needs **Open Anyway** in System Settings → Privacy & Security, or `xattr -dr com.apple.quarantine`. See [Installation](Installation#first-launch-not-notarized). Prefer not to trust a binary? [Build from source](Building-from-source).

## Does it work on macOS 26 or earlier?

No. It requires macOS 27 and its private MenuBarClientCore API.

## Can I hide Control Center, Wi-Fi or the clock?

No. Apple's own items are always allowed.

## Can it hide one icon of an app and keep another?

No. macOS 27 offers no per-item call to other apps: the restriction API takes app ids only, and listing other apps' individual items needs an Apple-only entitlement. The older trick of a very wide separator item pushing items off the bar doesn't work either: MenuBarAgent drops an oversized item instead of letting it push others. Choose what a split app does with **Apps on both sides of the icon** (above).

## Why does the Screen Recording prompt keep coming back?

macOS asks roughly monthly whether to keep allowing screen access. It is only needed for real menu bar icons; with app icons you can leave it off.

## How do I move the icon?

⌘-drag it. Items left of it hide; items right of it stay.

## Where are the settings and the log?

Preferences: defaults domain `com.roypadina.SmartHiddenBar`. Log: `~/Library/Logs/SmartHiddenBar.log`.

## I use Hidden Bar, Ice or Thaw.

Quit them first. See [Troubleshooting](Troubleshooting#conflicts-with-hidden-bar-ice-thaw-and-similar).
