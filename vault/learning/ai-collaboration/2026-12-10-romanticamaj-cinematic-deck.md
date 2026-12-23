---
title: Cinematic Deck：把課程大綱做成故事型 3D 電影簡報
published: 2026-12-09
collected: 2026-12-10
platform: threads
author: romanticamaj
source: https://www.threads.com/@romanticamaj/post/DguXsNbkqKM
tags: [AI協作, Claude Code, Codex, AI Agent, 簡報, Three.js, 故事敘事]
---

# Cinematic Deck：把課程大綱做成故事型 3D 電影簡報

## 摘要

@romanticamaj 分享 Cinematic Deck，稱它是「2026 年簡報天花板」，並邀請讀者直接使用、做出自己的版本後分享。作者表示視覺與效能已有優化，並在留言提供 GitHub 專案及 skill 下載位置。[Threads 原貼文](https://www.threads.com/@romanticamaj/post/DguXsNbkqKM)（發布日期：2026-12-09）

Cinematic Deck 不只是把文字排成投影片的生成器，而是一套供 Claude Code 與 Codex 使用的製作 skill，加上一個可自行 fork 的引擎。它把講座、課程或投影片大綱，經由故事設計、腳本、生成美術、Three.js 即時場景、逐場重點回顧、視覺檢查及效能檢查，製作成可逐段簡報或連續播放的單一離線 HTML。

## 專案與示範作品

- [Cinematic Deck GitHub 專案](https://github.com/romanticamaj/cinematic-deck)：包含 Claude Code／Codex skill、3D 場景引擎、建置與品質檢查工具，以及示範作品。
- [GitHub Pages 展示頁](https://romanticamaj.github.io/cinematic-deck/)：展示作品《一隻台灣藍鵲：從文字接龍，到會做事的 AI 代理人》，以生態解說員與鳥類攝影師完成鳥類調查報告為故事背景，逐步帶出 LLM、上下文、工具、MCP、權限及多代理人等 AI 主題。
- 專案 README 描述的呈現方式包含 3D 故事場景、每場結尾的重點回顧投影片、講者備註、段落目錄與跳轉、逐段播放及自動播放；產物可打包成不需伺服器或網路的單一 HTML。實際功能與安裝方式以專案目前文件為準。
- README 提供 Claude Code 與 Codex 的安裝指令，也說明可不透過 agent，直接 fork 引擎、建立場景並執行測試與建置。

## 原貼圖片

以下依原貼順序保存 8 張靜態圖片，包含作品封面、課程投影片、3D 故事場景、目錄操作畫面及場景縮圖。原貼另有約 51 秒的影片，本次僅保留原貼與展示頁連結，不下載影片。

1. **作品封面：**《一隻台灣藍鵲》，副標題為「從文字接龍，到會做事的 AI 代理人」。

   ![Cinematic Deck 示範作品《一隻台灣藍鵲》封面](../../attachments/threads-DguXsNbkqKM/photo-01.jpg)

2. **課程投影片：**以「大型語言模型（LLM）：一台接字機」說明模型從大量文字學習語言規律。

   ![LLM 像接字機的課程投影片](../../attachments/threads-DguXsNbkqKM/photo-02.jpg)

3. **權限主題：**以「權限（Permission），才是真正的門」區分提示詞規則與實際授權。

   ![說明 AI 權限與授權差異的課程投影片](../../attachments/threads-DguXsNbkqKM/photo-03.jpg)

4. **故事場景：**以夜間竹林中的小屋呈現藍鵲故事。

   ![竹林夜景中的 3D 故事場景](../../attachments/threads-DguXsNbkqKM/photo-04.jpg)

5. **段落目錄：**展示右側目錄，可瀏覽章節並跳到指定段落。

   ![可跳轉章節的簡報目錄畫面](../../attachments/threads-DguXsNbkqKM/photo-05.jpg)

6. **作品結尾：**回顧課程主題與全篇章節。

   ![藍鵲故事結尾與課程章節總覽](../../attachments/threads-DguXsNbkqKM/photo-06.jpg)

7. **場景縮圖：**展示作品中不同故事場景與投影片的接觸表。

   ![Cinematic Deck 多個故事場景與投影片縮圖](../../attachments/threads-DguXsNbkqKM/photo-07.jpg)

8. **分工主題：**以不同場域呈現「拆得開，才分頭做」的多代理人概念。

   ![以分區場景呈現多代理人分工的畫面](../../attachments/threads-DguXsNbkqKM/photo-08.jpg)

> 圖片來源為 @romanticamaj 的 [Threads 原貼文](https://www.threads.com/@romanticamaj/post/DguXsNbkqKM)。圖片署名 Gary Hsieh；原始作者及再散布授權狀態未確認。

## 作者留言與討論

- 作者補充，點擊畫面右上角可開啟簡報快轉列表，直接跳到指定投影片。
- 作者在另一則留言指出 GitHub 為 skill 下載位置，並表示希望大家使用、提供建議；原貼文也以幽默語氣請讀者捐款，支持開發者。
- 留言者稱讚作品沉浸、易懂；作者則提醒，故事如何搭配投影片仍仰賴製作者的設計能力。這是作者對創作流程的個人觀察，不代表工具能自動取代教學設計。

## 使用時的界線

- README 所述效能測試、離線檔案大小及支援情況屬專案作者資料，未在此獨立重現；硬體、瀏覽器及版本不同時，實際體驗可能不同。
- 生成式美術與腳本仍需人工審查；專案 README 將可查證的引用、視覺 review、lint、驗證及效能預算列為製作流程的一部分。
- 若讓 coding agent 安裝 skill、產生美術或改動專案，仍應先檢查工具要求的權限、外部服務與資料來源，並在版本控制中審閱產物。

## 來源與查核狀態

- [Threads 原貼文](https://www.threads.com/@romanticamaj/post/DguXsNbkqKM)（發布日期：2026-12-09；收集日期：2026-12-10）
- [Cinematic Deck GitHub 專案與 README](https://github.com/romanticamaj/cinematic-deck)
- [Cinematic Deck 展示頁](https://romanticamaj.github.io/cinematic-deck/)
- 本筆記依 2026-12-10 可見的 Threads 原貼、作者留言、GitHub README 與展示頁整理。展示頁的部分內容為互動式 3D 場景；功能、安裝方式及效能數據可能隨專案版本改變。
