---
title: codebase-memory-mcp：供 AI Agent 查詢的本機程式碼知識圖譜
published: null
collected: 2026-11-30
platform: threads
author: magic.tw
source: https://www.threads.com/@magic.tw/post/DeMGF5eklVm
tags: [AI協作, AI Agent, MCP, 程式碼知識圖譜, 程式碼搜尋, MIT]
---

# codebase-memory-mcp：供 AI Agent 查詢的本機程式碼知識圖譜

## 摘要

[codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) 是一個本機 MCP 伺服器，將程式碼、文件與部分基礎設施設定索引為持久知識圖譜，供 coding agent 查詢符號、呼叫關係、依賴及變更影響。它主要補足 Agent 逐檔搜尋大型程式庫時不易掌握跨檔案結構的問題；圖譜查詢可減少重複讀檔，但不能取代需要完整原始碼上下文的探索。

依其面向 coding agent、以 MCP 提供程式碼理解能力的用途，歸入「學習 → AI 協作」。

## 功能與使用方式

- 原生 C 後端建立本機程式碼知識圖譜，並提供 MCP 工具及 CLI；截至 2026-11-30，最新版 GitHub Release 為 [v0.12.1](https://github.com/DeusData/codebase-memory-mcp/releases/tag/v0.12.1)，release README 列出 17 個 MCP 工具及 162 種語言／格式支援。
- 可查詢符號與程式碼、呼叫路徑、架構摘要、索引涵蓋範圍及 Git 變更影響。結果是靜態索引證據；動態呼叫、反射、宏及未成功解析的關係可能缺漏，重要結論仍應回到原始碼核對。
- 索引和圖譜查詢主要在本機進行，不需雲端服務或 API Key。專案另有 CBM Lens 瀏覽器介面；若啟用本機聊天功能，需下載模型，推論在瀏覽器端執行。
- 主要效益在大型程式庫與跨檔案結構問題；小型專案、需要逐行理解原始碼的問題，或索引涵蓋不足時，節省可能有限。

## 效能數據與限制

- Threads 貼文引用「約 412,000 降至 3,400 tokens」及約 99% 節省。舊版 README 將其描述為**五個結構性查詢**的比較，換算約減少 99.2%（約 120 倍）；這是特定比較，不是每個任務都能達到的保證。
- 另一項 [arXiv 預印本](https://arxiv.org/abs/2603.27277)在 31 個程式庫的測試中報告約 **10 倍較少 tokens、2.1 倍較少工具呼叫**，但答案品質分數為 CBM 0.83、檔案探索 0.92。論文評估版本是 v0.5.5，使用單一 LLM（Claude Opus 4.6），每種語言以一個程式庫為代表，答案由第一作者評分；結果不等於獨立重現，也不保證可泛化至其他模型或工作負載。
- 貼文提到 158 種語言；截至查閱日，v0.12.1 release README 列 162 種，更新中的 `main` README 列 164 種。論文所測的 66 種語言是其研究範圍，與目前專案宣稱的支援數不同。
- 若貼文將執行檔描述為 Rust 靜態執行檔，與專案 README 及論文的描述不符：專案稱後端以 C 實作。各平台提供的二進位及連結方式不同，不宜一概稱為靜態執行檔。

## 安裝、安全與授權

- GitHub 專案採 **MIT License**。官方安裝器會安裝原生執行檔，並可寫入所選 coding agent 的 MCP 設定、指引、skills 或 hooks；專案也會讀取程式碼並可能啟動背景程序。安裝前應檢視安裝方式與欲寫入的整合項目。
- 關於是否會自行連線查詢更新，文件目前有不一致：README 表示不會自行發出網路請求；`SECURITY.md` 則描述 MCP 初始化後會向 GitHub 查詢 release metadata。這可能涉及分支或版本差異，使用前應核對實際安裝版本的文件與程式碼。
- 專案提供 SLSA provenance、Sigstore 簽章與 SHA-256 等發布驗證方式；這些是專案自述的供應鏈措施，不代表程式碼沒有漏洞，也不取代使用者對二進位檔與安裝器的審查。

## 來源

- [Threads 原貼文](https://www.threads.com/@magic.tw/post/DeMGF5eklVm)
- [GitHub 專案與目前 README](https://github.com/DeusData/codebase-memory-mcp)
- [最新 release v0.12.1](https://github.com/DeusData/codebase-memory-mcp/releases/tag/v0.12.1)
- [舊版 README 的五查詢 token 比較](https://github.com/DeusData/codebase-memory-mcp/blob/4ff6feeab639c4668da0f491930326ed5ec63093/README.md#performance)
- [arXiv 預印本：31 個程式庫評估](https://arxiv.org/abs/2603.27277)
- [安全政策](https://github.com/DeusData/codebase-memory-mcp/blob/main/SECURITY.md)
- [MIT License](https://github.com/DeusData/codebase-memory-mcp/blob/main/LICENSE)
- 本筆記依 2026-11-30 查閱時的 Threads 貼文、GitHub README、v0.12.1 release、arXiv 預印本及安全政策整理。主分支文件與 release 文件可能不同，版本、支援範圍和安全行為以實際使用版本為準。
