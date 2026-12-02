---
title: ToolJet：以低程式碼建立內部工具與工作流程
published: null
collected: 2026-11-30
platform: github
author: ToolJet
source: https://github.com/ToolJet/ToolJet
tags: [低程式碼, 內部工具, 儀表板, 工作流程, 自架, AGPL-3.0]
---

# ToolJet：以低程式碼建立內部工具與工作流程

## 摘要

[ToolJet](https://github.com/ToolJet/ToolJet) 是低程式碼平台，讓團隊以視覺化方式建立內部應用、管理儀表板與工作流程，並連接資料庫、API、SaaS 服務及物件儲存。可使用 ToolJet Cloud，也可自行部署。

此資源的核心是視覺化建立全端內部工具，歸入「學習 → 低程式碼開發」；它不是單純的前端元件庫或 AI Agent 框架。

## Community Edition 功能

依專案 README，Community Edition 提供：

- 視覺化拖放式 App Builder，含 60 多種響應式元件；支援多頁應用與多人協作。
- ToolJet Database 內建資料庫，以及 80 多種資料來源整合，涵蓋資料庫、API、雲端儲存與 SaaS。
- 可在應用中執行 JavaScript 與 Python，並可用 ToolJet CLI 擴充外掛和連接器。
- 支援 Docker、Kubernetes 及多種雲端環境自架；README 亦列出註解、提及與權限控制等協作功能。

## AI 功能與版本界線

- README 將 **ToolJet AI（Enterprise）** 列為包含自然語言生成應用、AI Query Builder、AI 除錯及 Agent Builder 等功能的企業版。
- GitHub 專案描述另提到可從提示詞或透過 Claude Code、Codex、Cursor 的 MCP 整合建立應用；這與 README 將 AI 功能標示為 Enterprise 的說明可能涉及版本或功能範圍差異。若選型依賴 AI 或 MCP 功能，應核對對應版本的文件與方案，不要預設 Community Edition 都包含。
- 專案介紹中的 AES-256-GCM 加密、代理資料流與 SSO 是 README 的安全功能說明；實際部署仍須確認設定、權限與資料存取邊界。

## 部署、授權與使用注意

- 截至 2026-11-30，最新 GitHub Release 為 [v3.21.99-lts](https://github.com/ToolJet/ToolJet/releases/tag/v3.21.99-lts)，發布於 2026-11-25。專案建議穩定部署使用 LTS 版本。
- 專案提供 Cloud 與自架方式。README 的 Docker 試用命令使用 `tooljet/try:ee-lts-latest`，是 Enterprise LTS 試用映像，不宜與 Community Edition 混為一談；命令會將主機 port 80 映射至容器，公開或共用主機上執行前應先設定網路及存取保護。
- GitHub 專案聲明採 **GNU AGPL-3.0**。若修改後透過網路提供服務，或重新散布衍生版本，應先了解 AGPL 對相應情境的來源提供要求；不同企業版功能亦應核對其適用條款。此筆記不構成法律意見。
- ToolJet 能連接業務資料及執行操作，實際部署前應評估連接器憑證管理、使用者權限、網路暴露與環境隔離。

## 來源

- [GitHub 專案與 README](https://github.com/ToolJet/ToolJet)
- [最新 Release v3.21.99-lts](https://github.com/ToolJet/ToolJet/releases/tag/v3.21.99-lts)
- [AGPL-3.0 License](https://github.com/ToolJet/ToolJet/blob/main/LICENSE)
- [官方文件](https://docs.tooljet.com/)
- 本筆記依 2026-11-30 查閱時的 README、GitHub 專案資料、v3.21.99-lts Release 及授權文字整理。Community 與 Enterprise 功能、版本支援及部署建議可能變動，請以實際使用版本的官方文件為準。
