# Architecture

One small Swift target, no dependencies beyond system frameworks (AppKit, SwiftUI, Carbon, ScreenCaptureKit, ServiceManagement). The Swift files in the repo root are compiled together by `swiftc` ([Building from source](Building-from-source)).

| File | Responsibility |
|---|---|
| `main.swift` | App entry and the `Lister` app delegate: status item, click handling (per-display click mode, ⌥-click, right-click), hover / empty-bar click and clock click monitors, the right-click menu, the icon bar panel, global shortcut registration, location check (`/Applications`), first-launch Welcome window, warning icon, auto-rehide timer, menu mirroring and replay. Also the `--list` command-line mode and the log helper. |
| `Hiding.swift` | Hiding via the private `MenuBarClientCore` assessment-mode allow-list: activate/release, building the allow-list from item positions, the 5 s refresh, re-apply after wake or display change, fail-open handling. |
| `HideRules.swift` | The pure decisions behind hiding, tested headlessly by `Scripts/qa.sh`: when to apply or release, how long a burst of display changes holds hiding off, the allow-list, which side of the icon an item is on, what a click does. |
| `AX.swift` | Accessibility helpers: reading `AXExtrasMenuBar` items for every app (`extras()`), on-bar/parked/notch detection, opening, closing and pressing real menus. |
| `Icons.swift` | Icon for a row: the app icon, or the item's real look cropped from a ScreenCaptureKit capture of the menu bar strip, cached per bundle id, item index and bar brightness. |
| `Settings.swift` | The SwiftUI Settings window (general, click, shortcuts, icon bar, permissions, always hidden, about), the About window, `AccessoryWindows` (Dock icon and minimal main menu while a window is open) and the System Settings pane opener. |
| `Welcome.swift` | The Welcome window shown on first launch, and the shared Open at Login toggle. |
| `Info.plist` | Bundle id `com.roypadina.SmartHiddenBar`, version, `LSMinimumSystemVersion` 27.0, `LSUIElement` (no Dock icon until a window opens). |
| `build.sh` | Build, sign, package, install. |
| `Assets/icons/` | Three icon sets (`fold-chevron`, `peek-strip`, `curtain-panel`): app icon and menu bar hidden/shown images. `gen.py` regenerates them, `preview.html` previews. |

## Data flow

```
5 s poll / app launch / quit  ->  refreshHide()
   background: settledRead(extras, ownFrame): own frame sampled 0.5 s before + during the AX walk; moved = retry (3x, 0.3 s)
   main: last = inventory,  applyHide() -> allow-list -> restrictMenuBar()
click / shortcut  ->  icon bar (last, filtered to off-bar)  ->  show() -> mirror() -> pick()
```

- Left/right of the icon is decided only on a read during which our icon stood still: other apps' AX frames trail a re-layout, so a read right after items appear, vanish or resize would mix old and new positions.
- `last` is the latest inventory; the menu and the icon bar read it and never walk Accessibility on the main thread.
- Defaults (`UserDefaults`): `hidden`, `autoRehideSeconds`, `iconStyle` (`app` or `real`), `iconBarNames`, `iconBarSize` (points, default 24), `didShowWelcome`, `clickModes` (display name → `cycle` / `toggle` / `bar`), `alwaysHidden`, `knownApps`, `newApps`, `splitApps` (`show` / `hide`), `hoverReveal`, `clickEmptyBar`, plus the shortcut settings.
- It is an accessory app (`LSUIElement`): no Dock icon, except while Settings, About or Welcome is open. Opening it again shows Settings.

See [How it works](How-it-works) for the behavior behind each step.
