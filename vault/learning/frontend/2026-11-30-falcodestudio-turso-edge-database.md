---
title: Turso：以 SQLite 為基礎的雲端邊緣資料庫
published: 2026-09-17
collected: 2026-11-30
platform: threads
author: falcodestudio
source: https://www.threads.com/@falcodestudio/post/DdZ_GmwEz6t
tags: [前端開發, 後端資料庫, SQLite, Turso, 邊緣運算, Side Project]
---

# Turso：以 SQLite 為基礎的雲端邊緣資料庫

## 摘要

@falcodestudio 在「FALCO30」系列第二十一集介紹 [Turso](https://turso.tech/)：以 SQLite／libSQL 為基礎的雲端資料庫服務，主打將資料複製到靠近使用者的節點，降低讀取延遲，並保留熟悉的 SQLite 開發體驗。[Threads 原貼文](https://www.threads.com/@falcodestudio/post/DdZ_GmwEz6t)

此資源本質上是後端資料庫介紹；因目前 vault 尚無「後端開發」分類，暫收在「學習 → 前端開發」，並以標籤標明資料庫與 Side Project 用途。

## 貼文重點

- 基本流程：在 Turso 建立資料庫、取得連線資訊，再於程式中設定連線。
- 貼文提及的用途是為 Side Project 選擇資料庫；同系列下一集接著介紹 Clerk 身分驗證服務。
- 貼文列出的免費方案額度為最多 100 個資料庫、5GB 儲存、每月 5 億次讀取與 1,000 萬次寫入。

## 額度與服務現況

- 截至 2026-11-30 查閱，[Turso 官方價格頁](https://turso.tech/pricing)仍列出免費方案 100 個資料庫、5GB 儲存、每月 500 million rows read 與 10 million rows written。官方以「rows read／rows written」描述用量，與貼文簡稱的讀取、寫入次數不完全等同；實際計量方式及額度應以官方當期方案為準。
- Turso 於 2026-10-02 [宣布加入 Supabase](https://turso.tech/blog/turso-is-joining-supabase)。公告表示 Turso 平台會繼續運作、Turso Database 維持開源，並預告後續會有更深入的整合。
- 方案、超額計費設定及產品方向可能變動。正式採用前應查看最新價格與服務條款，不要把貼文中的免費額度視為長期保證。

## 來源

- [Threads 原貼文（2026-09-17）](https://www.threads.com/@falcodestudio/post/DdZ_GmwEz6t)
- [Turso 官方文件](https://docs.turso.tech/introduction)
- [Turso 官方價格頁](https://turso.tech/pricing)
- [Turso 加入 Supabase 公告](https://turso.tech/blog/turso-is-joining-supabase)
- 本筆記整理貼文介紹及截至 2026-11-30 查閱的官方方案與公告；服務功能、額度及公司資訊可能更新，使用前請重新核對官方來源。
