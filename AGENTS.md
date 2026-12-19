# How to build Animatable Transform

Smart wearable (HarmonyOS watch) codelab: a "Transform Lab" watch face that exercises the ArkUI transform and animation primitives on one page. Two `@AnimatableExtend` functions animate a gauge needle (`Rect`) and a ring (`Progress`); tapping the dial advances clock-hand `rotate` angles with a `pivot` anchor, pulses a heart icon with `scale` and updates the ring. A two-screen switch (Face / Alerts) uses `TransitionEffect` with `translate` for notification cards, a combined `matrix4` transform frames the watch, and a complication opens a detail overlay with `bindContentCover` and `ModalTransition`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Target HarmonyOS 6.0.0(20), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | ArkUI (`Pivot`, `Rotation`, `Scale`, `Translation`, `matrix4`, `curves`, `animateTo`, `TransitionEffect`, `bindContentCover`) |
| Permissions | `ohos.permission.INTERNET` (declared; the page makes no network calls) |
| Tested on | Huawei Watch 5, wearable emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | All sample code: `@AnimatableExtend` functions, watch face, screen switch, notification cards, detail overlay |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |
| `entry/src/main/ets/utils/` | Generic template helpers (logger, permissions, Lottie, sub-window, etc.); not imported by the page |

## How the animations are driven

- State changes run inside `this.getUIContext().animateTo(...)`; `@AnimatableExtend` attributes interpolate frame by frame, plain attributes jump.
- The heartbeat is triggered by taps (`startHeartbeat`), not by a timer, so there is nothing to clear in `aboutToDisappear`.
- `utils/LottieUtil.ets` imports `@ohos/lottie`, which is not in any `oh-package.json5`; importing it from the page needs that dependency first.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
