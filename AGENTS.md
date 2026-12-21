# SmartHome

HarmonyOS smart watch app that manages room lights: add and delete rooms, switch them on and off, set brightness, color and an off timer. Lights are simulated records in a local database; no bridge or lamp is contacted. It demonstrates a Redux-like store with `@hadss/state_store`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder, mostly state management V2 (`@ComponentV2`, `@ObservedV2`) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `ArcSwiper`, `ArcButton`), ArkData (`relationalStore`), Background Tasks Kit, Notification Kit, ArkTS, Image Kit, Ability Kit, Basic Services Kit, Performance Analysis Kit |
| OHPM packages | `@hadss/state_store` `^1.0.0-rc.3` (`entry/oh-package.json5`) |
| Permissions | `ohos.permission.PUBLISH_AGENT_REMINDER` (declared, no reminder code) |
| Tests | Only the DevEco template tests exist (`src/test`, `src/ohosTest`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets`, `entry/src/main/ets/pages/RoomItemPage.ets` | `Navigation` host, notification permission; room page |
| `entry/src/main/ets/views/RoomsListView.ets` | Room list, add room sheet, all lights switch |
| `entry/src/main/ets/views/RoomItemView.ets` | Vertical `ArcSwiper`: info and timer, brightness, color |
| `entry/src/main/ets/store/RoomListStore.ets`, `entry/src/main/ets/store/RoomListActions.ets`, `entry/src/main/ets/store/RoomListReducer.ets` | Store, action list and all state changes |
| `entry/src/main/ets/viewmodels/RoomStoreModel.ets`, `entry/src/main/ets/viewmodels/RoomItemModel.ets` | Observed state; `RoomItemModel` also holds the timer |
| `entry/src/main/ets/lib/RdbUtil.ets` | `SmartHomeSample.db`, table `RoomList` |
| `entry/src/main/ets/lib/GlobalContext.ets` | `UIContext` for the reducer |
| `entry/src/main/ets/components` | Room row, slider, color picker, timer button and dialog |

## State and storage

- UI code dispatches an action from `RoomListActions`; only `RoomListReducer.ets` changes `RoomStoreModel`. Async work returns a function (`getRoomList`).
- The reducer needs the `UIContext` that `EntryAbility` saves after `loadContent`; database and dialog actions fail before that.
- `RoomItemModel` has a sendable copy, `roomItemSendable`, which is what gets written to the database. `@Monitor` syncs brightness, color and icon; set `isEnabled` on both, as `enableRoomItem` does.
- Add, delete, brightness and color are saved. On/off changes (`enableRoomItem`, `enableAll`, `disableAll`) are not, and `getRoomList` reloads from the database whenever the navigation bar state changes.
- `setTimer(minutes)` multiplies by 1000, so 5, 15 and 30 "minutes" run as seconds; `removeTimer` does not call `clearTimeout`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Icons are stored as resource names such as `app.media.livingRoomActive` and resolved with `$r(name)`; keep those media names.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
