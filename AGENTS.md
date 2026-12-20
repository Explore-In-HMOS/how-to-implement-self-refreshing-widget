# HarmonyOS Self-Refreshing Service Widget

HarmonyOS smart watch codelab for a service widget (form) that refreshes itself. `EntryFormAbility` fills the widget with mock values (`parameter1..3`), counts every refresh in `preferences`, shows the time of the next update, and re-arms `formProvider.setFormNextRefreshTime` for 5 minutes after each refresh. Tapping the widget sends a `message` card action that triggers an immediate refresh. The app page itself only tells the user to add the widget. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; ArkTS widget (`uiSyntax: "arkts"`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Form Kit (`FormExtensionAbility`, `formBindingData`, `formProvider`, `formInfo`), ArkData (`preferences`), Crypto Architecture Kit (`cryptoFramework.createRandom` for mock data), Ability Kit, Basic Services Kit, Performance Analysis Kit |
| Permissions | None |
| Extensions | `EntryFormAbility` (type `form`, `$profile:form_config`), `EntryBackupAbility` |
| Tested on | Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryformability/EntryFormAbility.ets` | `onAddForm`, `onUpdateForm`, `onFormEvent`; `refreshFormData` and `scheduleNextRefresh` (`REFRESH_INTERVAL_MINUTES = 5`) |
| `entry/src/main/ets/pages/WidgetsView.ets` | Widget UI, `@LocalStorageProp` bindings, `postCardAction` on tap |
| `entry/src/main/ets/pages/MockDataService.ets` | Simulated async fetch (300 ms delay) |
| `entry/src/main/ets/pages/CallStatsService.ets` | Refresh counter and next-update time in the `widget_stats` preferences file |
| `entry/src/main/ets/pages/WidgetModel.ets` | Data model of the three mock parameters |
| `entry/src/main/ets/pages/Index.ets` | App page with a hint text |
| `entry/src/main/resources/base/profile/form_config.json` | Form `widget`, `3*3` only, `updateDuration: 0`, `colorMode: auto` |

The service, model and widget files live in `pages/` (not `services/`), and `WidgetsView.ets` is not listed in `main_pages.json`; the form loads it through `form_config.json`.

## How the refresh works

- `updateDuration: 0` disables periodic system updates, so the chain depends on `setFormNextRefreshTime` being re-armed after every refresh. If one call fails the widget stops refreshing; errors only go to `hilog`.
- 5 minutes is the system minimum for `setFormNextRefreshTime`.
- Payload keys (`parameter1`, `parameter2`, `parameter3`, `callCount`, `nextCallLabel`) must match the `@LocalStorageProp` names in `WidgetsView.ets`.
- To use real data, replace `MockDataService` and add the permissions that source needs (for example `ohos.permission.INTERNET`).

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Install on a watch, then add the widget from the watch's widget picker. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles of how-to repos use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
