---
title: Ollama + Hermes：本地模型 coding agent 工作流與 Strata 推論選項
published: 2026-10-09
collected: 2026-12-02
platform: threads
author: musclenet2003
source: https://www.threads.com/@musclenet2003/post/DeRmjknD753
tags: [AI協作, 本地模型, Ollama, Hermes Agent, Strata, coding agent]
---

# Ollama + Hermes：本地模型 coding agent 工作流與 Strata 推論選項

## 摘要

Threads 作者分享以本地模型搭配 AI Agent 處理專案的經驗，稱模型理解與生成速度不錯，並可透過 Hermes 使用視覺、網路搜尋、檔案修改及 Computer Use 等工具。作者認為這種方式可減少對雲端模型額度的依賴。

依作者在另一則貼文的補充，工作流使用 Ollama 搭配 Hermes；作者另提到 64GB 記憶體可考慮 Strata。**原貼文沒有明確交代測速時使用的模型、量化版本與硬體，不能據此判定 Strata 是該次測試所用的推論引擎。**

## 工具分工

- [Ollama](https://ollama.com/)：執行或管理本地模型的工具。使用者可將本地模型供應給支援相容端點的 Agent。
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)：Agent harness，負責對話、工具呼叫與工作流程；官方文件列有網路搜尋、瀏覽器、檔案及 Computer Use 等功能。可用功能仍受模型的視覺與工具呼叫能力、權限設定及本機環境影響。
- [Strata](https://github.com/Niko1221/Strata)：另一種本地推論方案，可提供相容 API 並連接 Hermes 等 coding 工具。作者在後續貼文提及它是 64GB 記憶體配置的選項；這不代表原貼文中的速度數字已在 Strata 上重現。

## 效能與可重現性

- 原貼文標題稱速度可達 **180–200+ tokens/s**，並以「取代 Codex」描述自己的專案使用體驗。
- 貼文未提供可重現該數字所需的模型名稱、量化方式、硬體規格、上下文長度及測速方法；tokens/s 也可能指不同階段的速度，故應視為作者個人回報，不是通用效能保證。
- 「取代 Codex」是個人工作流評價，並非同一任務、同一硬體與相同品質標準下的比較結果。
- 本地推論可降低對雲端模型 API 額度的依賴，但速度仍受硬體、模型大小及上下文等因素限制；網路搜尋、瀏覽等工具仍需要網路服務。

## 權限與操作風險

- Hermes 的 Computer Use 可操作實際桌面；官方文件說明操作會依權限模式要求核准，而 YOLO 等模式可能略過部分核准。啟用前應了解工具可執行的動作，避免在含重要資料或登入工作階段的環境中不加限制地運行。
- Agent 若可改檔或執行命令，建議先建立 Git commit、分支或 worktree，檢查 diff 與測試結果後再接受修改。所謂 rollback 依賴實際整合方式與版本控制狀態，不能保證一定能還原所有操作。
- 使用本地模型不代表所有資料與工具都必然離線；若啟用網路搜尋、瀏覽器或其他外部服務，仍須確認資料流向與服務政策。

## 來源與查核狀態

- [Threads 原貼文](https://www.threads.com/@musclenet2003/post/DeRmjknD753)（貼文日期：2026-10-09；收集日期：2026-12-02）
- [作者後續補充：Ollama、Hermes 與 Strata](https://www.threads.com/@musclenet2003/post/DeTo2O5D56Q)（2026-10-10）
- [Ollama 官方網站](https://ollama.com/)
- [Hermes Agent 官方專案](https://github.com/NousResearch/hermes-agent) · [Computer Use 文件](https://hermes-agent.nousresearch.com/docs/user-guide/features/computer-use) · [工具功能文件](https://hermes-agent.nousresearch.com/docs/user-guide/features/tools)
- [Strata 官方 GitHub 專案](https://github.com/Niko1221/Strata)
- 本筆記依 2026-12-02 查閱時的 Threads 貼文、作者後續補充及官方文件整理。效能數字與個人使用感受尚無獨立重現；模型、版本、硬體及功能支援可能變動，實際設定請以各專案最新文件為準。
