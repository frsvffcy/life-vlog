---
title: Modern Web Guidance：Google 給 AI coding agent 的 200+ 現代 Web 指南
published: 2026-11-18
collected: 2026-12-23
platform: threads
author: heyiamnick__
source: https://www.threads.com/@heyiamnick__/post/Df6jD96E_vB
tags: [前端開發, AI 協作, Google, Web]
---

# Modern Web Guidance：Google 給 AI coding agent 的 200+ 現代 Web 指南

@heyiamnick__（Nick | Web Designer）介紹：Google 剛釋出 Modern Web Guidance，給 AI coding agent 用。[Threads 原貼文](https://www.threads.com/@heyiamnick__/post/Df6jD96E_vB)

## 重點

- 200+ 篇專家撰寫的指南，幫 Claude Code 等工具用現代 Web 實務建網站。
- 涵蓋 CSS、HTML、JavaScript、無障礙、安全、Core Web Vitals、瀏覽器相容性。
- AI 先查相關指南再寫 code，不用靠猜。
- 免費，值得加入 AI 建站的設定。

## 官方核對（2026-12-23）

- Chrome for Developers 於 2026-11-11 發布 Modern Web Guidance 1.0：一組 skills，給 coding agent Web 平台專業知識、最佳實務與瀏覽器相容性資料，涵蓋 200+ 真實使用情境，引導 agent 用乾淨原生 HTML/CSS 取代舊式 JavaScript 變通做法。
- 文件：https://developer.chrome.com/docs/modern-web-guidance
- Repo：https://github.com/GoogleChrome/modern-web-guidance
- 安裝（官方推薦 CLI）：`npx modern-web-guidance@latest install`
- 另可用 Vercel Agent Skills：`npx skills add GoogleChrome/modern-web-guidance`
- 指南涵蓋 accessibility、performance、security、privacy、html、css、css-layout、forms、passkeys、webmcp、built-in-ai 等，由 Web 平台專家撰寫審閱，Google Chrome、Microsoft Edge、Firefox 與社群共同維護。

## 作者回文

- 按需檢索是最聰明的設計：Claude 知道何時該用哪篇指南，不用我們告訴它。作者還沒實測 Google 版，會請 Claude 研讀後挑值得留的。
- 作者自建的指南文件（用 AI 前就開始累積）讓 Claude 每次建置後自審，跑真實重型網站也不臃腫、不拖垮 Core Web Vitals；護欄只補最後 5% 邊界案例。
- 過期的 CLAUDE.md 比沒規則造成更多 bug；AGENTS.md 跨模型通用，他已切換 7–8 個月。
- Google 版會依任務自動搜尋合適指南，不必在 prompt 點名主題，並在 AGENTS.md 留小指標讓下個 session 自動接上。
- 這包是底層 code 標準（與 MDN、Firefox、Edge 合作），不是視覺品味；UI 技能產出的版面仍偏通用，他靠自己的設計系統。
- 全域 CLAUDE.md／AGENTS.md 當主索引指向各 stack 文件，新專案告訴 Claude stack 與目標，它只拉該 stack 的文件；repo 檔案只放專案專屬規則。

## 圖片

![Modern Web Guidance 介紹卡片與安裝指令](../../attachments/threads-Df6jD96E_vB/photo-01.jpg)

## 其他回覆

留言共 76 則（已確認前 50 則），重要補充：

- 檢索設計是關鍵：不用把 200+ 指南塞進每個 prompt，agent 只抓合適的那篇，保留專案 context 又拿到具體相容性與 fallback 規則。
- 先拿無障礙與 Core Web Vitals 指南測試：那是 agent 趕工時最常偷工的地方，看起來完成但載入像磚、鍵盤使用者進不去，不算完成。
- 指南檔只在保持最新時有用；一旦過期，agent 仍把它當真理。
- 真正的考驗是 agent 任務中是否真的查指南，還是只帶著 context 忽略它；在 AGENTS.md 加嚴格指示、碰 HTML/CSS 前先查本機 CLI，可避免它自由發揮。
- 有人說這已預裝在 Antigravity（agy），省下近半自建設定。
