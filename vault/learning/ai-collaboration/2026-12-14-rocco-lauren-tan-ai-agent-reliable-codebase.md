---
title: "Lauren Tan：讓 AI Agent 可靠交付程式碼的 7 個 Repo 設計原則"
published: 2026-11-24
collected: 2026-12-14
platform: threads
author: "洛可 Rocco（@rocco.fde.notes）"
source: https://www.threads.com/@rocco.fde.notes/post/DgFwl35EzcC
tags: [AI協作, AI Agent, Coding Agent, 程式碼品質, lint, 測試, 驗證, 軟體工程]
---

# Lauren Tan：讓 AI Agent 可靠交付程式碼的 7 個 Repo 設計原則

## 摘要

@rocco.fde.notes 整理 Lauren Tan 在 [AI Engineer Code Summit 2026 的演講](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)。演講的核心不是靠更長的 prompt 管住 Agent，而是改善它會讀取與修改的程式碼庫，將重複的品質要求變成架構限制、lint 與測試，並要求 Agent 在執行中的應用程式上驗證行為、提交可檢查的證據。

這是以 AI coding agent 為情境的軟體工程與協作流程建議，歸入「學習 → AI 協作」。演講標題「All Code Is Slop (Except Mine)」帶有幽默與挑釁語氣；重點是如何建立信任與驗證機制，不是主張免除所有人工審查。

## 七項 Repo 與 Agent 工作原則

1. **維護乾淨的程式碼庫。** 過時 workaround 會成為 Agent 可模仿的範例；修正問題時，也要清掉可能讓後續變更重複錯誤的舊寫法。
2. **不要依賴容易過期的註解作為品質柵欄。** 演講分享該團隊大幅減少註解的做法；這是其特定程式庫的經驗，不代表所有註解都應刪除。描述契約、理由或非顯而易見行為的註解，仍應依實際需要保留並維護。
3. **文件說明方向，機器可執行的規則負責把關。** 當同一類錯誤重複出現，將修正寫進 lint、型別檢查、測試或工具診斷，讓規則在下次變更時仍會執行。
4. **用架構與 API 縮小容易犯錯的空間。** 例子包括限制容易誤用的 API，以及以目錄結構、依賴檢查和 lint 明確區隔程式模組。
5. **讓 Agent 在執行中的 App 驗證功能。** 以使用者可理解的功能地圖描述入口與預期行為；提供可重複使用的 CLI 或工具，要求 Agent 實際操作並提交截圖、影片等證據。
6. **把足夠的工作量留給驗證。** 單元與整合測試、執行期檢查、UI 操作、canary，以及適合情境的形式化方法各有用途；應依風險選擇，不宜把單一驗證手段當成萬用保證。
7. **先讓單一 Agent 的工作迴圈可靠，再擴大自動化。** 若 Agent 還不能穩定產生、執行、檢查並修正變更，增加 Agent 數量只會放大修復成本。

## 演講數據與解讀

- 演講投影片記錄 Lauren Tan 每月送進正式環境的 PR 數量，從 3 月的 68 件升至 10 月的 3,127 件；Grok Bot 團隊 10 月共合併 10,926 件 PR。
- 演講提到團隊 PR 的 revert rate 約 0.5%。這是回退率，不等於整體缺陷率：演講逐字稿明確提醒，若 bug 之後由另一個 PR 修正、而原 PR 沒有被 revert，就不會算入此指標。
- 以上數字來自 Lauren Tan 在演講中的報告，並非獨立審計的品質基準；不宜直接外推到其他團隊或程式庫。
- 「70% token 用於驗證」是演講中另一位工程師分享的個人工作經驗，不是 Lauren 團隊的通用配額或所有專案的最佳比例。

## 代表畫格

以下截圖取自 [Lauren Tan 的完整演講影片](https://www.youtube.com/watch?v=O_zcc6Xl12g)，保留投影片內容作為原則的視覺參照；不保存 Threads 上的活動封面圖。

![Lauren Tan 展示個人每月送進正式環境的 PR 數量，圖表標示 10 月為 3,127 件（影片 00:47）](../../attachments/threads-DgFwl35EzcC/prs-to-production-00m47s.jpg)

![Poteto 反向信任金字塔：程式碼庫與靜態分析是基礎，其上是驗證、文件規則，最上層為人工審查（影片 02:07）](../../attachments/threads-DgFwl35EzcC/trust-pyramid-02m07s.jpg)

![演講強調驗證是讓 Agent 值得信任的重要步驟（影片 09:40）](../../attachments/threads-DgFwl35EzcC/verification-09m40s.jpg)

## 相關筆記

- [Lazygit：用終端機 TUI 檢視 AI 產碼差異與管理 Git](2026-12-14-aiposthub-lazygit-terminal-git-ui.md)：Agent 產生變更後的 Git 檢視與提交流程。
- [Alibaba OpenCodeReview：整合 LLM Agent 的程式碼審查 CLI](2026-11-30-alibaba-open-code-review-ai-code-review-cli.md)：AI 輔助程式碼審查工具；與本篇的架構限制和可執行驗證互補。

## 來源與媒體說明

- [Threads 原貼（2026-11-24）](https://www.threads.com/@rocco.fde.notes/post/DgFwl35EzcC)
- [AI Engineer Code Summit 2026：Lauren Tan 演講與逐字稿](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
- [AI Engineer 官方 YouTube 演講影片（17 分 31 秒）](https://www.youtube.com/watch?v=O_zcc6Xl12g)
- Threads 附圖是演講／活動封面，屬宣傳性視覺，未保存。保存的三張截圖取自演講投影片與內容畫面，未另存與主題無關的圖片。

本筆記依 2026-12-14 查閱的 Threads 貼文、AI Engineer 演講頁、逐字稿與影片整理。案例、指標及工具實作細節屬講者分享，請勿視為普遍品質保證。
