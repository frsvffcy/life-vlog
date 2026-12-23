---
title: Agent 開發從入門到工程實作：五階段學習路線
collected: 2026-12-14
platform: wechat
author: 極客時間
source: https://mp.weixin.qq.com/s/cD-0hkTL9IeO7zHNkL5NhQ
tags: [AI技術, AI代理, Agent開發, RAG, MCP, FastAPI, Python, 教材]
---

# Agent 開發從入門到工程實作：五階段學習路線

## 摘要

極客時間文章整理三份 Agent 開發學習資源，並建議從建立選型觀念開始，依序完成最小 Agent 實作、聊天 API、RAG 專案，最後做出能處理失敗並可驗收的 Agent 專案。文章定位是教材導讀與推廣，不是三份教材的完整內容或獨立技術評測。

此資源歸入「學習 → AI 技術」：重點是學習如何設計與開發 Agent，而非使用現成 Agent 工具完成日常工作。

## 三份資源與建議順序

1. **《Agent 開發學習筆記》**：入門閱讀，認識 Agent 的組成與技術選型，並以自己的需求完成一頁設計草稿。
2. **《2 小時入門 AI Agent 開發》**：透過 Tool Calling、Codex Skill、Codex SDK 練習一次「模型選工具、程式執行工具、結果返回模型」的循環。
3. **《AI Agent 工程知識庫》**：進階參考，涵蓋 Python、Pydantic、FastAPI、HTTP、資料庫與快取、SSE、Docker、RAG、記憶、工具與評估等主題。

## 五階段實作路線

1. **建立基本概念與選型判斷**：先判斷規則或提示詞是否已足夠，再評估是否需要 RAG 或 Agent；若要拆成多個 Agent，先確認角色分工與介面。
2. **跑通最小工具循環**：完成一次 Tool Calling，並確認新輸入仍能執行、出錯時能定位失敗步驟。
3. **建立聊天 API 服務**：以 FastAPI 接收請求、用 Pydantic 驗證資料、串接模型並以 SSE 回傳，再用 Docker 啟動；檢查錯誤是否能由日誌定位、服務能否重啟。
4. **製作可檢查的 RAG**：從分塊、檢索與 Top-K 開始，逐步加入問題改寫、證據檢查與再次檢索；觀察正確片段是否被找到、引用是否正確及調整後的命中率。
5. **完成 Agent 專案並設計兜底**：整合工具、記憶、檢索與任務循環；明確處理工具失敗、資訊不足、超過最大輪數等情境，高風險操作需人工確認，最後以測試或業務結果驗收。

## 學習重點與限制

- **先做選型，再增加複雜度**：不是所有需求都需要 Agent；多 Agent 也不是預設答案。文章建議先看明確需求、成本與可控性。
- **先驗證檢索，再擴展 Agent**：若 RAG 找不到可靠證據，額外增加工具或任務循環不會自動補救資料品質。
- **把失敗處理納入設計**：停止條件、工具錯誤、人工作業與可驗收結果，都應和主流程一起設計。
- **領取與內容狀態未核實**：文章聲稱三份資源可掃碼免費領取，但正文沒有可複製的實際連結或文字領取碼；本筆記未掃描 QR code，也未確認目前是否仍免費或可取得。教材內容以下皆為文章摘要，實際版本與完整度需以領取後的資源為準。

## 原文圖片

原文共有 9 張圖片；以下僅保存與教材內容直接相關的 5 張截圖：Agent 選型教材、Codex SDK 實作畫面、HTTP 基礎、LLM 概念整理與 Agent 記憶循環。三張 QR code 與一張介紹三份資源的宣傳總覽未保存，避免收錄廣告／宣傳素材。

![Agent 入門教材截圖：以提示詞或 RAG、單 Agent 或多 Agent 等問題練習技術選型](../../attachments/wechat-cD-0hkTL9IeO7zHNkL5NhQ/01-agent-selection-handbook.png)

![Codex SDK 教學畫面，示範在工作區中執行程式與 Agent 任務](../../attachments/wechat-cD-0hkTL9IeO7zHNkL5NhQ/02-codex-sdk-practice.png)

![Agent 工程知識庫的 HTTP 請求結構與 Python httpx 教學截圖](../../attachments/wechat-cD-0hkTL9IeO7zHNkL5NhQ/03-agent-knowledgebase-http-basics.png)

![LLM 入門章節的核心概念速查：Token、Context Window、Temperature、Top-P 與幻覺](../../attachments/wechat-cD-0hkTL9IeO7zHNkL5NhQ/04-agent-knowledgebase-llm-concepts.png)

![Agent 記憶循環示意：短期記憶寫入、長期與專案記憶讀取、工具執行及記憶更新淘汰](../../attachments/wechat-cD-0hkTL9IeO7zHNkL5NhQ/05-agent-memory-loop.png)

## 來源

- [極客時間微信文章：超强的 Agent 手册发布！从入门到工程实践](https://mp.weixin.qq.com/s/cD-0hkTL9IeO7zHNkL5NhQ)
