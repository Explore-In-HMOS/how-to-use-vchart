# How to use Vchart

HarmonyOS smart watch codelab for the third-party `@visactor/harmony-vchart` OHPM package. A vertical, looping `Swiper` shows 15 chart pages, each a title and a 140 x 140 `VChart`: line, bar, area, pie, radar, scatter, gauge, treemap, funnel, heatmap, word cloud, rose, sunburst, box plot and dual axis, all with hard-coded sample data. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI, Ability Kit, Performance Analysis Kit, Core File Kit (template backup ability) |
| Third-party OHPM | `@visactor/harmony-vchart` `^1.13.5` (root and `entry/oh-package.json5`) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `ChartSwiper` entry: vertical `Swiper` over the chart list |
| `entry/src/main/ets/components/ChartPage.ets` | One chart page: title and `VChart({ spec, w: 140, h: 140 })` |
| `entry/src/main/ets/viewmodels/ChartViewModel.ets` | Ordered list of `{ title, spec }` items |
| `entry/src/main/ets/services/ChartSpecs.ets` | The 15 chart spec objects with sample data |
| `entry/src/main/ets/interfaces/ChartInterfaces.ets` | Typed spec and datum interfaces, `ChartSpec` union |

## Adding a chart

1. Add the datum and spec interfaces in `ChartInterfaces.ets` and extend the `ChartSpec` union (ArkTS forbids untyped object literals).
2. Add the spec constant in `ChartSpecs.ets`.
3. Add `{ title, spec }` to `ChartViewModel.specs`; titles are the `ForEach` keys, so keep them unique.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` and downloads `@visactor/harmony-vchart` (needs network access to the OHPM registry).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `oh_modules/`.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
