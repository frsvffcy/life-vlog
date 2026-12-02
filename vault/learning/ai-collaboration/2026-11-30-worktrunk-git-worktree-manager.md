---
title: Worktrunk：面向平行 AI Agent 工作流程的 Git worktree 管理工具
published: null
collected: 2026-11-30
platform: github
author: Maximilian Roos（max-sixty）
source: https://github.com/max-sixty/worktrunk
tags: [AI協作, AI Agent, Git, worktree, 平行開發, CLI, MIT, Apache-2.0]
---

# Worktrunk：面向平行 AI Agent 工作流程的 Git worktree 管理工具

## 摘要

[Worktrunk](https://github.com/max-sixty/worktrunk) 是以 Rust 開發的 Git worktree 管理 CLI，讓建立、切換、列出及清理 worktree 更接近一般 branch 操作。每個 worktree 有獨立工作目錄，適合讓多個 AI Agent 或開發工作平行進行，減少彼此直接改動同一份工作目錄的衝突。

它不是 Agent 執行平台；主要負責 Git 工作目錄與相關工作流程，也可供不使用 AI Agent 的 Git 使用者使用。依其「為平行 AI Agent 工作流程設計」的定位，歸入「學習 → AI 協作」。

## 主要功能

- `wt switch --create <branch>`：建立新分支與 worktree 並切換；`wt switch <branch>` 可切換至既有 worktree。
- `wt list`：列出 worktree 與分支狀態；`wt remove` 可清理 worktree；`wt merge <target>` 整合變更並處理後續清理。
- 可用 `-x` 在切換或建立 worktree 後執行命令，例如啟動 Agent；另有生命週期 hooks，可自動安裝依賴、啟動開發伺服器或執行檢查。
- 其他功能包括互動式 worktree 選擇器、PR／CI 資訊、LLM commit message、跨 worktree 共用建置快取，以及 Claude Code 等 Agent 整合。
- shell integration 可讓 `wt switch` 等命令切換目前終端目錄；未安裝時仍可管理 worktree，但目錄切換體驗不同。

## 安裝與授權

- 官方文件列出 Homebrew、Cargo、Windows Winget、Arch Linux 等安裝方式；README 亦列出 PyPI 安裝方式，並標示為實驗性。
- 截至 2026-11-30，最新 GitHub Release 為 [v0.83.0](https://github.com/max-sixty/worktrunk/releases/tag/v0.83.0)，發布於 2026-11-21；專案仍持續更新。
- 專案採 **MIT 或 Apache-2.0** 雙授權，授權文字分別見 [LICENSE-MIT](https://github.com/max-sixty/worktrunk/blob/main/LICENSE-MIT) 與 [LICENSE-APACHE](https://github.com/max-sixty/worktrunk/blob/main/LICENSE-APACHE)。

## 操作注意事項

- `wt merge` 會影響 Git 分支與提交歷史；`wt remove` 會移除 worktree，並可能清理已合併的分支。操作前確認目標、未提交變更及重要檔案是否已保存。
- hooks 是 shell 命令，可在建立、切換、提交、合併或移除 worktree 時執行。執行前應檢查專案的 `.config/wt.toml` 和個人 hooks，了解其檔案修改、網路或背景程序等副作用。
- 官方文件說明，首次執行專案 hooks 會要求核准，命令改變後需重新核准；`--yes` 可略過核准提示，CI 或自動化使用時需格外審慎。
- Worktree 讓工作目錄彼此隔離，但不等於完整安全沙箱；仍應依 Agent 權限與專案信任程度設定 hooks、憑證及執行環境。

## 來源

- [GitHub 專案與 README](https://github.com/max-sixty/worktrunk)
- [官方文件](https://worktrunk.dev/)
- [Hooks 與安全說明](https://worktrunk.dev/hook/#security)
- [版本發布紀錄](https://github.com/max-sixty/worktrunk/releases)
- 本筆記依 2026-11-30 查閱時的專案頁、README、官方文件及 v0.83.0 Release 整理。命令、支援平台及安全行為可能變動，使用前請以最新版文件為準。
