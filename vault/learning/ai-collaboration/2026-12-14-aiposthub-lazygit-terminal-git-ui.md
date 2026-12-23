---
title: "Lazygit：用終端機 TUI 檢視 AI 產碼差異與管理 Git"
published: 2026-11-25
collected: 2026-12-14
platform: threads
author: "@aiposthub"
source: https://www.threads.com/@aiposthub/post/DgK-aiZgZSQ
tags: [AI協作, Git, Lazygit, CLI, 程式碼審查, 版本控制]
---

# Lazygit：用終端機 TUI 檢視 AI 產碼差異與管理 Git

## 摘要

[Lazygit](https://github.com/jesseduffield/lazygit) 是開源的 Git 終端機使用者介面（TUI），以鍵盤操作呈現檔案變更、分支、提交紀錄等資訊，協助使用者在終端機中檢視與管理 Git 工作。它不是 AI 工具，也不會自動審查程式碼；貼文將它放進 Claude Code、Cursor 等 AI 程式助理產生變更後的 Git 工作流程，建議用來檢查差異、選擇提交內容並整理版本歷史。

## 可以怎麼用

- 在提交前瀏覽工作目錄差異，確認 AI 或其他工具實際修改了哪些檔案。
- 逐段或逐行選擇要暫存的變更，將不同目的的修改拆成較小、清楚的提交。
- 透過終端機介面管理分支、提交、stash，以及互動式 rebase、cherry-pick 和衝突處理等 Git 操作。
- 把 Lazygit 當作 Git 操作介面，而非程式碼正確性或安全性的審查者；仍需自行閱讀 diff、執行測試並確認提交內容。

## 使用提醒

- Lazygit 的快捷鍵與操作會直接影響 Git 狀態及提交歷史；執行 rebase、cherry-pick、reset 或解決衝突前，先確認目前分支、工作目錄狀態與操作目標。
- Undo/Redo 依賴 Git reflog 還原部分 Git 操作，並非所有檔案編輯的通用復原功能；不要將尚未提交或暫存的工作目錄變更視為一定可以一鍵復原。
- Threads 貼文提到約 8.4 萬顆 GitHub stars；查閱專案頁時約為 84.5k。星數會變動，僅作查閱當下的參考。

## 媒體整理

原貼只有外部文章預覽卡，沒有與主文教學直接相關的示範圖片或影片。預覽卡屬導流素材，且其標題星數與當時 GitHub 頁面不一致，因此不另存附件。

## 來源

- [Threads 原貼](https://www.threads.com/@aiposthub/post/DgK-aiZgZSQ)
- [AIPostHub：Lazygit 是什麼？](https://www.aiposthub.com/lazygit-terminal-git-ui-developer-productivity-20261125/)
- [Lazygit GitHub 專案](https://github.com/jesseduffield/lazygit)
- [Lazygit 官方文件](https://github.com/jesseduffield/lazygit/tree/master/docs)

本筆記依 2026-12-14 查閱的貼文、文章與專案頁整理。功能、快捷鍵及專案數據可能變動，使用時請以官方文件為準。
