---
title: MeMo：以專用記憶模型為凍結 LLM 注入知識
published: 2026-11-27
collected: 2026-12-10
platform: threads
author: todays__code
source: https://www.threads.com/@todays__code/post/DgO9s_BEkLO
tags: [AI技術, LLM, MeMo, 參數化記憶, RAG, 論文]
---

# MeMo：以專用記憶模型為凍結 LLM 注入知識

## 摘要

@todays__code 以「RAG is officially dead」介紹 MeMo（*Memory as a Model*）。MeMo 把目標語料轉成合成的 reflection 問答資料，訓練專用的 Memory model 將知識編碼進模型參數；推論時，保持凍結的 Executive model 以結構化多輪協定向 Memory model 查詢，再整理最終答案。

這是一種參數化記憶架構，嘗試減少推論階段對傳統檢索索引的依賴；並非不需要訓練或資料處理，也不能據此宣稱 RAG 已被淘汰。論文是 arXiv 預印本，由多個研究機構的作者共同完成，包含 NUS、A*STAR、University of Tokyo、Liquid AI 與 MIT CSAIL 等 affiliation，不是單由 MIT 建立。

## 貼文附圖

![MeMo 論文首頁截圖，標題為 MeMo: Memory as a Model，列出作者與機構](../../attachments/threads-DgO9s_BEkLO/memo-paper-first-page.jpg)

附圖是論文首頁的截圖，可辨識標題與作者名單；不是實驗結果圖或完整方法流程圖。貼文第二則回文只有請讀者追蹤作者，沒有另附論文連結；論文與程式庫連結列於下方。

## 方法概念

- **離線建構記憶**：Generator model 對語料進行事實抽取、合併、核驗與改寫、實體線索整理及跨文件綜合，建立 reflection QA 資料，再用監督式微調訓練 Memory model。
- **推論時分工**：凍結的 Executive model 負責理解問題、向 Memory model 提問及整理答案；Memory model 從其訓練後的參數化知識中回答。
- **三階段查詢**：論文將流程分成 grounding、entity identification、answer seeking and synthesis。這是三個階段，不是固定恰好三次模型呼叫；每階段可依問題進行多次子查詢。
- **不修改 Executive model**：MeMo 以 Executive model 的輸入／輸出介面互動，不需存取其權重或 logits；Memory model 本身則需要由語料衍生的資料訓練。
- **可選模型合併**：論文另探索將分別為不同語料訓練的 Memory model 合併，作為整合多個知識來源的方式。

## 論文評測與解讀

論文以 Qwen2.5-32B-Instruct 或 Gemini-3-Flash 作為 Executive model，並以 Qwen2.5-14B-Instruct 作為主要實驗中的 Memory model，在 BrowseComp-Plus、NarrativeQA、MuSiQue 三個知識密集型資料集比較多種方法。作者報告的指標是 accuracy。

- MeMo 在 NarrativeQA 與 MuSiQue 的實驗結果優於表列的檢索基線。
- BrowseComp-Plus 則不是全面勝出：Qwen Executive 下 MeMo 為 **54.22%**，低於 HippoRAG2 的 **56.11%**；Gemini Executive 下 MeMo 為 **66.67%**，略高於 HippoRAG2 的 **66.33%**。
- Gemini Executive 的結果是單次執行；Qwen 結果則以三次執行回報平均與標準差，解讀細小差距時須留意實驗次數。論文中的 Perfect Retrieval 也高於 MeMo，顯示此方法仍有改進空間。

因此，較準確的摘要是：MeMo 在部分基準上展現參數化記憶的潛力，但結果依任務、模型組合與資料集而異，不能概括成 RAG 已失效。

## 貼文用語與限制核對

- **「不用 vector DB」**：指 MeMo 推論時不使用傳統向量檢索索引；不表示整個系統沒有外部處理或成本，建構 Memory model 仍需資料合成與訓練。
- **「不用 chunking」**：若解讀為整個流程完全不切分文件，並不符合論文方法。論文的離線資料合成流程會將較長文件分成 chunks；差異在於這些片段不是於推論時透過 RAG 索引檢索。
- **更新成本**：新增或變動語料需要處理與訓練 Memory model，或探索模型合併；不是像可更新的外部索引一樣即時納入。貼文留言提出的週期性重訓成本、每題查詢成本及資料頻繁變動，都是實際導入前應測量的項目。
- **模型規模**：論文主要實驗使用 14B 參數 Memory model；程式庫說明支援的 Memory model 約為 1.5B–14B。稱作「small」是相對於 Executive model 或大型模型而言，不應誤解為極小模型。
- **評測範圍**：目前結果來自三個基準；不能直接推論多語言、任意產業語料或持續即時變動資料上的效能。

## 來源

- [Threads 原貼文（@todays__code，2026-11-27）](https://www.threads.com/@todays__code/post/DgO9s_BEkLO)
- [MeMo: Memory as a Model，arXiv:2605.15156](https://arxiv.org/abs/2605.15156)（v2 修訂於 2026-05-20）
- [MeMo 研究程式庫](https://github.com/arunv3rma/MeMo)（MIT License）
- [MeMo 專案說明](https://arunv3rma.github.io/blogs/memo/)
