# 拍弧 CueArc · 下载中心

用摄像头练指挥。打开[教学](https://james-chenyuhang987.github.io/CueArc/?page=teach)跟着手型练习，或在[网页版创作一首乐曲](https://james-chenyuhang987.github.io/CueArc/?page=file)，试听后直接指挥。桌面版还支持 AI 编曲、手机指挥与完整项目导出。

**[直接体验网页版](https://james-chenyuhang987.github.io/CueArc/)** · [最新版](https://github.com/James-chenyuhang987/CueArc-Releases/releases/latest) · [所有版本](https://github.com/James-chenyuhang987/CueArc-Releases/releases) · [源码](https://github.com/James-chenyuhang987/CueArc)

## 下载桌面版

| 系统 | 选择对应的启动包 | 完整解压后双击 |
| --- | --- | --- |
| macOS · Apple 芯片 | [CueArc-macOS.zip](https://github.com/James-chenyuhang987/CueArc-Releases/releases/latest/download/CueArc-macOS.zip) | `Start-CueArc.command` |
| Windows · x64 | [CueArc-Windows.zip](https://github.com/James-chenyuhang987/CueArc-Releases/releases/latest/download/CueArc-Windows.zip) | `Start-CueArc.bat` |

解压时保留文件夹结构。启动后浏览器会自动打开，演奏期间请保留终端窗口。教学、游戏和规则写谱无需密钥。想使用 ACE-Step，请[单独配置音乐服务](https://github.com/James-chenyuhang987/CueArc/blob/main/docs/DEVELOPMENT.md#本地-ace-step)。

**第一次使用**　进入「指挥教学 → 第一课」，看示范、分步练习，再开启摄像头跟练。想制作自己的音乐，点「创作与指挥」，依次安排时长、拍号和配器，生成并试听后开始演奏。

**升级前**　保留旧目录，备份 `output/` 下的作品及个人配置。将新版本解压到新目录。GitHub 自动生成的 Source code 压缩包只包含下载说明和发布配置，完整源码在[主仓库](https://github.com/James-chenyuhang987/CueArc)。

## 版本与校验

请查看左上角版本号。网页版和桌面版均为 v1.2.0。网页版作品保存在当前浏览器中，与桌面项目分开。

[v1.2.0 发布说明](versions/v1.2.0/README.md) · [校验文件](versions/v1.2.0/SHA256SUMS.txt) · [对应源码](https://github.com/James-chenyuhang987/CueArc/tree/v1.2.0)

在下载目录中计算启动包的 SHA-256，与对应版本的 `SHA256SUMS.txt` 中同名文件的值比较。

macOS 终端

```bash
shasum -a 256 CueArc-macOS.zip
```

Windows PowerShell

```powershell
Get-FileHash .\CueArc-Windows.zip -Algorithm SHA256
```

本仓库同步主仓库通过启动测试的原始 ZIP。每个版本保存源码提交号、发布说明和校验值。同步时核对主仓库标签、校验文件和两个压缩包，全部一致才发布。

[使用指南](https://github.com/James-chenyuhang987/CueArc/blob/main/docs/USER_GUIDE.md) · [更新日志](https://github.com/James-chenyuhang987/CueArc/blob/main/CHANGELOG.md) · [反馈问题](https://github.com/James-chenyuhang987/CueArc/issues) · [第三方声明](https://github.com/James-chenyuhang987/CueArc/blob/main/THIRD_PARTY_NOTICES.md)

Copyright (c) 2026 James Chen · [MIT License](LICENSE)
