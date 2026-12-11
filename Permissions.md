# Permissions

| Permission | Needed? | Used for |
|---|---|---|
| **Accessibility** | Required | Listing every app's menu bar items (`AXExtrasMenuBar`), reading and pressing their menus, finding its own icon's position. Without it nothing is hidden. |
| **Screen Recording** | Optional | Only for **Real menu bar icons** in Settings: a screenshot of the menu bar strip is cropped into per-item icons. |

Network access: update checks run only if you allow them when asked (it then downloads the release feed from GitHub once a day, sending nothing about you). Release builds also send one anonymous usage report a day, which you can turn off in Settings → Usage Data, and the bug reports or feature requests you send from the app. What they hold: [README, Privacy](https://github.com/roypadina/SmartHiddenBar#privacy).

## Accessibility

The Welcome window asks on first launch. Grant it in System Settings → Privacy & Security → Accessibility. If it is missing, the menu bar icon is a warning triangle, the right-click menu starts with **Grant Accessibility…** and Settings → Permissions says **Not granted** and why it is needed; Permissions moves to the top of Settings until it is granted.

### After an update

Releases are **self-signed with a stable identity, so permissions survive updates (not notarized, so first launch still needs Open Anyway)**. If it is lost anyway (for example coming from 1.3.1 or older, which were ad-hoc signed), re-grant it:

- toggle SmartHiddenBar **off and on** in the Accessibility list, or
- reset it and grant again:

```bash
tccutil reset Accessibility com.roypadina.SmartHiddenBar
```

Then relaunch the app if it still does nothing.

## Screen Recording

Optional. Turn it on by choosing **Real menu bar icons** in Settings (macOS asks), or use the **Request** button under Permissions. If you decline, the icon bar and menus keep using app icons.

- macOS **re-asks about Screen Recording roughly monthly** ("keep allowing screen access?"). That is a macOS behavior, not the app.
- Reset it with `tccutil reset ScreenCapture com.roypadina.SmartHiddenBar`.
- Icons are captured while the items are on the bar (at launch, and shortly after you show items), so a hidden item's real icon appears once it has been visible with the permission granted.

## Not notarized

The app is not notarized. The first launch needs **Open Anyway** in System Settings → Privacy & Security, or `xattr -dr com.apple.quarantine "/Applications/SmartHiddenBar.app"`. See [Installation](Installation#first-launch-not-notarized).
