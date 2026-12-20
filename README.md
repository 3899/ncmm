<a href="https://github.com/3899/ncmm">
  <img src="https://socialify.git.ci/3899/ncmm/image?description=1&descriptionEditable=%E5%9F%BA%E4%BA%8E%20Go%20%E7%9A%84%E7%BD%91%E6%98%93%E4%BA%91%E9%9F%B3%E4%B9%90%E4%BA%BA%E5%8A%A9%E6%89%8B%EF%BC%9A%E4%B8%80%E9%94%AE%E7%AD%BE%E5%88%B0%E3%80%81%E8%87%AA%E5%8A%A8%E4%BB%BB%E5%8A%A1%E3%80%81%E6%8E%A5%E5%8A%9B%E5%88%B7%E6%92%AD&font=Source%20Code%20Pro&logo=https%3A%2F%2Fp6.music.126.net%2Fobj%2Fwo3DlcOGw6DClTvDisK1%2F62177614927%2F22ad%2F1953%2Fa6cf%2Fe7007953d5942445a0444ca346bd06be.png%3Fraw%3Dtrue&name=1&owner=1&pattern=Floating%20Cogs&theme=Auto" alt="ncmm" />
</a>

<div align="center">
  <br/>

  <div>
    <a href="./LICENSE">
      <img
        src="https://img.shields.io/github/license/3899/ncmm?style=flat-square"
      />
    </a>
    <a href="https://github.com/3899/ncmm/releases">
      <img
        src="https://img.shields.io/github/v/release/3899/ncmm?style=flat-square"
      />
    </a>
    <a href="https://github.com/3899/ncmm/releases">
      <img
        src="https://img.shields.io/github/downloads/3899/ncmm/total?style=flat-square"
      />  
    </a>
    <a href="https://github.com/3899/ncmm/pkgs/container/ncmm">
      <img
        src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fghcr-badge.elias.eu.org%2Fapi%2F3899%2Fncmm&query=downloadCount&style=flat-square&logo=docker&label=Docker%20Pulls&color=2496ed"
      />
    </a>
    <a href="https://github.com/3899/ncmm/pkgs/container/ncmm">
      <img
        src="https://ghcr-badge.egpl.dev/3899/ncmm/size?color=%23FF7F50&tag=latest&style=flat-square"
      />
    </a>
  </div>
</div>

# 🎵 ncmm

`ncmm` 是一个基于 Go 开发的网易云音乐一站式任务管理工具，同时提供命令行与 WebUI，面向音乐人、黑胶 VIP 和普通账号使用。

项目支持日常签到、云贝与成长值任务、音乐人任务、歌曲播放、图文动态、每日推歌、会员礼品和乐迷团打卡，并提供多账号管理、定时调度、收益统计、运行日志与失败通知。

---

## 🚀 核心功能

- **WebUI 管理工作台**：统一管理账号（支持 Cookie 状态持久化与手动检测）、任务、配置、插件、日志和系统状态，支持明暗主题。
- **多账号登录与隔离**：支持二维码（macOS 桌面端 / Web 网页端）、Cookie（统一兼容数组/Jar/嵌套 JSON/Netscape/Header）、免滑块 macOS / iOS / Web 滑块 / PC 手机号和 CookieCloud 登录（macOS 通道支持自定义设备名称、机型与系统版本）。
- **任务自动化**：覆盖日常签到、独立云贝中心任务（含实验性协议/广告任务与动态易盾 checkToken）、播放（支持 `legacy` / 独立 `web` / 独立 `macos` 引擎）、音乐人、图文动态、每日推歌、会员礼品、乐迷团打卡以及**共享歌曲池并发互刷**。
- **数据统计与诊断**：展示云贝（全量分页收入 + 只读今日提现统计）、VIP 成长值、账号状态、最近 7 日有效播放量及三态运行结果（成功 / 部分失败 / 失败），支持 `--verbose` 轻量脱敏诊断。
- **定时调度、插件生态与通知**：任务可独立设置 cron，支持外部与内置机器人插件（`ncmmbot` / 飞书 / Telegram / 提现等）及多种失败通知通道（含多目标 Webhook）。
- **安全与数据管理**：提供密码保护、会话安全、配置备份和 `--home` 工作区隔离。

