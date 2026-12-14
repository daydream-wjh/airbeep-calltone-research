# AirBeep

[![访客统计](https://visitor-badge.laobi.icu/badge?page_id=daydream-wjh.airbeep-calltone-research&left_text=Visitors&logo=github)](#访客统计)

> 🌍 **Languages:** English | [简体中文 (Simplified Chinese)](./README_zh-CN.md)

AirBeep is an iOS utility that silences the built-in call-recording disclosure tones. Flip one switch to replace the start and stop sounds with equal-length silence; flip it again to restore the original files from the automatic backup.


## Features

- One switch to silence the call-recording start and stop tones.
- Automatic backup of the original tone files before the first change — the backup is kept and never overwritten.
- File read-back verification after every write.
- One-tap restoration from the local backup.
- English and Simplified Chinese UI.

## How it works

AirBeep requests scoped container access for these system files:

- `/var/mobile/Library/CallServices/Greetings/default/StartDisclosureWithTone.m4a`
- `/var/mobile/Library/CallServices/Greetings/default/StopDisclosure.caf`

The replacement files are based on the silent assets from AirliftSilence and keep the original durations. Backups are stored in the app's Documents directory under `AirBeepBackups`.

## Requirements

- A physical iPhone or iPad running one of the supported iOS/iPadOS releases:
  - **iOS/iPadOS 27.0 – 27.2 B2**
- Xcode 27 or newer for local builds.
- The provided GitHub Actions workflow builds an unsigned IPA in the cloud.

> AirBeep relies on non-public system behavior. Compatibility can change between iOS releases. Removing a recording disclosure can affect whether another party is notified that a call is being recorded. Use the app only where permitted by local law and with the required consent.

## Build

Open `airbeep.xcodeproj`, select the `airbeep` target, set your signing team, and build to a physical device.

For an unsigned IPA, run the `Release unsigned IPA` workflow in GitHub Actions. The artifact is named `airbeep-v<version>-unsigned.ipa`.

## Credits

- [AirliftSilence](https://github.com/YiHoooong/AirliftSilence) for the silent tone assets and replacement research.
- [airlift](https://github.com/0xjohnnydev/airlift) by 0xjohnny for the AirTraffic and Airlock research retained in the project dependencies.
- [Placard](https://github.com/frs0n/placard) contributors for the original iOS project structure and container-access implementation.

## License

AirBeep is released under the [GNU General Public License v3.0](LICENSE).

## 访客统计

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/visitor-stats/visitor-trend-dark.svg">
  <img alt="访客趋势折线图：GitHub 官方流量统计的每日页面浏览量与独立访客数" src="docs/assets/visitor-stats/visitor-trend-light.svg" width="860">
</picture>

折线图数据来自 GitHub 官方 Traffic API：蓝线是每日页面浏览量（PV），橙线是每日独立访客数（UV，按日去重）。GitHub 只保留最近 14 天明细，[GitHub Actions 工作流](.github/workflows/visitor-stats.yml)每天把最新数据合并进[仓库内历史记录](docs/assets/visitor-stats/history.json)，再绘制成最近 30 天的趋势图（不足 30 天时展示已有全部天数）。

顶部访客徽章由第三方按图片加载次数计数，与这里的 GitHub 官方流量口径不同，两者数值会有差异；徽章与图表都只与仓库页面有关。
