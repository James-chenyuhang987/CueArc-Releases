# 拍弧 CueArc 桌面版

**用摄像头学指挥，亲手带领一支乐团。** CueArc 支持手势教学、拍型练习、多轨乐曲创作及指挥，桌面版还支持 AI 编曲、手机指挥与完整项目导出。

[直接体验网页版](https://james-chenyuhang987.github.io/CueArc/) · [最新正式版本](https://github.com/James-chenyuhang987/CueArc-Releases/releases/latest) · [所有版本](https://github.com/James-chenyuhang987/CueArc-Releases/releases) · [源码](https://github.com/James-chenyuhang987/CueArc)

---

## 快速下载与使用

**最新版 v1.8.0**

「曲目挑战」和双手排练现在并排示范两手动作，左手提示放慢，右手保持原速。在「设置 → 声音」可调节总音量、静音和试听。桌面版还可选用 ChatGPT 或 Gemini 订阅进行问答、编配和写谱，使用前需登录相应客户端。v1.7.1 用户可在「设置 → 设备与更新」检查更新。

| 适用电脑 | 下载文件 | 安装与启动 |
| --- | --- | --- |
| Mac · Apple 芯片（M 系列） | **[下载 macOS DMG](https://github.com/James-chenyuhang987/CueArc-Releases/releases/latest/download/CueArc-macOS-arm64.dmg)** · [备用 App ZIP](https://github.com/James-chenyuhang987/CueArc-Releases/releases/latest/download/CueArc-macOS-arm64.zip) | 打开 DMG，将 CueArc 拖入「应用程序」。 |
| Mac · Intel 芯片 | **[下载 macOS DMG](https://github.com/James-chenyuhang987/CueArc-Releases/releases/latest/download/CueArc-macOS-x64.dmg)** · [备用 App ZIP](https://github.com/James-chenyuhang987/CueArc-Releases/releases/latest/download/CueArc-macOS-x64.zip) | 打开 DMG，将 CueArc 拖入「应用程序」。 |
| Windows 10 / 11 · 64 位 | **[下载 Windows Setup](https://github.com/James-chenyuhang987/CueArc-Releases/releases/latest/download/CueArc-Windows-x64-Setup.exe)** | 双击安装程序，从桌面 CueArc 图标或开始菜单启动。 |

### Mac 安装

Mac 需使用 macOS 14 或更新版本。

1. 在苹果菜单  →「关于本机」确认芯片型号，下载对应的 DMG 文件并双击打开。
2. 将 **CueArc** 拖入 **Applications（应用程序）**，安装后可通过 Finder、「应用程序」或 Spotlight 打开 CueArc，也可以将它保留在 Dock 中。

使用备用 ZIP 时，解压后将 CueArc.app 移到「应用程序」。

### Windows 安装

1. 双击下载的 **CueArc-Windows-x64-Setup.exe**，按照安装向导完成安装。
2. 双击桌面上自动生成的 **CueArc** 快捷方式，或从开始菜单搜索并打开 CueArc。

> CueArc 会在独立窗口中运行。内置本地服务、音源及手势识别模型，无需另外安装 Python 或 Node.js。退出应用会关闭本地服务。

macOS 应用目前使用临时代码签名，尚未通过 Apple 公证；Windows 安装程序尚无商业代码签名。如果系统出现首次打开的安全提示，请先确认来自本仓库并核对校验值。macOS 可在「系统设置 → 隐私与安全性」中查看首次打开提示，并在确认来源后选择「仍要打开」。有关系统处理方式见 [Apple 支持](https://support.apple.com/zh-cn/102445)。

---

## 第一次使用

进入「指挥教学 → 第一课」，看示范、分步练习，再允许摄像头访问。想制作自己的音乐，点「创作与指挥」，依次安排时长、拍号和配器，生成并试听后开始演奏。

教学、游戏和规则写谱无需密钥。Intel Mac 版使用随包提供的内置 SoundFont 音源，若想切换至可选 FluidSynth 渲染器，可自行安装。ACE-Step 等音乐服务需[单独配置](https://github.com/James-chenyuhang987/CueArc/blob/main/docs/DEVELOPMENT.md#本地-ace-step)。

## 升级与作品数据

新版将作品、音轨、设置和模型凭据保存在用户数据目录，后续覆盖安装时保留这些文件。

| 系统 | 数据目录 |
| --- | --- |
| macOS | `~/Library/Application Support/CueArc/` |
| Windows | `%APPDATA%\CueArc\` |

在应用菜单「文件 → 打开作品与配置目录」可直接查看。

从 v1.2.0 或以前的 ZIP 版升级时，先关闭旧应用，保留并备份旧包。首次打开新版后，将旧包的 `output/` 和 `config.env` 复制到新版数据目录。若旧版已保存语言模型配置，将旧包 `CueArc/_internal/.secrets/` 中的文件复制到新版数据目录的 `.secrets/`，注意保护密钥。

## 版本与校验

[v1.8.0 发布说明](versions/v1.8.0/README.md) · [SHA-256 校验文件](versions/v1.8.0/SHA256SUMS.txt) · [对应源码](https://github.com/James-chenyuhang987/CueArc/tree/v1.8.0)

在下载目录计算安装包的 SHA-256，与对应版本的 `SHA256SUMS.txt` 中同名文件的值比较。

macOS 终端

```sh
shasum -a 256 CueArc-macOS-arm64.dmg
```

Windows PowerShell

```powershell
Get-FileHash .\CueArc-Windows-x64-Setup.exe -Algorithm SHA256
```

本下载仓库同步主仓库通过安装与启动测试的正式安装包。每个版本保留源码提交号、发布说明与校验值。GitHub 自动生成的 Source code 压缩包包含本下载仓库的配置与说明，完整项目源码请访问 [CueArc 主仓库](https://github.com/James-chenyuhang987/CueArc)。

[使用指南](https://github.com/James-chenyuhang987/CueArc/blob/main/docs/USER_GUIDE.md) · [更新日志](https://github.com/James-chenyuhang987/CueArc/blob/main/CHANGELOG.md) · [反馈问题](https://github.com/James-chenyuhang987/CueArc/issues) · [第三方声明](https://github.com/James-chenyuhang987/CueArc/blob/main/THIRD_PARTY_NOTICES.md)

Copyright (c) 2026 James Chen · [MIT License](LICENSE)
