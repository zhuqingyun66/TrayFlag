# Ridbowt Tray Flag [![GitHub Release](https://img.shields.io/github/v/release/zhuqingyun66/TrayFlag?label=version)](https://github.com/zhuqingyun66/TrayFlag/releases)

[English](README.en.md) | [Русский](README.ru.md) | 简体中文

**Ridbowt Tray Flag** 是一款轻量级的 Windows IP 地理位置工具，可在系统托盘中直接显示你当前的公网 IP 地址、地理位置和国家旗帜。

无需打开浏览器，即可一眼查看你的外部 IP 地址、大致位置和网络运营商，并随时掌握 IP 的变化。

> 本仓库是 [Ridbowt/TrayFlag](https://github.com/Ridbowt/TrayFlag) 的 Fork，增加了简体中文界面支持。中文版下载见 [Releases](https://github.com/zhuqingyun66/TrayFlag/releases)。

## 🌍 功能

- **国家旗帜指示器** — 在 Windows 系统托盘中查看当前出口的国家旗帜。
- **公网 IP 查询** — 快速查看当前公网 IPv4 或 IPv6 地址。
- **IP 地理位置** — 查看所在国家、城市和网络运营商。
- **Cloudflare WARP 检测** — 检测到 WARP 连接时显示额外指示。
- **自动检查 IP** — 定期检查公网 IP 并刷新位置信息。
- **IP 变化通知** — IP 变化时可选播放音效和显示通知。
- **自适应检查** — 电脑空闲时降低检查频率。
- **快捷操作** — 打开测速、检查 DNS 泄露或在线查看 IP 详情。
- **复制到剪贴板** — 点击右键菜单中的 IP、城市或运营商即可复制。
- **英文、俄文和简体中文** — 可选择界面语言。中文 Windows 首次运行自动使用中文。
- **便携模式** — 设置和日志保存在可执行文件旁。
- **开机自启动** — 登录 Windows 时自动启动。

Ridbowt Tray Flag 是单个可执行文件，无需安装，也不需要额外的资源文件。

## 🚀 使用方法

1. 从 [最新 Release](https://github.com/zhuqingyun66/TrayFlag/releases/latest) 下载中文版压缩包，解压得到 `RidbowtTrayFlag.exe`。
2. 运行该程序。首次运行如遇 SmartScreen 提示（程序未签名），点「更多信息 → 仍要运行」。
3. 等待首次 IP 和位置检测完成。
4. 国家旗帜会出现在 Windows 系统托盘中。

**鼠标操作：**

| 操作 | 说明 |
|---|---|
| 左键单击 | 立即检查 IP 地址 |
| 右键单击 | 打开右键菜单 |

右键菜单可快速查看 IP 信息、打开设置和使用在线工具。点击 IP、城市或运营商可复制对应内容。

## 🔑 IPinfo API 令牌（推荐）

IPinfo API 令牌是可选的，但推荐填写，可让地理位置查询更可靠。

Ridbowt Tray Flag 使用 IPinfo 获取公网 IP 的详细信息，包括城市和网络运营商。不填令牌时使用 IPinfo 的共享公共额度，同一公网 IP 的用户共用，可能偶尔触发限流。填写自己的令牌后使用账号专属额度，免费账号即可。

### 🔐 如何获取令牌

1. 访问 [ipinfo.io](https://ipinfo.io/)，创建免费账号或登录。
2. 打开 [IPinfo 控制台](https://ipinfo.io/dashboard)，复制 API 访问令牌。
3. 打开 Ridbowt Tray Flag 设置，将令牌粘贴到 **ipinfo 令牌（可选）** 一栏。
4. 点击 **确定** 保存。

令牌仅用于从 IPinfo 获取 IP 信息。

> **隐私提示：** 请妥善保管令牌，不要公开分享，也不要出现在截图中。

### ⚠️ 令牌泄露时

如果你不慎公开了令牌，请联系 [IPinfo 支持](https://ipinfo.io/support) 申请新令牌，然后在设置中替换。

## ⚙️ 设置

| 设置 | 说明 |
|---|---|
| 语言 | 选择英文、俄文或简体中文 |
| 更新间隔 | IP 检查间隔（5–600 秒） |
| 空闲判定时间 | 多久无操作后进入空闲模式（0–120 分钟） |
| IPinfo 令牌 | 填写可选的 API 令牌 |
| 音效音量 | 关闭、低、中、高 |
| 气泡通知 | 启用或禁用通知 |
| 开机自启动 | 登录 Windows 时自动启动 |
| 便携模式 | 设置和日志保存在程序旁 |

点击 **确定** 后更改生效。

## 🖼️ 截图

| 菜单 | 设置 | 关于 |
|:---:|:---:|:---:|
| ![菜单](screenshots/01_RidbowtTrayFlag-menu-EN.png) | ![设置](screenshots/02_RidbowtTrayFlag-settings-EN.png) | ![关于](screenshots/03_RidbowtTrayFlag-about-EN.png) |

## 🛠️ 从源码构建

**要求：**

- Windows 10 或 Windows 11（64 位）
- Lazarus IDE 和 Free Pascal 编译器
- PowerShell 7 或更高版本

构建步骤：

1. 克隆或下载本仓库。
2. 如有需要，修改 `BuildResources.ps1` 开头的 `fpcres.exe` 和 `lazbuild.exe` 路径。
3. 在项目目录打开 PowerShell 7，运行：

        .\BuildResources.ps1

脚本会准备所需资源，并在项目目录生成 `RidbowtTrayFlag.exe`。

## 📦 第三方资源

- Inter 字体 — https://rsms.me/inter/
- Twemoji — https://github.com/jdecked/twemoji
- 国家旗帜 — https://github.com/lipis/flag-icons
- 音效 — Universfield（Error 08、New notification 09）— https://pixabay.com/users/universfield-28281460/
- 应用图标 — Magnific — https://www.flaticon.com/free-icon/place_449970

第三方许可证文件位于 `LICENSES` 目录。

## 📄 许可证

Ridbowt Tray Flag 采用 [MIT License](LICENSE)。

## 🔎 关键词

IP 地理位置、托盘旗帜、出口 IP、公网 IP 查询、Windows 托盘 IP、IP 变化通知、外部 IP 跟踪。
