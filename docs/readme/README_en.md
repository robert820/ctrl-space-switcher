<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | Ctrl+Space Switcher" width="300" />
</a>

<h1>Ctrl+Space Switcher</h1>

<p>Restore the classic Ctrl+Space IME toggle shortcut on Windows 10 / 11</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <a href="README_zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="https://github.com/robert820/ctrl-space-switcher/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/ctrl-space-switcher?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> This software is proprietary freeware. See [LICENSE](../../LICENSE) for terms.

<p align="center"><img src="../../images/應用程式執行畫面.png" alt="Ctrl+Space Switcher" width="640" /></p>

## Key Features

- **Smart two-layer listening**: Runs in the background with very low resource use and switches to a fallback handler when another program grabs the same hotkey.
- **Clear conflict reporting**: When the key is taken, the window shows the reason and the likely program name, and never closes other applications on its own.
- **Automatic detection and recovery**: Once the conflicting program exits, it returns to the lightweight listener and shows a tray notice without a manual restart.
- **Input-method cycling with full-screen protection**: Cycles through your installed Chinese input methods and lets keys pass through during full-screen games or video playback.
- **Portable tool**: A single executable with optional start-with-Windows and minimize-to-tray.

## Download & Verification

Visit [GitHub Releases](https://github.com/robert820/ctrl-space-switcher/releases/latest) to download the latest version and view release notes.

| File | Size | VirusTotal |
| --- | --- | --- |
| `CtrlSpaceSwitcher-v1.0.1.exe` | `9.40 MB` | [VirusTotal](https://www.virustotal.com/gui/file/e631b8bc6c9050acb4118d9600e7e089887ff8baf2b142e71abc200392e75ccc) |

<details><summary><strong>SHA-256 Hash and Verification Command</strong></summary>

`e631b8bc6c9050acb4118d9600e7e089887ff8baf2b142e71abc200392e75ccc`

```powershell
certutil -hashfile CtrlSpaceSwitcher-v1.0.1.exe SHA256
```

</details>

## System Requirements

| OS | Support | Notes |
| --- | --- | --- |
| Windows 11 / 10 (64-bit / 32-bit) | Full Support | v1.0.1 launch and direct close (`CloseAction=2`, exit code 0) verified on Win10 64/32-bit |
| Windows 8.1 / 8 (64-bit / 32-bit) | Full Support | v1.0.1 launch and direct close (`CloseAction=2`, exit code 0) verified on 64/32-bit VMs |
| Windows 7 SP1 (64-bit / 32-bit) | Full Support | v1.0.1 launch and direct close (`CloseAction=2`, exit code 0) verified on 64/32-bit VMs |

## Support & Official Page

- DEI 3C official blog (overview, guides and updates): [blog.dei3c.com](https://blog.dei3c.com/2026/11/ctrl-space-switcher.html)
- Downloads and release notes: [GitHub Releases](https://github.com/robert820/ctrl-space-switcher/releases/latest)
- Issues: [GitHub Issues](https://github.com/robert820/ctrl-space-switcher/issues)

## License & Third-Party Notices

- License: [LICENSE](../../LICENSE)
- Third-Party Notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
