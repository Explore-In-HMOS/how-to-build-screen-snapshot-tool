# How To Build Screen Snapshot Tool

HarmonyOS smart watch codelab that takes screenshots of single components. A floating button opens a screenshot overlay through the ArkUI `OverlayManager`; while it is open, tapping a component (button, text, column or the whole page) draws a red highlight around it, the camera button opens a format dialog (PNG, or JPEG with a quality slider), and OK captures the component with `getComponentSnapshot().get(id)` and packs it with Image Kit into the app's files folder. A power key listener also snapshots the whole window. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder map |
| SDK | Target HarmonyOS 6.0.2(22), compatible 6.0.1(21) (`build-profile.json5`) |
| Kits | ArkUI (`OverlayManager`, `ComponentContent`, `getComponentSnapshot`, `getComponentUtils`, `window.snapshot`), Image Kit (`image.createImagePacker`), Core File Kit (`fileIo`), Input Kit (`inputConsumer`, `KEYCODE_POWER`), Ability Kit |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_build_screen_snapshot_tool` |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/NavigationContainer.ets` | Entry page: `Navigation` stack that pushes `Index`, floating overlay button shown while the overlay is closed |
| `entry/src/main/ets/pages/Index.ets` | Demo components with ids (`text`, `descr`, `col`, `overlay_button`, `page`); registers the power key listener in `onReady`, removes it in `aboutToDisappear` |
| `entry/src/main/ets/common/OverlayManager.ets` | `MyOverlayManager` singleton: overlay, highlight, format and sharing layers (indexes 1, 0, 3, 4), selected component id |
| `entry/src/main/ets/common/ImageUtils.ets` | `saveImage` (component snapshot), `captureWindowViaSideButton` (window snapshot), `savePixelMapToFile` (pack and write to `filesDir/<timestamp>.<format>`) |
| `entry/src/main/ets/components/ScreenshotOverlay.ets` | Camera, move up/down and close buttons |
| `entry/src/main/ets/components/FormatOptions.ets` | Format `Select`, JPEG quality `Slider`, OK |
| `entry/src/main/ets/components/Highlighter.ets` | Red border placed from `getRectangleById` in vp |
| `entry/src/main/ets/components/SharingOptions.ets` | Bluetooth, Send to Phone, Save buttons without actions; `showSharingOptionsOverlay` is never called |

## How the overlay works

- `isOverlayActive` decides what a tap does: closed, the component's normal action runs; open, the tap only selects and highlights that component.
- `NavigationContainer` hides its floating button through `overlayHandler` while the overlay is open.
- Screenshots land in the app sandbox (`context.filesDir`), not in the gallery; there is no viewer in the app.

## Build and run

1. Open the repository root in DevEco Studio 6.0.2 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Every component that can be captured needs a unique `.id(...)`; the overlay looks it up by id.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
