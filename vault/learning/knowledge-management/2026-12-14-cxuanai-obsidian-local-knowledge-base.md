---
title: Obsidian：本地 Markdown 知識庫與 AI Agent 工作流
published: 2026-12-08
collected: 2026-12-14
platform: wechat
author: cxuanAI
source: https://mp.weixin.qq.com/s/BCadBPAGaUrSc_mmtM5IEA
tags: [知識管理, Obsidian, Markdown, 本地優先, 個人知識庫, AI Agent, CLI]
---

# Obsidian：本地 Markdown 知識庫與 AI Agent 工作流

## 摘要

cxuanAI 以自己從 Typora 轉用 Obsidian 的經驗，整理一份從安裝、寫 Markdown 到建立本地知識庫的入門導覽。文章介紹 Vault、標籤、Properties、雙鏈、Bases、Canvas、核心與社群外掛，最後示範如何讓 AI 外掛、Coding Agent 或官方 CLI 使用本機 Vault。

分類為「學習 → 知識管理」：主體是個人筆記與知識整理工具；AI Agent／CLI 是文章後段的延伸工作流，不是 AI 技術教材。

## 文章重點

### Vault 與日常寫作

- Vault 是一個本機資料夾，主要筆記以 Markdown 儲存；文章指出即使移除 Obsidian，仍可用其他文字編輯器開啟這些檔案。
- 可建立新 Vault，或直接把既有 Markdown 資料夾作為 Vault 開啟。`.obsidian` 目錄存放該 Vault 的設定、主題與外掛資料。
- 文章示範三欄介面、分頁、原始碼／即時預覽／閱讀模式，以及常用快捷鍵；也建議先指定附件資料夾，再開始寫作。

### 筆記整理與檢索

- **標籤**可跨資料夾聚合主題，並支援階層標籤。
- **Properties** 以 YAML frontmatter 欄位記錄日期、狀態等結構化資料，可供搜尋與 Bases 使用。
- **雙鏈**連接 Vault 內的筆記，也能懸浮預覽或嵌入筆記內容；Graph View 將筆記關係視覺化。
- **Bases** 以 Properties 和篩選條件建立表格、卡片或看板視圖；**Canvas** 則用無限畫布整理筆記、文字卡與連結。
- 文章也介紹檔案恢復、模板、日記及相關性搜尋等核心功能。

### 外掛與 AI 工作流

- 寫作外掛示例包括 Image auto upload 搭配 PicGo、Linter 排版及 Pandoc 格式匯出。
- 作者另介紹自己撰寫的 Native File Drag 外掛，並附上社群外掛市集與專案宣傳；相關三張市集／外掛介紹圖片未保存。
- 文章提出三種 AI 接入方式：在 Vault 內使用 AI 外掛、由 Coding Agent 直接讀寫 Vault，或透過 Obsidian CLI 搜尋、讀取及操作筆記。
- 作者主張本機 Markdown 資料夾方便本地工具讀取；同時承認若重視多人即時協作，雲端筆記服務仍可能更合適。

## 使用前留意

- **本機不等於已有備份或同步**：文章所述 Vault 是本機資料夾；跨裝置同步、備份與還原策略需另外安排。
- **審慎授權外掛與 Agent**：社群外掛可能執行程式碼。文章截圖中的部分外掛標示「未經 Obsidian 工作人員人工審核」；安裝前應檢視維護狀態、權限與來源。
- **留意圖片外傳**：Image auto upload 與 PicGo 的示例會把貼入的圖片上傳到使用者設定的圖床；有個資或敏感內容時，先確認目的地與隱私條款。
- **保護可寫入的 Vault**：若讓 Coding Agent 直接讀寫，宜選擇範圍有限的 Vault、保留版本或備份，並檢查其變更。
- **版本與功能說法以原文為準**：文章提到 Bases 與官方 CLI，並稱 CLI 自 Obsidian v1.12 起提供；截圖顯示的 CLI 實測版本為 1.15.1。這些版本沿革與功能目前未獨立核實，實際情況應查看 Obsidian 最新文件。
- **作者經驗與推廣內容**：文章以作者本人兩週多的使用經驗作導覽，並推廣作者自製的 Native File Drag；不視為獨立比較或外掛安全審查。

## 原文圖片

