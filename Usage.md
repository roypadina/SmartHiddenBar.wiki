# Usage

## Clicks and shortcuts

| Action | Result |
|---|---|
| **Left click** | Hide / show everything left of the icon. A single click waits out the system double-click interval before it acts. |
| **⌥-click**, **double click**, or the **icon bar shortcut** | Open the icon bar: everything currently off the bar, under the SmartHiddenBar icon. Same action again closes it. |
| **Click an icon in the icon bar** | That item's menu pops up under the SmartHiddenBar icon. |
| **Right-click** (or **⌃-click**) | Menu: the "Always hidden" items, Show/Hide items, Settings… (⌘,), Quit (⌘Q). |
| **Right-click the icon bar** | The same menu. |
| **Show/hide shortcut** | Same as a single click: toggles hiding. |

Both shortcuts are configurable in Settings: you record any key combination for each.

| Shortcut | Default | Does |
|---|---|---|
| Icon bar shortcut | ⌃⌥B | Opens/closes the icon bar. Works even when macOS hides our own icon. |
| Show/hide shortcut | none | Toggles hiding, like a single click. |

The icon bar closes on **Esc** or any click outside it. Esc is observed, not consumed, so the frontmost app also receives it.

### The right-click menu

- **Always hidden** section: items macOS itself keeps off the bar (no room, notch). It lists only those. Items that SmartHiddenBar hides are one ⌥-click away in the icon bar. See [FAQ](FAQ#what-does-always-hidden-mean).
- **Grant Accessibility…** appears first if Accessibility is not granted.
- **Show items / Hide items**, **Settings…**, **Quit**.

Pick an item in the "Always hidden" list and its menu is mirrored under the icon, same as from the icon bar.

### Menu mirroring

Choosing a hidden item opens its real menu, copies it, closes it, and pops the copy up under the SmartHiddenBar icon. When you pick a row, the app reopens the real menu, walks to the same row and presses it, but only if the title still matches. Items that are not menus (a panel or plain click action) are triggered by the press itself. See [How it works](How-it-works#menu-mirroring).

## Settings reference

Open from the right-click menu (**Settings…**, ⌘,). Window title: "SmartHiddenBar Settings".

### General

| Control | Options | Effect |
|---|---|---|
| Launch at login | on / off | Registers the app as a login item. If macOS needs approval, an **Open Login Items** button appears. |
| Auto-rehide after | Never, 5 s, 10 s, 30 s, 60 s | After you show items, hide them again after this delay. Never = stay shown until you hide them. |
| Icon bar shortcut | recordable, default ⌃⌥B | Global shortcut that opens/closes the icon bar. |
| Show/hide shortcut | recordable | Global shortcut that toggles hiding like a single click. |

### Hidden items

| Control | Options | Effect |
|---|---|---|
| Icons | App icons / Real menu bar icons | App icons use each app's icon. Real icons are crops of the actual menu bar items and need Screen Recording. Without that permission, app icons are shown. Choosing "Real" asks for Screen Recording if not yet granted. |
| Show names in icon bar | on / off | Adds the app name under each icon. Icons always have a tooltip with the item name. |

### Permissions

Shows Accessibility and Screen Recording as granted (✓) or not (✗), with a button to open the right System Settings pane (Screen Recording shows **Request** the first time). The state refreshes when the app becomes active again, for example when you return from System Settings. See [Permissions](Permissions).

### About

Version, repo link, **Reveal log** (shows `~/Library/Logs/SmartHiddenBar.log` in Finder), license note.

## Tips

- Items right of the SmartHiddenBar icon stay visible; items left of it hide. Move the icon with ⌘-drag.
- Hiding is per app. See [FAQ](FAQ#hiding-is-per-app-not-per-icon).
- Quitting the app restores the full bar. "Show items" does too, until the auto-rehide timer (if set) hides it again.
