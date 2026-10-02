# Permissions

| Permission | Needed? | Used for |
|---|---|---|
| **Accessibility** | Required | Listing every app's menu bar items (`AXExtrasMenuBar`), reading and pressing their menus, finding its own icon's position. Without it nothing is hidden. |
| **Screen Recording** | Optional | Only for **Real menu bar icons** in Settings: a screenshot of the menu bar strip is cropped into per-item icons. |

SmartHiddenBar has no network access and no analytics.

## Accessibility

The app asks on launch. Grant it in System Settings → Privacy & Security → Accessibility. If it is missing, the right-click menu shows **Grant Accessibility…** and the Settings window shows a ✗.

### After an update

Release builds are **ad-hoc signed**, so the code signature changes with every build and macOS no longer matches the old grant. After each update, re-grant it:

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

The app is not notarized. The first launch needs right-click → **Open** and **Open Anyway** in System Settings → Privacy & Security, or `xattr -dr com.apple.quarantine "/Applications/SmartHiddenBar.app"`. See [Installation](Installation#first-launch-not-notarized).
