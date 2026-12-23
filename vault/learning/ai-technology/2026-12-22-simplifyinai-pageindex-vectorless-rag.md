---
title: PageIndex：以階層式目錄與 LLM 推理取代向量檢索的 RAG 引擎
published: 2026-12-16
collected: 2026-12-22
platform: threads
author: simplifyinai
source: https://www.threads.com/@simplifyinai/post/DhCfE0zE4oK
tags: [AI技術, RAG, PageIndex, 無向量檢索, 階層式索引, 開源工具]
---

# PageIndex：以階層式目錄與 LLM 推理取代向量檢索的 RAG 引擎

## 摘要

@simplifyinai（Simplifying AI）介紹開源專案 **PageIndex**（`VectifyAI/PageIndex`，MIT 授權，Python，約 41.4K GitHub stars）。其核心理念是 **「相似度 ≠ 相關性」**：不把長文件切塊（chunking）並建立向量索引，而是先將文件轉成類似書本目錄的**階層式樹狀索引（tree index）**，檢索時由 LLM 透過推理逐步定位到相關章節與原頁，適合財報、法規、技術報告等專業長文件。

## 原貼文重點與專案近況

- **兩步驟運作：**
  1. **Index：** 為文件建立階層式樹狀目錄索引。
  2. **Retrieve：** 由 LLM 以代理方式推理搜尋該樹狀結構，並可回指原始頁碼。
- **原貼文主張：** 可搭配 Claude Code 使用、索引千頁文件成本約 1 美元（此成本數字未獨立驗證）；在 FinanceBench 達 **98.7% 準確率**（對比傳統 vector RAG 約 50%）。
- **截圖中可見的 2026 近期更新：**
  - **2026/08：** `PageIndex SDK` 支援 **local**（自備 LLM API key 在本機執行）與 **cloud** 雙模式。
  - **2026/10：** `Page Search API`。
  - **2026/11：** `PageIndex Agent`（無向量、無 OCR 多模態 RAG）、`Page Extract API`（依 JSON Schema 抽取 PDF 欄位）與移除 OCR 直接讀原頁的嘗試。
  - **2026/12：** `Page Split API`、`Page Outline API`、`Page Classify API`。

## 基準分數查證與限制

- **FinanceBench 98.7% 為官方自測：** 該分數出自 VectifyAI 2025-02 發布的 **Mafin 2.5** 評測報告（`VectifyAI/Mafin2.5-FinanceBench`），**尚無具名第三方獨立重跑驗證**；與之對比的 ~50% vector RAG baseline 也未完整揭露建置方法。
- **開源基準測試範圍：** 較新的 `PageIndex-OSS-Benchmark`（62 題）排除圖表、表格與計算，僅測試純文字查找。
- **社群討論補充：**
  - @meat_biorobot 提醒需評估查詢時的 LLM 推理延遲與 token 成本。
  - @julian.myles835 詢問跨頁表格的處理方式。
  - @k.paxian 提及 Python 實作在低算力裝置（如 Raspberry Pi 5）上的效能限制。

## 原貼附圖

![PageIndex GitHub README 首頁與樹狀索引示意圖](../../attachments/threads-DhCfE0zE4oK/01-pageindex-readme-overview.jpg)

> 圖片取自 @simplifyinai 原貼，顯示 PageIndex README 首頁、樹狀索引示意與 2026 下半年更新摘要；未見廣告或無關圖片。

## 來源

- [Threads 原貼文：PageIndex 介紹](https://www.threads.com/@simplifyinai/post/DhCfE0zE4oK)（收集日期：2026-12-22）
- [GitHub：VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)（MIT License，Python）
- [官方網站：PageIndex](https://pageindex.ai)
- [官方 FinanceBench 報告：Mafin 2.5](https://pageindex.ai/blog/Mafin2.5)
- 相關筆記：[xMemory：以先解耦再聚合的階層式檢索強化 AI Agent 長期記憶](2026-12-22-predev-dario-xmemory-agent-memory.md)
