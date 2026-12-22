# Virtual Keyboard

On-screen keyboard for SportWatch apps that need text input. Tapping the text area opens the keyboard with letter, number and symbol layouts, shift, space, delete and OK. Built only from `div` and `text` elements, so it can be copied into another lite JS page. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.0(12) compatible, 5.1.0(18) target (`build-profile.json5`) |
| System modules | None |
| Permissions | None |
| Supported devices | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Key layouts and key handling |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Text area, key grid, layout switch row |
| `entry/src/main/js/MainAbility/pages/index/index.css` | Key sizes (48 px) and colors |
| `entry/src/main/syscap.json` | Adds `SystemCapability.ArkUI.ArkUI.Full` for development |

## How the keyboard works

- A layout is an array of rows, `{ keys: [{ label, value, type }] }`: `letterRows`, `numRows`, `symRows`. `currentRows` is the visible one, switched by the ABC, 123 and @!? keys.
- `handleKeyPress` treats the values `shift`, `space`, `del` and `ok` as commands; any other value is appended to `inputText`.
- The keys show `value`, not `label`. Shift changes only labels, so the visible letters stay lowercase while the next typed letter is uppercase.
- Shift applies to one letter.
- Space, delete and OK exist only in `letterRows`; the number and symbol layouts do not have them.
- `handleSubmit()` logs the text and closes the keyboard: put your own handling there.
- `vibrate()` only logs. Real feedback needs `@system.vibrator` and `ohos.permission.VIBRATE`.
- The cursor interval started in `onInit` is never cleared; store and clear it when you reuse the code.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing locally in DevEco Studio before installing on a device.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a SportWatch emulator ([Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator)) or a physical device ([Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch)).

There are no automated tests in this repo.

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components. Prefer `@system.*` modules.
- New pages must be added to `module.js[0].pages` in `config.json`; the first entry is the start page.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and in this exact casing.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
