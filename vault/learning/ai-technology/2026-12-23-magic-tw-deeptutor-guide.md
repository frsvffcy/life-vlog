---
title: DeepTutor：會記住你學到哪的開源 AI 家教（HKUDS）
published: 2026-11-22
collected: 2026-12-23
platform: threads
author: magic.tw
source: https://www.threads.com/@magic.tw/post/DgCipomErAa
tags: [AI技術, DeepTutor, AI學習, RAG, 開源]
---

# DeepTutor：會記住你學到哪的開源 AI 家教（HKUDS）

每次開新對話，AI 都要你重新自我介紹一遍。@magic.tw 介紹 HKUDS（LightRAG 團隊）把這個痛點做成的完整產品 DeepTutor：個人化學習助手，三層記憶會記住你學到哪、卡在哪，而且記憶可以打開來檢視。[Threads 原貼文](https://www.threads.com/@magic.tw/post/DgCipomErAa)

## 核心功能（圖卡整理）

- **多模式聊天家教**：一般對話（背後追蹤學習歷程）；Quiz／Research（出題測驗、主題研究）；Solve／Visualize（解題、概念視覺化，卡關可呼叫 Claude Code、Codex）；Mastery Path（通關式路徑，整合閱讀與練習）。
- **知識庫與三層記憶**：四種 RAG 引擎可選——LlamaIndex、PageIndex、GraphRAG、LightRAG，回答附來源引用；三層記憶架構，持久記憶可檢視；支援 Skills／MCP／CLI，可接既有 Agent 工作流。
- 60k+ 星、Apache-2.0，商用友善。

## 安裝（三種路徑）

1. **Docker（最快）**：docker run 映射 3782 埠，開瀏覽器 `127.0.0.1:3782` 就能用（圖卡未給完整指令，完整指令見官方 repo）。
2. **PyPI**：`pip install -U "deeptutor[full]"`，接著 `deeptutor init`、`deeptutor start`。
3. **純 CLI**：`deeptutor init --cli` 後 `deeptutor chat`，不用網頁介面。

系統需求：Python 3.11–3.14，網頁前端需 Node.js 22 LTS。第一次先用 Docker 體驗完整介面，init 時選預設引擎即可；多使用者模式預設關閉，開啟前先評估資料隱私與權限。

## 官方文件補充（2026-12-23 核對）

- 完整 Docker 指令：`docker run --rm --name deeptutor -p 127.0.0.1:3782:3782 -v deeptutor-data:/app/data ghcr.io/hkuds/deeptutor:latest`；只開 3782 就好（8001 後端在容器內轉發，不用另外映射）。
- 設定、API key、記憶與知識庫都存在 deeptutor-data volume，刪容器不會消失。
- 第一次開啟後還要在 Settings 設定模型供應商（自備 API key 或本地模型），不是裝好就能直接聊。
- 目前已到 v1.7.7（圖卡寫 v1.7.2）、約 6.88 萬星；v1.7.5 起有繁體中文介面。

## 作者評估

值得試，但別太早依賴：三種安裝路徑門檻低、Apache-2.0 商用友善、團隊為 LightRAG 作者技術底子紮實；但目前 v1.7.2 仍快速迭代、介面可能變，且缺乏量化的教學效果數據。對學習工具或記憶型 Agent 有興趣者，先用 Docker 跑一次再決定是否深入。

## 圖片

![圖卡 01：這個 AI 家教會記住你學到哪](../../attachments/threads-DgCipomErAa/photo-01.jpg)

![圖卡 02：多模式聊天家教](../../attachments/threads-DgCipomErAa/photo-02.jpg)

![圖卡 03：知識庫與三層記憶](../../attachments/threads-DgCipomErAa/photo-03.jpg)

![圖卡 04：三種安裝路徑](../../attachments/threads-DgCipomErAa/photo-04.jpg)

![圖卡 05：系統需求與使用建議](../../attachments/threads-DgCipomErAa/photo-05.jpg)

![圖卡 06：值得試，但別太早依賴](../../attachments/threads-DgCipomErAa/photo-06.jpg)

![圖卡 07：想自己試試看](../../attachments/threads-DgCipomErAa/photo-07.jpg)

## 其他回覆

留言共 2 則，可見 1 則為讚賞留言，無作者回文，無需另列補充。

## 資源連結

- [Threads 原貼文](https://www.threads.com/@magic.tw/post/DgCipomErAa)
- [DeepTutor 官方 repo](https://github.com/HKUDS/DeepTutor)