---

## ⚡ 快速上手

### 启动 WebUI（推荐）

```bash
./ncmm web
```

启动后访问 [http://127.0.0.1:3899](http://127.0.0.1:3899)，首次打开按页面提示设置管理员密码。详细操作见 [WebUI 使用说明](docs/webui.md)。

### 使用命令行

```bash
./ncmm  cookie 'MUSIC_U=你的Cookie值;' -m
./ncmm  task
```

普通任务命令不会启动 WebUI。命令参数、独立任务和登录方式见 [命令行使用说明](docs/cli.md)。

---

## 🖼️ WebUI 预览

![NCMM WebUI 仪表盘](./static/webui-dashboard-light.png)

[查看完整功能说明与界面预览](docs/webui.md)

---

## 📚 详细文档

为了获得更好的阅读体验，本项目的详细使用手册已拆分为以下子文档：

* 🖥️ [WebUI 使用说明](docs/webui.md) — 启动方式、账号管理、定时任务、安全设置和完整界面预览。
* 🎶 [共享歌曲池使用指南](docs/shared-pool.md) — 社区互助听歌原理、快速接入、零 Cookie 音乐人绑定、达标停播/低速维稳策略及配置说明。
* ⚙️ [配置文件详解](docs/configuration.md) — 了解 `config.yaml` 详细配置字段及各项任务开关说明。
* 🧩 [插件机制与开发标准](docs/plugin.md) — 了解插件安装、WebUI 托管、内置机器人插件及自定义开发规范。
* 🔔 [失败通知](docs/notify.md) — 运行失败汇总推送（Webhook / 多目标 Webhooks / Bark / TG / 钉钉等，通道配置独立 `notify.yaml`）。
* 🪟 [Windows 运行指南](docs/windows.md) — 了解 Windows 前台运行、无窗口一键启动和停止方式。
* 🐳 [Docker 部署指南](docs/docker.md) — 了解如何通过 Docker/Docker Compose 一键部署并配合定时任务运行。
* 🐲 [青龙 / 呆呆面板部署指南](docs/qinglong.md) — 了解如何在青龙面板（Qinglong）与呆呆面板（Dumb-Panel）中订阅部署并配置自动化打卡任务。
* 📖 [命令行使用说明](docs/cli.md) — 查看完整的命令树、通用参数以及所有子命令的使用实例。
* 👥 [多账号隔离最佳实践](docs/multi-accounts.md) — 学习如何使用 `--home` 管理多个粉丝账号，实现全自动接力刷量。
* 📝 [版本更新记录](docs/changelog.md) — 查看历史版本的新增功能、架构优化与 Bug 修复记录。

---

## ⚠️ 免责声明

本项目仅供学术研究和 Golang 学习探讨之用，请勿用于任何商业用途或违反网易云音乐服务条款的行为。对于使用本项目带来的任何账号封禁、数据丢失等不良后果，由使用者自行承担，本项目不提供任何连带保证。

---

## 🎖️ 鸣谢

### 👥 贡献者

感谢大家为 ncmm 做出的宝贵贡献！欢迎通过 Issues 反馈问题与建议。

<a href="https://github.com/3899/ncmm/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=3899/ncmm" />
</a>

### 🌱 社区支持

[LINUX DO](https://linux.do/)

### 📦 参考项目
| 项目 | 说明 |
| :--- | :--- |
| [chaunsin/netease-cloud-music](https://github.com/chaunsin/netease-cloud-music) | 网易云音乐 API |
| [crossgg/netease-cloud-music](https://github.com/crossgg/netease-cloud-music) | 网易云音乐人任务 |
| [NeteaseCloudMusicApiEnhanced/api-enhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced) | 网易云音乐API接口 |
| 所有依赖的开源项目 | |
