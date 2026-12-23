---
title: "Semantic Kernel：微軟多語言 Agent SDK 與 Microsoft Agent Framework 演進"
published: 2026-11-24
collected: 2026-12-14
platform: website
author: Philo（AI 郵報）
source: https://www.aiposthub.com/microsoft-semantic-kernel-28k-stars-sdk/
tags: [AI技術, Semantic Kernel, Microsoft Agent Framework, AI Agent, SDK, 多代理, MCP, Python, .NET, Java]
---

# Semantic Kernel：微軟多語言 Agent SDK 與 Microsoft Agent Framework 演進

## 摘要

[Semantic Kernel](https://github.com/microsoft/semantic-kernel) 是微軟開源的多語言 SDK，用於在既有應用程式中整合 LLM、工具／Plugin、記憶與 Agent 工作流。官方專案列出 Python、.NET／C# 與 Java 支援，並涵蓋模型與向量資料庫整合、MCP、多代理及 Process Framework 等功能。

重要背景是：微軟目前已將 **Microsoft Agent Framework（MAF）** 定位為 Semantic Kernel 與 AutoGen 的後繼框架。MAF 1.0 已被官方標示為 production-ready；既有 Semantic Kernel 專案可參照官方遷移指南評估，不代表所有團隊都要立即遷移。本文歸入「學習 → AI 技術」，適合作為 Agent SDK 與微軟框架演進的入門整理。

![Semantic Kernel 多語言 AI Agent SDK 主題封面；AIPostHub 標示圖片來源為 GitHub／microsoft/semantic-kernel](../../attachments/aiposthub-semantic-kernel/semantic-kernel-cover.png)

## Semantic Kernel 的用途

- **連接模型與應用程式：**以 SDK 將模型呼叫、對話與 Agent 功能整合進 Python、.NET／C# 或 Java 應用。
- **擴充工具：**可用原生程式函式、Prompt 模板、OpenAPI 規格或 MCP 連接工具與資料來源。
- **組合 Agent 與流程：**支援單一 Agent、多 Agent 協作及 Process Framework 等流程控制方式，適合需要明確編排的應用情境。
- **保留模型彈性：**官方專案列出多種模型提供者、本地推論選項及向量資料庫整合；實際可用組合與 API 依語言 SDK、套件版本及 Provider 而異。

## Semantic Kernel 與 Microsoft Agent Framework

- Semantic Kernel 官方 GitHub README 目前明確寫出 **“Semantic Kernel is now Microsoft Agent Framework”**，並稱 MAF 是企業級後繼框架；Microsoft Learn 也將 MAF 描述為同一團隊的直接後繼專案，結合 Semantic Kernel 與 AutoGen 的能力。
- MAF 官方文件標示 1.0 為 production-ready，提供 Agent、Harness Agent、Workflows 與 Integrations 等範疇，並有 Python、.NET 和 Go 支援。
- 新專案可先評估 MAF 的 API、Provider 與部署需求；既有 Semantic Kernel 系統則依遷移指南、相容性及實際風險安排升級。不要只依文章中的功能對照表決定整體架構。
- Semantic Kernel GitHub 頁截至 2026-12-14 約有 **28.9k stars**，與文章所列數字接近；Stars 會變動。

## 版本與安全提醒

- 查閱時 Semantic Kernel 官方 README 列出的環境需求為 Python 3.11–3.14、.NET 10.0+、Java JDK 17+；使用時請以各語言套件及版本文件為準。
- Plugin、OpenAPI、MCP 等工具整合會讓 Agent 有機會呼叫外部功能。正式環境應採最小權限、檢查輸入與副作用、限制高風險操作，並記錄與測試工具呼叫；SDK 不會自動替應用完成授權與安全治理。
- 文章的程式片段與版本資訊是導讀，不保證適用所有最新版本；以官方範例、遷移指南及實際套件 API 驗證為準。

## 相關學習資源

- [Microsoft AI Agents for Beginners：AI 代理開發入門課程](2026-11-26-microsoft-ai-agents-for-beginners.md)：提供 Agent 基礎概念與實作練習，部分範例使用 Microsoft Agent Framework。
- [Agent 開發從入門到工程實作：五階段學習路線](2026-12-14-geektime-agent-development-roadmap.md)：較廣泛的 Agent 工程學習路線。

## 媒體整理

- 保存文章主封面一張；頁面以兩種尺寸載入的是同一張圖，因此只保留一份。文章標示來源為 GitHub／Microsoft Semantic Kernel；未見 AI 製作標示，亦未確認圖片的獨立授權條款。
- 頁面沒有與主文相關的影片或操作示範，因此沒有影片截圖。
- 未保存頁首促銷素材及延伸閱讀圖片。

## 來源

- [AIPostHub：Semantic Kernel 是什麼？](https://www.aiposthub.com/microsoft-semantic-kernel-28k-stars-sdk/)
- [Semantic Kernel 官方 GitHub 專案](https://github.com/microsoft/semantic-kernel)
- [Microsoft Agent Framework 官方概覽](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
- [Semantic Kernel 遷移至 Microsoft Agent Framework 指南](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-semantic-kernel)

本筆記依 2026-12-14 查閱的文章、微軟官方 GitHub 與 Microsoft Learn 整理。專案狀態、支援版本、Provider 與 API 可能變動，請以目前官方文件為準。
