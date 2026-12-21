# Troubleshooting

Log: `~/Library/Logs/SmartHiddenBar.log` (Settings → About → **Reveal log**). Hide decisions and errors are logged, no personal data.

## The SmartHiddenBar icon is hidden or missing

- **Not running from `/Applications`.** The allow-list can't match another copy and hides its icon. The app says "SmartHiddenBar must run from Applications", offers **Show in Finder** and quits. Move it to `/Applications` and open that copy. Quit any other copy first.
- **No room on the bar.** macOS keeps items off the bar when it is full or behind the notch. Quit or hide other apps' items, or reduce the number of items.
- **Accessibility not granted.** Without it the icon still appears (as a warning triangle), but nothing is read or hidden. See below.
- **Lost the icon entirely?** Open SmartHiddenBar again from Finder or Raycast: it shows Settings.

If the app's own icon gets parked, it releases the allow-list on its own and logs `own item … released`. After the lock screen, display sleep or a display change, hiding comes back by itself within a few seconds (1.9.1); before that it stayed off, with a warning icon, until you clicked the icon.

## Items show for a few seconds after plugging in a display or waking

That is on purpose: SmartHiddenBar waits until the displays settle, then hides once, about 3 seconds after the last change.

## It stopped working after an update

Accessibility was dropped (releases before 1.3.2 were ad-hoc signed, so the signature changed on every update). Toggle SmartHiddenBar off and on in System Settings → Privacy & Security → Accessibility, or:

```bash
tccutil reset Accessibility com.roypadina.SmartHiddenBar
```

Then grant it again. See [Permissions](Permissions#after-an-update).

## Nothing hides on first run

A warning triangle on the icon means Accessibility isn't granted or hiding failed; click it for **Grant Accessibility…** or to retry. Otherwise nothing is left of the icon yet. **⌘-drag the SmartHiddenBar icon to the right** of the items you want hidden. Everything left of it hides on the next refresh.

## Items I expect are not hidden

- Hiding is **per app**: if any of an app's items is right of the icon, the whole app stays visible.
- Apple's own items (Control Center, Wi-Fi, clock) can't be hidden.
- Only items **left** of the icon hide.

## A menu bar app never shows

macOS keeps it off the bar: System Settings → Menu Bar → **Allow in the Menu Bar** is off for that app. It stays hidden even with SmartHiddenBar quit, and the log says `<app> kept off the bar by macOS`. Turn it on there and relaunch the app. Its menu is still reachable from the icon bar and the **Apps** menu meanwhile.

The app must also be in `/Applications`: macOS matches the allow-list only for apps installed there.

## An app right of the icon hides anyway

- **It runs from outside `/Applications`.** While hiding, macOS shows an allowed app only if its running copy is inside `/Applications` (a helper inside an app there is fine) and LaunchServices points to that same copy. Anything else (e.g. `~/Library/Application Support/...`, or a second copy LaunchServices prefers) hides while SmartHiddenBar hides, wherever it sits. The log names it once: `<app> can't stay on the bar while hiding ... (runs from <path>, LaunchServices: <path>)`. Fix it in that app's install; its menu stays reachable from the icon bar meanwhile.
- **Older versions (before 1.6.1): it was quit and opened again while hiding.** Its new icon stayed hidden until SmartHiddenBar restarted. 1.6.1 allows apps it has seen before ahead of time; the log line `apps: +["<bundle id> x=…"]` shows each icon as it appears. 1.8.2 also allows running apps that have not shown an item yet, so new and relaunched apps appear: on the bar, or in the icon bar when they belong hidden.
- **Older versions (before 1.4.1):** when such an app's items left the bar, the icon moved, and apps between the icon and those items could be hidden too. 1.4.1 waits for the bar to stand still before deciding; `own item kept moving during the read, list unchanged` in the log means it skipped a read while items kept resizing.

## Real icons don't show

Screen Recording isn't granted (Settings shows "Screen Recording isn't granted, so app icons are shown") or macOS's monthly re-ask was declined. See [Permissions](Permissions#screen-recording).

## Conflicts with Hidden Bar, Ice, Thaw and similar

Other menu bar managers move or hide the same items, and Hidden Bar uses the same private allow-list. Two apps holding it fight each other. **Quit them** while SmartHiddenBar runs, and remove them from Login Items.

## "Hiding isn't available on this macOS"

The private `MenuBarClientCore` API is missing or changed, typically after a macOS update. Everything stays visible and the right-click menu still reaches every item. Details are in the log (`hide: MenuBarClientCore API missing`). Check for a newer release; this needs a code change. The macOS 27 point releases are the likely trigger.

## A hidden item's menu is stale or does nothing

The mirror is a snapshot and the pick is replayed only if the row title still matches. If a menu changes while open, reopen it. Apps that build their menu lazily are pressed open briefly (a short flash of the real menu).

## Icon bar says "No hidden items"

Nothing is currently off the bar, or the inventory hasn't refreshed yet (it needs Accessibility and refreshes every 5 seconds).

## Reset everything

```bash
tccutil reset Accessibility com.roypadina.SmartHiddenBar
tccutil reset ScreenCapture com.roypadina.SmartHiddenBar
defaults delete com.roypadina.SmartHiddenBar
```

Then relaunch from `/Applications`.
