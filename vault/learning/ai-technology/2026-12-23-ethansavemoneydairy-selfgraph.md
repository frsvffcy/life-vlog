---
title: SelfGraph：不用向量資料庫的 AI Agent 知識圖譜記憶
published: 2026-11-14
collected: 2026-12-23
platform: threads
author: ethansavemoneydairy
source: https://www.threads.com/@ethansavemoneydairy/post/Dfv9yDQobOJ
tags: [AI 技術, 知識圖譜, Agent 記憶, RAG]
---

# SelfGraph：不用向量資料庫的 AI Agent 知識圖譜記憶

@ethansavemoneydairy 介紹 HydraDB 開源的 SelfGraph（此連結由 Ye WenHua Ye 分享交辦整理）。[Threads 原貼文](https://www.threads.com/@ethansavemoneydairy/post/Dfv9yDQobOJ)

## 它想解決的問題

當 AI Agent 的記憶越來越多，資訊不斷更新，甚至出現互相矛盾的內容時，怎麼確保 AI 找到正確的知識？常見方案包括 Mem0、Graphiti、LightRAG，SelfGraph 選擇了稍微不同的設計方向：把文字整理成知識圖譜，記錄實體、關係、時間與資訊來源，而且不需要向量資料庫也能開始檢索。

Repo：https://github.com/hydra-db/selfgraph

## 作者回文整理

1. **不依賴 Embedding 也能建立記憶檢索**：傳統 Vector RAG 將文字轉成向量、依語意相似度搜尋；SelfGraph 透過 BM25 找到相關實體，再沿著知識圖譜搜尋關係。
2. **舊資訊不會消失**：假設某位員工從 A 公司轉職到 B 公司，SelfGraph 記住現在的任職關係，也保留過去的歷史；甚至能區分某件事當時是否成立，以及 AI 當時是否已經知道這件事。
3. **Ontology 檢查**：透過 Ontology 系統檢查問題需要哪些概念、目前缺少哪些資訊；例如資料庫沒有公司的廣告支出紀錄，就能先提示資訊不足。雖然不能完全消除 AI 幻覺，但提供了一層額外的檢查機制。
4. **三種能力層級**（自由設置使用成本）：
   - Light：Regex、BM25、BFS
   - Balanced：加入 spaCy、別名比對等能力
   - Max：可使用 LLM、Embedding
   開發者依需求選擇，不一定每次都需要呼叫大型語言模型。
