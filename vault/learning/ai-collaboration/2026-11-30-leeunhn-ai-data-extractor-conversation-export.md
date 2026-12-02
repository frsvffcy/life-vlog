---
title: AI Data Extractor：AI 程式助理對話紀錄匯出工具（原專案連結目前無法存取）
published: 2026-09-17
collected: 2026-11-30
platform: threads
author: leeunhn
source: https://www.threads.com/@leeunhn/post/DdZDPzymp24
tags: [AI協作, AI程式助理, 對話紀錄, JSONL, 資料匯出, 隱私]
---

# AI Data Extractor：AI 程式助理對話紀錄匯出工具

## 摘要

@leeunhn 在 Threads 分享一個名為 `ai-data-extractor` 的工具，貼文稱它能從多種 AI 程式助理的本機資料中擷取對話，轉成統一的 JSONL 格式，並保留檔案路徑、diff 與工具呼叫等資訊，供備份、分析或微調使用。[Threads 原貼文](https://www.threads.com/@leeunhn/post/DdZDPzymp24)

貼文舉例提到 Claude Code、Codex、Cursor、Windsurf 與 Aider，並宣稱總共支援 10 種工具。這些是貼文中的描述；因原始程式碼目前無法存取，尚未能獨立確認實際支援範圍與輸出內容。

## 來源狀態

- 貼文連結指向 [kruzovic7/ai-data-extractor](https://github.com/kruzovic7/ai-data-extractor)。
- 截至 2026-11-30 查閱，GitHub 專案連結回傳 404；因此無法核對目前版本、安裝步驟、維護狀態、授權或程式如何處理資料。
- 搜尋結果仍可能出現舊索引或相似名稱的其他專案，但不能據此確認其為原專案或等同替代品。使用前應先確認作者提供的有效官方來源，並檢視程式碼及授權。

## 隱私與資料使用風險

- AI 程式助理的歷史紀錄可能包含完整提示詞與回覆、原始碼片段、檔案路徑、diff、工具輸出，甚至不慎貼入的 API 金鑰、密碼或客戶資料。
- 即使工具在本機執行，匯出的檔案仍需妥善控管：先抽樣檢查與遮蔽敏感內容，存放於有存取控制或加密的位置，不要直接提交到公開版控或未審查地上傳雲端。
- 用於分析、分享或模型微調前，應確認資料權利、公司／客戶保密要求，以及各 AI 工具的服務條款；自動遮蔽也不等於匿名化或合規保證。

## 來源

- [Threads 原貼文（2026-09-17）](https://www.threads.com/@leeunhn/post/DdZDPzymp24)
- [貼文指向的 GitHub 專案](https://github.com/kruzovic7/ai-data-extractor)（截至 2026-11-30 回傳 404）
- 本筆記只整理可讀取的貼文內容與當日來源狀態；原專案重新公開或提供新網址後，應再核對功能、授權、維護情況及安全處理方式。
