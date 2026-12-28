<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Ctrl+Space 輸入法切換器 (Ctrl+Space Switcher)" width="300" />
</a>

<h1>Ctrl+Space 輸入法切換器 (Ctrl+Space Switcher)</h1>

<p>在 Windows 10 / 11 找回經典 Ctrl+Space 中英文輸入法切換快捷鍵</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/ctrl-space-switcher/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/ctrl-space-switcher?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本軟體為閉源免費軟體（Freeware），授權條款請見 [LICENSE](LICENSE)。

<p align="center"><img src="images/應用程式執行畫面.png" alt="Ctrl+Space 輸入法切換器 (Ctrl+Space Switcher)" width="640" /></p>

## 主要功能

- **智慧雙層監聽**：平時以極低資源在背景運作；遇到其他軟體搶用相同快捷鍵時自動切換至備援處理模式。
- **快捷鍵衝突清楚提示**：按鍵被佔用時，介面標示原因與可能佔用的程式名稱，且不擅自關閉其他應用程式。
- **自動偵測與即時恢復**：衝突程式關閉後自動切回標準輕量監聽並在右下角提示，不需手動重開。
- **多輸入法循環與全螢幕防誤觸**：讓已安裝的多套中文輸入法依序輪換；偵測到全螢幕遊戲或影音播放時自動放行按鍵。
- **免安裝綠色工具**：單一執行檔，可選「開機自動啟動」與「最小化常駐系統匣」。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/ctrl-space-switcher/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| `CtrlSpaceSwitcher-v1.0.1.exe` | `9.40 MB` | [VirusTotal](https://www.virustotal.com/gui/file/e631b8bc6c9050acb4118d9600e7e089887ff8baf2b142e71abc200392e75ccc) |

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`e631b8bc6c9050acb4118d9600e7e089887ff8baf2b142e71abc200392e75ccc`

```powershell
certutil -hashfile CtrlSpaceSwitcher-v1.0.1.exe SHA256
```

</details>

> 本執行檔未購買商業 EV 程式碼簽章，部分防毒軟體可能出現啟發式誤報，建議下載後比對上方 SHA-256 雜湊值。

## 系統需求

| 作業系統 | 支援狀態 | 說明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit / 32-bit) | 完整支援 | v1.0.1 已於 Win10 64/32 位元實測啟動與關閉（`CloseAction=2`，結束碼 0） |
| Windows 8.1 / 8 (64-bit / 32-bit) | 完整支援 | v1.0.1 已於 64/32 位元實測啟動與關閉（`CloseAction=2`，結束碼 0） |
| Windows 7 SP1 (64-bit / 32-bit) | 完整支援 | v1.0.1 已於 64/32 位元實測啟動與關閉（`CloseAction=2`，結束碼 0） |

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

因獨立開發者工具未購買商業 EV 程式碼簽章，首次執行可能觸發 SmartScreen 警告。請點擊「**其他資訊**」→「**仍要執行**」，並確認檔案 SHA-256 與上方驗證表一致。

</details>

## 支援與官方專頁

- DEI 3C 官方部落格（介紹、教學與更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/11/ctrl-space-switcher.html)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/ctrl-space-switcher/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/ctrl-space-switcher/issues)

## 授權與第三方聲明

- 授權條款：[LICENSE](LICENSE)
- 第三方元件授權聲明：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
