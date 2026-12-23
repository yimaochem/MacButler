<div align="center">

![MacButler 橫幅](docs/images/banner.png)

# Mac管家 · MacButler

**面向黑蘋果與白蘋果（Intel / Apple Silicon）的 macOS 系統管理與硬體控制工具**

系統監控 · 效能與風扇 · AlienFX 燈效 · 驅動程式更新 · 手機互聯

![version](https://img.shields.io/badge/version-2.3.386-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Releases 下載](https://github.com/yimaochem/MacButler/releases) · [Issues 回饋](https://github.com/yimaochem/MacButler/issues)

[**⬇️ 下載最新版 2.3.386**](https://github.com/yimaochem/MacButler/releases/download/v2.3.386/MacButler-2.3.386.dmg) · [更新說明](https://github.com/yimaochem/MacButler/releases/tag/v2.3.386) · [更新日誌](CHANGELOG.md) · [QQ 群內下載](https://qm.qq.com/q/ruk08zQTZg)

</div>

---

Mac管家（MacButler）是一款面向黑蘋果、原裝 Mac（Intel / Apple Silicon）的 macOS 系統管理與硬體控制工具，將常用系統能力整合進一個原生 SwiftUI 應用：**即時監控、效能模式與風扇調速、燈光控制、驅動程式更新、一鍵診斷、EFI 備份、手機互聯**，共 14 個功能頁，側邊欄可自訂顯示項目。

風扇、感測器、鍵盤背光、電池與顯示卡遙測盡量直連真實硬體通道；專案從 Alienware 實機調校起步，現已擴展到 **24 個機型檔案**（Alienware、聯想拯救者、Dell、榮耀、華碩天選、原裝 Mac 與桌上型電腦）。不同機型能力不同——能讀取就如實顯示，讀不到就標示「不可用 / 不適用」並說明原因，不偽造、不填入假資料。歡迎其他機型使用者透過「一鍵診斷」匯出診斷包，一起完善適配。

> **安裝提示**：首次開啟若被 Gatekeeper 攔截，請右鍵 `Mac管家.app` →「開啟」即可；安裝包為開發者自簽章、未公證。

## 介面預覽

| 系統總覽 | 效能模式 | 燈光控制 |
|:---:|:---:|:---:|
| ![系統總覽](docs/images/overview.png) | ![效能模式](docs/images/performance.png) | ![燈光控制](docs/images/lighting.png) |
| 一屏掌握整機狀態 | 五檔散熱 + 智慧自動升降 | AlienFX 分區燈效與滑鼠設定 |

> 截圖取自 Mac管家 2.3.364 真機介面（黑藍主題 · 1180×812），未做後期修飾。

## 功能一覽

- **監控**：系統總覽（機型、CPU / GPU、風扇、電池、磁碟與取樣鏈狀態）；即時監控（15 分鐘溫度曲線、網路速率與程序排行）；一鍵診斷（唯讀檢查系統、效能與驅動通道，不可用時說明原因）。
- **調節**：效能模式（五檔散熱、智慧自動升降、手動 / 全速風扇）；燈光控制（AlienFX 機身 / 鍵盤 / 滑鼠分區燈效、亮度、滑鼠按鍵與 DPI）；控制面板（選單列圖示、監控項目、排序與即時預覽）；網路修復（Cloudflare 測速、網路診斷與可回退修復）。
- **維護**：清理垃圾（系統 / 瀏覽器 / 開發工具快取與日誌、釋放記憶體檔案快取）；應用程式管理（依大小檢視、定位與解除安裝、檢查更新）；驅動程式更新（NullMoth / WhateverXe、AMD 驅動與 NootedRed / NootRX 狀態）；備份中心（唯讀備份 OC-ESP EFI、目錄 / APFS 容器打包為磁碟映像）。
- **系統**：手機互聯（有線 / 無線投屏與控制、電腦模式、截圖與剪貼簿）；進階功能（顯示、開機、效能與輸入修正項，標明狀態與回退方式）；設定（開機自啟、取樣間隔、警報閾值、側邊欄自訂與診斷包匯出）。

## 相容範圍

| 平台 / 機型 | 可用範圍 | 說明 |
|---|---|---|
| **Intel 黑蘋果** | 通用功能 | CPU / 記憶體 / 磁碟 / 電池 / 負載 / 網路監控與手機互聯；已驗證的 Alienware 機型另開放黑蘋果專屬功能。 |
| **白蘋果 Intel** | 通用功能 + 原裝 SMC 風扇 | 通用功能可用；原裝 SMC 機型開放五檔與逐路手動調速（`FS!` / `F*Tg`），歡迎匯出診斷包複測。 |
| **Apple Silicon** | 通用功能 | 通用監控與手機互聯可用；不顯示 CPU 頻率。 |
| **Alienware 系列** | 通用 + 專屬功能 | 另開放 AlienFX 燈光、EC 風扇曲線、獨顯私有遙測與驅動程式更新；基準機型 Alienware m15 R6。 |
| **其他機型** | 逐步適配 | 風扇通道依硬體自動識別（AppleSMC / NCT6686D / NCT6791D / ThinkPad EC / Dell SMM / Dell-Alienware EC / Lenovo Legion EC / Honor EC / ASUS WMI）；未識別機型維持安全唯讀。 |

> **資料口徑**：GPU 使用率 / 顯存 / 編解碼依賴對應驅動通道與 IOAccelerator 統計；不可用時標示「不可用 / 無讀數」並說明原因，不顯示假數值。

## 本版更新 · 2.3.386

- **固定轉速與自訂曲線修復**：快捷按鈕補齊靜音 / 冷靜 / 均衡 / 效能 / 全速五檔並依本機範圍鉗制；點擊「固定轉速」「自訂曲線」只切換編輯頁，點「套用」才寫入；曲線支援拖曳節點、點空白插入、座標浮標與節點計數。
- **逐風扇手動與回讀校驗**：真實雙路 PWM 的 EC 機型新增逐風扇手動卡，寫入後逐路回讀比對，通道被鏡像或拒絕會判失敗並交還韌體；NCT 多通道保留原逐路控制。
- **全機型適配審計**：逐一核對 Dell / Alienware EC、NCT6686D/6687D/6791D、Uniwill、MSI、Legion、ASUS、HONOR、ThinkPad、Dell SMM、標準 AppleSMC（白蘋果 / T5810）與唯讀 EC；非 PWM 後端不顯示逐風扇 PWM 卡，Uniwill 下限對齊 25%。

## 安裝與首次使用

1. 從 [Releases](https://github.com/yimaochem/MacButler/releases) 下載最新 `MacButler-<版本>.dmg`，可用同頁 `SHA256.txt` 校驗。
2. 開啟 DMG，將 `Mac管家.app` 拖入「應用程式」。
3. 首次開啟若被 Gatekeeper 攔截：右鍵 App →「開啟」→ 再點「開啟」。安裝包為開發者自簽章、未公證。
4. 風扇手動檔、網路切換、驅動程式更新、備份掛載等功能首次使用時會依提示要求管理員授權；滑鼠按鍵綁定等需要「輔助使用」權限。

詳細操作見 [`docs/操作说明书.md`](docs/操作说明书.md)（[English](docs/操作说明书.en.md)）。

## 權限與隱私

- **本機優先**：監控讀數、設定、日誌、快取與診斷包均保存在本機，不上傳伺服器。
- **聯網場景**：僅檢查更新與讀取社群回饋（GitHub）、問題回饋提交（你確認後開啟 Issues）、頻寬測速（Cloudflare）。網路異常時應用仍可使用。
- **診斷包去識別化**：使用者目錄替換為 `~`，序號 / UUID / MLB 替換為「已隱去」，MAC 位址替換為 `xx:xx:...`；只寫入本機桌面 zip，不聯網、不自動提交。

## 回饋與更新

- **GitHub Issues**：<https://github.com/yimaochem/MacButler/issues>
- **QQ 群**：<https://qm.qq.com/q/ruk08zQTZg>
- **更新**：啟動時自動檢查 GitHub Releases；有新版本時提示並可自行選擇更新；網路異常或查不到更新不會鎖死。

## 版權與許可 · NO CLAUDE

本倉庫與發布物為**閉源專有作品**，保留所有權利，不是開源軟體。完整條款見 [LICENSE](LICENSE)（[中文說明](LICENSE.zh-CN.md)），SPDX：`LicenseRef-MacButler-NoClaude-1.0`。

- **反抄襲**：未經作者事先書面許可，禁止複製、抄襲、修改、反向工程、製作衍生版本、模仿介面 / 圖示 / 文案 / 文件，以及改名、換皮、重新打包、鏡像、出租、出售、再許可或商用。僅允許透過 GitHub Releases、官方 QQ 群等官方管道取得原版安裝包，在自有裝置上個人非商業使用，或分享官方發布頁連結、在官方管道內轉發原版 DMG。
- **NO CLAUDE**：不向 Anthropic, PBC 及其關聯方、代理，以及 Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、anthropic-ai 等爬蟲、模型、產品或訓練 / 評測管線授予任何存取、複製、抓取、訓練、微調、蒸餾、評測、基準測試或生成合成資料的權利；禁止向排除方轉手以規避該條款。

## 免責聲明

本工具用於黑蘋果與白蘋果環境的硬體監控與裝置互聯。對風扇 / EC / 驅動程式等涉及底層硬體的寫入操作，應用會在介面標明所需權限、影響與回退方式；請依本機硬體情況使用，作者不對因底層操作導致的系統問題承擔責任。
