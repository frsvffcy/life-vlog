---
title: LightCraft：開源的非破壞式照片管理與 RAW 編修工具
published: 2026-10-06
collected: 2026-11-30
platform: threads
author: jhangyu
source: https://www.threads.com/@jhangyu/post/DeK80kWkhcq
tags: [影像編輯, 照片管理, RAW, Rust, 開源軟體, MCP, AI Agent]
---

# LightCraft：開源的非破壞式照片管理與 RAW 編修工具

## 摘要

@jhangyu 在 Threads 分享 [LightCraft](https://github.com/storytold/lightcraft)，以「Adobe 全家桶被人用 AI 復刻」作為幽默描述。[Threads 原貼文](https://www.threads.com/@jhangyu/post/DeK80kWkhcq)

依專案 README，LightCraft 是以 Rust 從頭開發的非破壞式照片管理與 RAW 編修軟體，範圍是照片圖庫與暗房式編修，不是 Adobe Creative Cloud 全套產品的替代品。專案提供 MCP 與 CLI，讓 AI Agent 可以操作應用程式；這不代表專案是由 AI 生成或開發。

## 功能與使用方式

- 提供曝光、色彩、曲線、裁切、遮色片、預設、照片圖庫管理及批次匯出等功能。
- 專案以非破壞方式保存編輯，README 表示原始照片不會被直接改寫；資料庫與編輯紀錄以本機為主。
- 支援 macOS、Windows、Linux，並提供 WebAssembly 瀏覽器版本；各平台功能可能不同。
- 包含 CLI 和 MCP 介面，可讓 AI Agent 呼叫編修指令、操作介面或匯出成果；部分進階遮色片功能需另外安裝模型。
- 專案 README 表示不需帳號、雲端服務或訂閱，且不使用遙測；此為專案自述，使用前仍可查看最新文件與設定。

## 成熟度與限制

- 截至 2026-11-30，README 將 LightCraft 標示為 **alpha**，並說明產品仍在快速開發中；專案提供的功能完成度與日常使用成熟度數字屬作者自評，不是獨立測試結果。
- RAW 格式、相機色彩校正、部分 AI 降噪與其他模組仍有缺口。若要處理特定相機或重要工作流程，先核對官方相容性文件並用副本測試。
- Threads 的「Adobe 全家桶」說法容易高估涵蓋範圍；LightCraft 專注照片管理和 RAW 編修，並非完整 Photoshop、Illustrator、Premiere 等工具套件。

## 版本、授權與來源

- 截至 2026-11-30，最新 GitHub Release 為 [v0.22.0](https://github.com/storytold/lightcraft/releases/tag/v0.22.0)，發布於 2026-11-28；專案仍持續更新。
- README 標示 **MIT 或 Apache-2.0** 雙授權，詳見 [LICENSE-MIT](https://github.com/storytold/lightcraft/blob/main/LICENSE-MIT) 與 [LICENSE-APACHE](https://github.com/storytold/lightcraft/blob/main/LICENSE-APACHE)。
- [GitHub 專案與 README](https://github.com/storytold/lightcraft) · [官方下載頁](https://getartcraft.com/apps/lightcraft) · [功能路線圖](https://github.com/storytold/lightcraft/blob/main/ROADMAP.md)
- 本筆記依 2026-11-30 查看時的 Threads 貼文、README 與 Release 整理。功能成熟度、平台支援及 RAW 相容性可能變動，請以最新版文件為準。
