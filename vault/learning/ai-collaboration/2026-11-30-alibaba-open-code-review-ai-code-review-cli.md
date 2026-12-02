---
title: Alibaba OpenCodeReview：整合 LLM Agent 的程式碼審查 CLI
published: null
collected: 2026-11-30
platform: github
author: Alibaba Group
source: https://github.com/alibaba/open-code-review
tags: [AI協作, AI Agent, 程式碼審查, CLI, Code Review, Apache-2.0]
---

# Alibaba OpenCodeReview：整合 LLM Agent 的程式碼審查 CLI

## 摘要

[OpenCodeReview](https://github.com/alibaba/open-code-review) 是 Alibaba 開源的 AI 程式碼審查 CLI，命令列工具名為 `ocr`。它結合確定性檢查流程與 LLM Agent，審查 Git 變更並產生結構化、定位到程式碼行的 review 意見；也可用 `ocr scan` 掃描整個檔案、目錄或程式庫，而不只檢查 diff。

它主要是 coding agent 與開發流程中的審查工具，歸入「學習 → AI 協作」；不是 AI 技術課程或一般程式碼品質教學。

## 功能與整合

- `ocr review` 可審查工作區變更、分支差異或單一 commit；`ocr scan` 可檢查整份程式碼。工具會讀取 Git diff，並可讀取完整檔案、搜尋程式庫及參照其他變更檔案來補足上下文。
- 專案描述其架構為「確定性工程 + Agent」：以工程流程負責檔案選取、檔案分組、規則匹配及評論定位，再由 Agent 進行程式碼分析與動態上下文搜尋。
- README 列出多語言規則範例，包括空指標、執行緒安全、XSS 與 SQL injection；審查結果仍需人工確認，尤其是可能影響安全、相容性或部署的判斷。
- 支援 Claude Code、Codex、Cursor、Kimi Code、OpenCode 等整合方式，並列出 GitHub Actions、GitLab CI、GitFlic CI 與 Gerrit 等 CI／審查流程整合。
- 使用需求為 Windows、macOS 或 Linux，以及 Git 2.41 以上。可透過 `npm install -g @alibaba-group/open-code-review` 安裝 CLI，也可用 `npx skills add alibaba/open-code-review` 安裝 Agent Skills。
- 截至 2026-11-30，最新 GitHub Release 為 [v1.14.4](https://github.com/alibaba/open-code-review/releases/tag/v1.14.4)，發布於 2026-11-26；專案以 Go 為主，採 **Apache-2.0** 授權。

## 模型模式與資料注意

- **Native mode：**由 OCR 使用自行設定的模型供應商與模型執行審查；需設定相應模型服務與憑證。
- **Delegation mode：**由目前使用的 coding agent 執行審查，沿用該 Agent 的模型與驗證方式，不需另外設定 OCR 模型憑證；仍受宿主 Agent 的使用額度、費用及資料政策限制。
- README 說明會將變更檔案送至設定的 LLM，Agent 也可能讀取完整檔案或搜尋程式庫。使用前應確認模型端點、資料處理條款與公司政策，避免把機密程式碼送到未核准的服務。
- AI review 是輔助意見，不應直接取代人工 review 或 CI 測試；錯誤建議、漏報與對專案脈絡的誤解仍可能發生。

## Benchmark 與解讀

- README 宣稱，在其 benchmark 中，相較於通用 Agent（Claude Code），OpenCodeReview 的 precision 與 F1 較高、recall 較低，並使用約九分之一 tokens。這是專案公開的比較結果；較低 recall 代表可能漏掉更多真實問題，且結果不保證能套用到所有模型、程式庫或工作流程。
- README 的 AACR-Bench 說明包含 50 個開源程式庫、200 個 PR、10 種程式語言與 1,505 個標註問題，並提到 80 多位資深工程師參與驗證。[AACR-Bench 論文](https://arxiv.org/abs/2601.19494)與[公開資料集](https://huggingface.co/datasets/Alibaba-Aone/aacr-bench)可供查閱；資料集與產品 README 所述的工具比較需分開理解，不能把 benchmark 規模視為工具在所有情境下的品質保證。

## 來源

- [GitHub 專案與 README](https://github.com/alibaba/open-code-review)
- [最新 Release v1.14.4](https://github.com/alibaba/open-code-review/releases/tag/v1.14.4)
- [Apache-2.0 License](https://github.com/alibaba/open-code-review/blob/main/LICENSE)
- [AACR-Bench 論文](https://arxiv.org/abs/2601.19494)
- [AACR-Bench 資料集](https://huggingface.co/datasets/Alibaba-Aone/aacr-bench)
- 本筆記依 2026-11-30 查閱時的 README、GitHub API、release、授權文字、論文及資料集頁面整理。版本、模型支援、CI 整合與 benchmark 說明可能變動，請以實際使用版本的文件為準。
