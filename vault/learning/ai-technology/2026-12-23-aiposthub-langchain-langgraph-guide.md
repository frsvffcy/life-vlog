---
title: LangChain 與 LangGraph 分工：從工具串接到有狀態代理流程
published: 2026-11-22
collected: 2026-12-23
platform: threads
author: aiposthub
source: https://www.threads.com/@aiposthub/post/DgDFw6DjWZC
tags: [AI技術, LangChain, LangGraph, RAG, Ollama, AI代理]
---

# LangChain 與 LangGraph 分工：從工具串接到有狀態代理流程

@aiposthub（AI郵報）說明 LangChain 與 LangGraph 常被一起提到，但負責的事不同：一個提供模型與工具整合元件，另一個協助設計有狀態的代理流程。[Threads 原貼文](https://www.threads.com/@aiposthub/post/DgDFw6DjWZC)

## 兩者分工（作者回文整理）

- **LangChain**：串接模型、提示詞、工具與檢索元件。
- **LangGraph**：處理有狀態的流程、分支、循環與人工介入；LangChain 的代理功能建置在其上。
- 簡單問答也可以直接用模型供應商 SDK，不一定需要框架。

## 完整教學重點

作者文章〈破 10 萬星 LangChain 懶人包：從串接外部工具、RAG 知識庫到多代理協作的開源應用框架全解析〉（[aiposthub.com](https://www.aiposthub.com/langchain-rag-agent-orchestration-guide/)，約 5 分鐘）：

- **本機推論管線範例**：Python + Ollama + LangChain（`langchain-core`、`langchain-ollama`），模型 `qwen2.5:7b`，以 ChatPromptTemplate、ChatOllama、StrOutputParser 組成提示詞→模型→輸出解析管線，含安裝指令與 Python 程式碼。作者強調這只是入門推論範例，**不是完整 RAG**。
- **從範例走到 RAG**：還需要文件讀取、切分、向量嵌入、索引、查詢檢索與將檢索內容送入模型；建議保留引用來源並實測檢索品質，RAG 不保證零幻覺。
- **開源、費用與資料安全**：LangChain 原始碼 MIT 授權，但模型權重、資料與其他元件授權各異；本機執行仍有硬體、電力、維運成本；外部 API、雲端模型或追蹤服務可能傳送提示詞與工具資料，部署前要確認資料流向與模型授權；建議固定相容版本。
- **常見問題**：不一定要用 LangChain 做 RAG；範例程式不能直接讀 PDF；LangSmith 是可選的追蹤/評估服務，非必需。

## 圖片

![LangChain 官方視覺圖：黑底淺藍鏈結標誌](../../attachments/threads-DgDFw6DjWZC/photo-01.jpg)

## 其他回覆

留言共 2 則，皆為作者回文（已整理進上方分工與注意事項），沒有其他人的回覆。

## 資源連結

- [Threads 原貼文](https://www.threads.com/@aiposthub/post/DgDFw6DjWZC)
- [作者完整教學](https://www.aiposthub.com/langchain-rag-agent-orchestration-guide/)
- [LangChain 官方文件](https://docs.langchain.com/)
