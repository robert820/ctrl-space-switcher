<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Ctrl+Space 输入法切换器 (Ctrl+Space Switcher)" width="300" />
</a>

<h1>Ctrl+Space 输入法切换器 (Ctrl+Space Switcher)</h1>

<p>在 Windows 10 / 11 找回经典 Ctrl+Space 中英文输入法切换快捷键</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/ctrl-space-switcher/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/ctrl-space-switcher?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本软件为闭源免费软件（Freeware），授权条款请见 [LICENSE](../../LICENSE)。

<p align="center"><img src="../../images/應用程式執行畫面.png" alt="Ctrl+Space 输入法切换器 (Ctrl+Space Switcher)" width="640" /></p>

## 主要功能

- **智能双层监听**：平时以极低资源在背景运作；遇到其他软件抢用相同快捷键时自动切换至备援处理模式。
- **快捷键冲突清楚提示**：按键被占用时，接口标示原因与可能占用的程序名称，且不擅自关闭其他应用程序。
- **自动侦测与即时恢复**：冲突程序关闭后自动切回标准轻量监听并在右下角提示，不需手动重开。
- **多输入法循环与全屏幕防误触**：让已安装的多套中文输入法依序轮换；侦测到全屏幕游戏或影音播放时自动放行按键。
- **免安装绿色工具**：单一运行档，可选「开机自动启动」与「最小化常驻系统匣」。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/ctrl-space-switcher/releases/latest) 下载最新版本与查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| `CtrlSpaceSwitcher-v1.0.1.exe` | `9.40 MB` | [VirusTotal](https://www.virustotal.com/gui/file/e631b8bc6c9050acb4118d9600e7e089887ff8baf2b142e71abc200392e75ccc) |

<details><summary><strong>SHA-256 哈希值与验证指令</strong></summary>

`e631b8bc6c9050acb4118d9600e7e089887ff8baf2b142e71abc200392e75ccc`

```powershell
certutil -hashfile CtrlSpaceSwitcher-v1.0.1.exe SHA256
```

</details>

## 系统需求

| 操作系统 | 支持状态 | 说明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit / 32-bit) | 完整支持 | v1.0.1 已于 Win10 64/32 位实测启动与关闭（`CloseAction=2`，退出码 0） |
| Windows 8.1 / 8 (64-bit / 32-bit) | 完整支持 | v1.0.1 已于 64/32 位实测启动与关闭（`CloseAction=2`，退出码 0） |
| Windows 7 SP1 (64-bit / 32-bit) | 完整支持 | v1.0.1 已于 64/32 位实测启动与关闭（`CloseAction=2`，退出码 0） |

## 支持与官方专页

- DEI 3C 官方博客（介绍、教程与更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/11/ctrl-space-switcher.html)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/ctrl-space-switcher/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/ctrl-space-switcher/issues)

## 授权与第三方声明

- 授权条款：[LICENSE](../../LICENSE)
- 第三方组件授权声明：[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
