<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-night-zh-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-night-zh-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-night-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-night-zh-light.webp" width="880" alt="演出当晚。怎么准备场地，当晚怎么做。"></picture>

[English](Show-night) · **简体中文**

仓库里有两份流程单（英文）：

- [docs/show-night.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/show-night.md) 用于真正的活动：要问场地什么，开门前检查什么，演出中怎么用工作人员页面，出问题怎么办。
- [docs/rehearsal-night.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/rehearsal-night.md) 用于第一次真正的活动之前，和朋友们彩排一次。

## 简短版

1. **提前几天：** 准备好场地的演出信息和工作人员密码（`npm run staff-code`）。请场地给手环留一个固定的 Wi-Fi 信道。
2. **开门前：** 对中继运行 `npm run preflight`，确认可以开门。所有手环都连上场地的 Wi-Fi，在每个手环上运行 `show`，确认已经连到中继。
3. **演出中：** 工作人员用自己场地的 `/staff` 页面收反馈、发通知、改时间、关掉某张卡片、公布开场曲。
4. **场地时间 06:00：** 这一晚自动结束。手机重新开始，手环回到显示字母的状态。提前离开的人可以在手环上 UNPAIR。同时按住两个按键 3 秒可以关掉手环；没有配对、也没插电的手环，30 分钟后会自己关机。

线上中继只有一台机器，按每个场地约 100 人规划。这个数字背后的测量见 [What is not done](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/not-done.md)（英文）。
