---
title: 語意向量＋AI agent：每週清理規則重複與矛盾，維護 SSOT
published: 2026-11-15
collected: 2026-12-23
platform: threads
author: dustin_gmat
source: https://www.threads.com/@dustin_gmat/post/DfxL4yGmEVR
tags: [AI 協作, 語意向量, SSOT, 上下文]
---

# 語意向量＋AI agent：每週清理規則重複與矛盾，維護 SSOT

@dustin_gmat（Dustin GMAT）普及「語意向量」搭配 AI agent 的重要性。[Threads 原貼文](https://www.threads.com/@dustin_gmat/post/DfxL4yGmEVR)

## 語意向量是什麼

沒有語意向量，在 Google 打「睡不著 怎麼辦」只找得到有準確單詞的文章，寫「失眠」的就找不到。語意向量把每段文字的語意化成數學座標：「睡不著」與「失眠」在座標上的距離，遠比「睡不著」與「Bestie」近，從而跳脫字面、從語意判斷誰與誰相近。

## 做法

- 把文字切斷打上向量現在成本非常低：Google 的向量嵌入模型每百萬字才約 6 元台幣，本機向量模型也不吃什麼硬體資源，隨便一台筆電都跑得動。
- 請 AI 把你的規則、文檔內容切塊打向量，寫腳本比對相似度；相似度過高的讓 AI 具體比對，很有可能就是重複（默默浪費 token）或矛盾（讓模型無所適從）。
- 作者每週清理一次，確保 SSOT（單一事實只放一個地方），模型出錯率變少，額度也變省。
- 想做的直接把這篇貼文連結或下方文章丟給 AI 即可。

作者回文附文章：[規則越加，Claude 越不聽話——派一隊 AI 重整設定，常態上下文省 36%](https://www.agentcrew.cc/blog/posts/zh/harness-slim-down-36/)（註：該文已封存，內容併入作者新文，之後只在新文更新；原網址保留供參考。）

## 其他回覆

留言共 14 則，重要討論：

- 質疑：36% 精簡成果包含移除敘事、調整 @import、按需載入、規則重構等多個步驟，沒有獨立證據證明 Embedding 比直接 Prompt Audit 或 Subagents 審查更高效益；問是否有對照實驗（去重準確率、誤判率、Token 成本、行為一致性），以及在什麼文件規模下加 Embedding 才划算（幾萬 Tokens 直接 Prompt Audit 可能就夠，幾十萬以上才展現優勢，實際門檻需實驗）。高相似度不等於重複，適用範圍、條件、優先順序不同時必須共存，仍需 LLM 上下文推理。
- 補充：Sentence-BERT 論文（Reimers & Gurevych, 2019）指出，10,000 個句子兩兩比對需近 5,000 萬次推論（單張 V100 約 65 小時），轉向量比 cosine 約 5 秒；兩兩比對成本隨規則數量平方成長。規則少、塞得進上下文時直接交給 LLM 比較單純；規則多到塞不下，向量適合先篩候選，最後是否重複、矛盾或並存仍由 LLM 判斷。
- 語意搜尋也可拿來檢索過去對話記憶；且不必向量與關鍵字二擇一，可先跑關鍵字、查不到再跑向量。
