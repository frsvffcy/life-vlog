---
title: xMemory：以先解耦再聚合的階層式檢索強化 AI Agent 長期記憶
published: 2026-12-16
collected: 2026-12-22
platform: threads
author: predev.dario
source: https://www.threads.com/@predev.dario/post/DhCR3IuGmV-
tags: [AI技術, Agent記憶, RAG, 階層式檢索, xMemory, 論文整理]
---

# xMemory：以先解耦再聚合的階層式檢索強化 AI Agent 長期記憶

## 摘要

@predev.dario 介紹論文 *Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation*（`arXiv:2602.02007`）提出的 **xMemory** 架構。其核心觀察是：標準 flat top-k RAG 適合搜尋彼此獨立的大型異質文件庫，卻不適合高度相關、持續演進且近乎重複的 Agent 對話記憶流；若改用純摘要式階層，則容易抹掉關鍵細節。

> **觀點提醒：** 原貼文以「RAG is officially cooked」作為吸睛標題；論文實際論點是 **標準 RAG 不適合 Agent 對話記憶流**，並非否定 RAG 在一般大型文件庫上的適用性。

## 核心設計：先解耦，再聚合（Decoupling before Aggregation）

1. **四層可修訂記憶階層：**
   - **Raw Messages**（原始訊息）→ **Local Segments**（連續對話片段／局部事件）→ **Memory Components**（可重用的事實、約束、狀態更新與差異細節）→ **High-Level Groups**（高層群組）。
   - **解耦：** 先從局部片段抽離決定性證據（memory components），同時保留連回原始片段的索引。
   - **聚合與動態維護：** 以結合稀疏度與語意忠實度的目標函數將相關元件聚合成群組，並隨新記憶演化動態分裂或合併。
2. **由上而下的兩階段檢索：**
   - **Stage I（高層骨幹選擇）：** 透過群組間的 kNN 連結與覆蓋度權衡，選出精簡且互補的高層群組與元件骨幹，避免重複拉回相似片段。
   - **Stage II（自適應文字展開）：** 僅在底層片段或原始訊息能進一步降低 reader 不確定性（predictive entropy）時，才展開對應原文。

## 論文評測摘要（LoCoMo & PerLTQA）

依論文 `arXiv:2602.02007v4` 的 Table 1 與 Table 2，作者使用 `Qwen3-8B`、`Llama-3.1-8B-Instruct` 與 `GPT-5 nano` 進行測試，於 **LoCoMo**（平均約 18K tokens）與 **PerLTQA**（平均約 25K tokens）皆取得優於 Naive RAG、Full Memory、LightMem、Nemori、A-Mem 與 MemoryOS 的平均表現與 token 效率：

| 基準 | 模型 | 方法 | BLEU / F1（平均） | Token / query |
| --- | --- | --- | ---: | ---: |
| LoCoMo | Qwen3-8B | Naive RAG | 27.95 / 36.48 | 8,633.28 |
| LoCoMo | Qwen3-8B | Nemori（結構化記憶基準） | 31.44 / 40.88 | 7,754.66 |
| LoCoMo | Qwen3-8B | **xMemory** | **34.48 / 43.98** | **4,711.29** |
| LoCoMo | GPT-5 nano | Naive RAG | 31.28 / 38.94 | 7,531.46 |
| LoCoMo | GPT-5 nano | **xMemory** | **38.71 / 50.00** | **6,581.20** |
| PerLTQA | Qwen3-8B | Naive RAG | 32.08 / 41.37 | 6,274 |
| PerLTQA | Qwen3-8B | **xMemory** | **36.24 / 47.08** | **5,087** |

## 原貼附圖

貼文 `4/4` 附論文首頁截圖（顯示標題、作者與摘要），與主文直接相關；未見廣告或無關圖片。

![xMemory 論文首頁與摘要截圖（Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation）](../../attachments/threads-DhCR3IuGmV-/01-xmemory-paper-abstract.jpg)

## 社群討論補充

- 留言者 @officialmateiparvu 認為 Claude 並未使用上述兩者也能表現良好；作者 @predev.dario 回覆可嘗試詢問「跨不同對話修改了三次的決策」。此為社群討論觀點，未另行實測驗證。

## 來源

- [Threads 原貼文：xMemory 介紹（1/4–4/4）](https://www.threads.com/@predev.dario/post/DhCR3IuGmV-)（收集日期：2026-12-22）
- [原始論文（arXiv:2602.02007）：Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation](https://arxiv.org/abs/2602.02007)（作者：Zhanghao Hu、Qinglin Zhu、Runcong Zhao、Di Liang、Hanqi Yan、Yulan He、Lin Gui；2026-02 初版，2026-05 更新 v4）
- [開源程式庫（GitHub）：HU-xiaobai/xMemory](https://github.com/HU-xiaobai/xMemory)
