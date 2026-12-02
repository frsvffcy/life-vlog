---
title: Filee：離線拖放式多格式檔案轉換工具
published: null
collected: 2026-12-02
platform: github
author: KnifeLemon
source: https://github.com/KnifeLemon/Filee
tags: [檔案處理, 檔案轉換, 離線工具, PDF, 開源軟體, MIT]
---

# Filee：離線拖放式多格式檔案轉換工具

## 摘要

[Filee](https://github.com/KnifeLemon/Filee) 是免費、開源的桌面檔案轉換工具。按住按鍵拖曳檔案時，游標旁會出現格式選單，可選擇目標格式；也支援批次轉換、監視資料夾、檔案總管右鍵選單及命令列。

支援範圍包含圖片、PDF、Office 文件、HWP、影片、音訊、電子書、壓縮檔，也涵蓋部分 CAD、3D 與地理資訊格式。因用途是跨格式處理，歸入「學習 → 檔案處理」，而非「影像編輯」。

## 功能與使用方式

- 可調整品質、尺寸、DPI、PDF 頁面、影片音訊及輸出位置等預設；支援多檔平行轉換，也會自動尋找部分多步驟轉換路徑。
- 提供 `filee` 命令列介面，例如 `filee convert photo.heic --to jpg`；安裝程式或平台安裝指令可加入命令。
- 一般轉換在本機執行。專案 README 表示不會上傳檔案或收集使用資料；但仍會檢查更新，並在需要時下載使用者選用的轉換引擎及 OCR 語言資料。
- 部分格式需要額外引擎，例如 FFmpeg、LibreOffice、Ghostscript、Pandoc 或 Calibre；這些引擎會按需安裝，格式清單不代表每種轉換在未安裝引擎時都可立即使用。

## 平台與限制

- **Windows 10/11**：提供安裝版、可攜版及 Microsoft Store 安裝選項。
- **macOS 13 以上**：目前標示為預覽版；macOS 套件尚未公證，首次啟動可能需要在系統設定中手動允許。
- **Linux x64／ARM64**：支援 Ubuntu 22.04 以上；拖曳手勢需要 X11，Wayland 環境可改用拖放區域或檔案管理員右鍵選單。
- GitHub 專案側欄的介紹寫 263 種格式，README 功能摘要則寫 270 種；兩處數字不一致，本文不把格式數量視為固定規格，應以各版本文件和實際可用引擎為準。

## 授權與來源

- [GitHub 專案與 README](https://github.com/KnifeLemon/Filee)
- [繁體中文 README](https://github.com/KnifeLemon/Filee/blob/main/docs/readme/README.zh-TW.md)
- [轉換引擎與可選下載說明](https://github.com/KnifeLemon/Filee/blob/main/docs/ENGINES.md)
- [最新 Releases](https://github.com/KnifeLemon/Filee/releases)
- 專案程式碼採 **MIT License**；隨附的第三方元件保留各自授權，詳見 [THIRD-PARTY-NOTICES.md](https://github.com/KnifeLemon/Filee/blob/main/THIRD-PARTY-NOTICES.md)。
- 本筆記依 2026-12-02 查閱時的 GitHub 專案、繁體中文 README 與引擎文件整理。版本、格式支援、平台狀態及可選引擎可能變動，使用前請查閱最新文件。