原文頁面共 41 張圖片。此處保存其中 36 張與 Obsidian 操作、功能或 AI／CLI 說明直接相關的圖片；排除 CSDN 分隔標識、Typora 替代品留言截圖，以及 Native File Drag 的三張市集／作者外掛推廣圖。未見明確 AI 生成標示；AI 接入路徑圖為文章內的自製資訊圖。圖片均為教學截圖或功能示意，沒有發現明顯圖文不符。

### 安裝、介面與寫作

![Obsidian Vault 與本地 Markdown 知識庫概念圖](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/01-obsidian-vault-concept.png)

![建立 Vault、開啟既有資料夾或使用 Obsidian Sync 的啟動畫面](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/02-open-or-create-vault.png)

![Obsidian 主介面與側欄配置](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/03-main-interface.png)

![在 Obsidian 中編輯 Markdown 筆記](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/04-editor-view.png)

![Markdown 原始碼模式](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/05-markdown-source-mode.png)

![Markdown 即時預覽模式](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/06-live-preview-mode.png)

### 主題與寫作外掛

![安裝 Minimal 主題的設定畫面](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/07-minimal-theme.png)

![退出受限模式以啟用社群外掛的設定畫面](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/08-community-plugin-safe-mode.png)

![Obsidian 社群外掛市集](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/09-community-plugin-market.png)

![文章示範的社群外掛安裝畫面](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/10-community-plugin-installation.png)

![Image auto upload 外掛設定](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/11-image-auto-upload-settings.png)

![PicGo 本機 Server 設定示意](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/12-picgo-server-configuration.png)

![圖片自動上傳及來源檔案處理選項](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/13-image-upload-options.png)

![Linter 儲存時自動排版設定](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/14-linter-format-on-save.png)

![Linter 中日韓文字與英文／數字間距設定](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/15-linter-cjk-spacing.png)

![Pandoc Plugin 格式匯出外掛畫面](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/16-pandoc-export-plugin.png)

### 標籤、連結與知識庫檢視

![筆記標籤與標籤側欄示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/17-tags-overview.png)

![階層標籤示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/18-nested-tags.png)

![Properties／YAML frontmatter 欄位示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/19-properties-frontmatter.png)

![筆記內鏈與關聯面板示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/20-backlinks-and-note-links.png)

![嵌入雙鏈筆記內容的示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/21-embed-linked-note.png)

![Vault 的 Graph View 關係圖譜](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/22-graph-view.png)

![Bases 資料庫表格示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/23-bases-table-overview.png)

![Bases 篩選與欄位設定示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/24-bases-filter-and-columns.png)

![依狀態分組的 Bases 看板示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/25-bases-kanban-view.png)

![在筆記中嵌入 Bases 檢視的示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/26-embed-bases-view.png)

![Obsidian Canvas 無限白板](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/27-canvas-whiteboard.png)

![以筆記卡片組織 Canvas 工作流程](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/28-canvas-note-workflow.png)

### 核心外掛、模板與搜尋

![檔案恢復等 Obsidian 核心外掛設定](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/29-core-plugin-overview.png)

![指定 Vault 模板資料夾的設定畫面](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/30-template-configuration.png)

![套用模板與建立日記筆記的示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/31-template-and-daily-notes.png)

![日記功能的操作示例](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/32-daily-note-settings.png)

![Obsidian 全域搜尋結果畫面](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/33-search-results.png)

### AI 與官方 CLI

![本地 Vault 的 AI 外掛、Coding Agent 與官方 CLI 三種接入路徑資訊圖](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/34-local-vault-ai-integration-diagram.png)

![文章示範的 Obsidian CLI 命令](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/35-cli-commands.png)

![Obsidian CLI 搜尋、目錄大綱與字數統計的終端實測輸出](../../attachments/wechat-BCadBPAGaUrSc_mmtM5IEA/36-cli-terminal-output.png)

## 來源

- [cxuanAI 微信文章：Obsidian 简直王炸，用完真回不去了](https://mp.weixin.qq.com/s/BCadBPAGaUrSc_mmtM5IEA)（頁面顯示發布於 2026-12-08）
- Obsidian 版本、CLI、Bases、外掛安全與功能細節未在本筆記中獨立查核；請以 Obsidian 官方文件及各外掛頁面的現況為準。
