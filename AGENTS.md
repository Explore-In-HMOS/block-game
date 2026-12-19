# Block Game

Smart watch puzzle game: drag one random block shape at a time onto a 5x5 grid; full rows and columns clear and score points, and the game ends when the next shape fits nowhere. A Lottie splash opens the game, a long press on the score restarts, and the best score persists between launches. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map (`Splash`, `Game`, `GameOver`) |
| SDK | HarmonyOS 6.0.0(20), compatible (`build-profile.json5`, no `targetSdkVersion`) |
| Kits | ArkUI (incl. `ArcButton`), Ability Kit, Crypto Architecture Kit (random shapes), Sensor Service Kit through `@ohos.vibrator`, Performance Analysis Kit (`hilog`) |
| Permissions | `ohos.permission.VIBRATE` |
| Third-party packages | `@ohos/lottie` ^2.0.22 (splash animation), `@ohos/hypium` 1.0.25 (tests) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; pushes `Splash` on appear |
| `entry/src/main/ets/pages/Splash.ets` | Lottie animation from `ets/common/splash_animation.json` on a `Canvas`, then `Game` after 1.5 s |
| `entry/src/main/ets/pages/Game.ets` | Score with count-up animation, long press to reset, game over fill animation, then `GameOver` |
| `entry/src/main/ets/pages/GameOver.ets` | Score, best score and a "play again" `ArcButton` |
| `entry/src/main/ets/components/GameBoard.ets` | Grid rendering, drop highlight, clear animation; reports its `Area` as the drop zone |
| `entry/src/main/ets/components/SourceArea.ets` | Shape tray: `PanGesture` drag, placement, line clearing, scoring, haptics, next shape and game over check |
| `entry/src/main/ets/model/GameLogic.ets` | Pure grid functions (place, clear, completed lines, fits anywhere); no UI, no timers |
| `entry/src/main/ets/common/GameConstants.ets` | `GRID_SIZE = 5`, 23 shape definitions with colors, animation delays |
| `entry/src/main/ets/utils/SecureRandom.ets` | `cryptoFramework` random number with an LCG fallback |
| `entry/src/main/resources/base/profile/route_maps.json` | `Navigation` routes |
| `entry/src/test/LocalUnit.test.ets` | 12 hypium unit tests for `GameLogic` |

## How the game works

- State lives in `Game.ets` and is passed to `GameBoard` and `SourceArea` with `@Link`; `gridState` is `(Resource | null)[][]`, where `null` is empty and a color `Resource` is a filled cell.
- Scoring in `SourceArea`: +10 per placed shape, +10 per cleared cell (row and column intersections counted once). `calculateScoreDelta` in `GameLogic` mirrors this but is used only by the tests.
- The best score is `bestScore` in `AppStorage`, persisted with `PersistentStorage.persistProp` in `EntryAbility.onWindowStageCreate`; the last score goes through `AppStorage` key `score` to `GameOver`.
- Keep `GameLogic.ets` pure (no `$r`, `AppStorage` or timers) so the local unit tests keep running.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK 6.0.0(20)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator; vibration needs a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Unit tests: run `entry/src/test` (local tests) from DevEco Studio.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- New shapes go into `GameConstants.ALL_SHAPES`; `findDuplicateLayouts` in `GameLogic` can check them for duplicate layouts.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
