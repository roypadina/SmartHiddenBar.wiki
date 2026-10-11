# Usage

## Clicks and shortcuts

| Action | Result |
|---|---|
| **Left click** | The display's **click mode** (Settings → Click), acting at once: **Show → icon bar → hide** (click 1 shows items, click 2 opens the icon bar with what's still off the bar, click 3 hides; default on the built-in display), **Show / hide** (default on external displays), or **Icon bar only**. |
| **⌥-click** or the **icon bar shortcut** | Open the icon bar: everything currently off the bar, under the SmartHiddenBar icon. Same action again closes it. |
| **Click an icon in the icon bar** | That item's menu pops up under the SmartHiddenBar icon. Right-click does the same: over Accessibility, third-party menu bar items only offer a press. |
| **Hover an icon in the icon bar** | Its app name (and the item's label, if it has one) after about 0.2 s. |
| **Right-click** (or **⌃-click**) | Menu: Show/Hide items · Disable/Enable SmartHiddenBar · Apps ▸ · Settings… · Quit. |
| **Right-click empty space in the icon bar** | The same menu. |
| **Hover empty menu bar space** (optional) | After about 0.3 s, items show; they hide again when the pointer leaves the bar. |
| **Click empty menu bar space** (optional) | Show / hide. Clicks between two icons don't count: the bar must be empty 20 pt either side. |
| **Click the clock** while hiding is active | Hiding lifts so Notification Center can open (macOS blocks it otherwise), and comes back when it closes. |

Five global shortcuts are recordable in Settings:

| Shortcut | Default | Does |
|---|---|---|
| Show/hide items | off | Toggles hiding. |
| Icon bar | ⌃⌥B | Opens/closes the icon bar. Works even when macOS hides our own icon. |
| List apps | off | Pops up the Apps menu under the icon. |
| Settings | off | Opens Settings. |
| Quit | off | Quits. |

Record: click the shortcut field, press a combo with ⌃, ⌥ or ⌘. Esc cancels, Delete or Off clears.

The icon bar closes on **Esc** or any click outside it. Esc is observed, not consumed, so the frontmost app also receives it.

### The right-click menu

- **Grant Accessibility…** appears first if Accessibility is not granted.
- **Show items / Hide items** (not shown while disabled).
- **Disable SmartHiddenBar / Enable SmartHiddenBar**. Disabled hides nothing at all, always-hidden apps included, as if the app had quit. The icon dims, any click on it opens this menu, and the show/hide shortcut, hover and empty-space click do nothing. The state survives a relaunch. Enable brings back the previous show/hide state.
- **Apps ▸**: every third-party menu bar app, icon + name, alphabetical. Pick one and its menu is mirrored under the icon.
- **Settings…**, **Quit**.

### Menu mirroring

Choosing a hidden item opens its real menu, copies it, closes it, and pops the copy up under the SmartHiddenBar icon. When you pick a row, the app reopens the real menu, walks to the same row and presses it, but only if the title still matches. Items that are not menus (a panel or plain click action) are triggered by the press itself. See [How it works](How-it-works#menu-mirroring).

## Settings reference

Open from the right-click menu (**Settings…**). Window title: "SmartHiddenBar Settings".

### General

| Control | Options | Effect |
|---|---|---|
| Launch at login | on / off | Registers the app as a login item. If macOS needs approval, an **Open Login Items** button appears. |
| Auto-rehide after | Never, 5 s, 10 s, 30 s, 60 s, When the pointer leaves the menu bar | After you show items, hide them again after the delay, or as soon as the pointer has been in the menu bar and left it (never while a menu or the icon bar is open). |
| Show items when hovering empty menu bar space | on / off | See the table above. |
| Click empty menu bar space to show / hide | on / off | See the table above. |
| Shortcuts | recordable | The five shortcuts above. |

### Click

One picker per display (by display name): **Show → icon bar → hide**, **Show / hide**, **Icon bar only**. ⌥-click always opens the icon bar.

### Always hidden

| Control | Options | Effect |
|---|---|---|
| New menu bar apps | Show normally / Always hide | Always hide: an app SmartHiddenBar has never seen goes straight onto the list below. The first run only records what's already there. |
| One switch per menu bar app | on / off | On: the app stays off the bar even while items are shown. Reach it from the icon bar. |

### Hidden items

| Control | Options | Effect |
|---|---|---|
| Icons | App icons / Real menu bar icons | App icons use each app's icon. Real icons are crops of the actual menu bar items and need Screen Recording. Without that permission, app icons are shown. Choosing "Real" asks for Screen Recording if not yet granted. |
| Icon size in icon bar | 16–48 pt (default 24) | Height of each icon in the icon bar. Applies the next time the icon bar opens. |
| Show names in icon bar | on / off | Adds the app name under each icon. Hovering an icon always shows its name. |

### Permissions

Shows Accessibility and Screen Recording as granted (✓) or not (✗), with a button to open the right System Settings pane (Screen Recording shows **Request** the first time). The state refreshes when the app becomes active again, for example when you return from System Settings. See [Permissions](Permissions).

### About

Version, repo link, **Reveal log** (shows `~/Library/Logs/SmartHiddenBar.log` in Finder), license note.

## Tips

- Items right of the SmartHiddenBar icon stay visible; items left of it hide. Move the icon with ⌘-drag.
- Hiding is per app. See [FAQ](FAQ#hiding-is-per-app-not-per-icon).
- Quitting the app or **Disable SmartHiddenBar** restores the full bar. "Show items" does too (except always-hidden apps), until auto-rehide hides it again.
