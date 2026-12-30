---
title: 程式動畫 Skills：motion-design-skills＋manim-skills
published: 2026-12-30
collected: 2026-12-30
platform: threads
author: jiaxu2202
source: https://www.threads.com/@jiaxu2202/post/Dhjp0NfH2S1
tags: [AI影片, 程式動畫, Claude Code, Remotion, Manim, After Effects, skills]
---

# 程式動畫 Skills：motion-design-skills＋manim-skills

@jiaxu2202 分享兩個 iart-ai 的開源 skills 包，感嘆「這些 skill 畫的圖跟影片，怎麼醬漂亮」。以下內容經查證兩個 repo 的 README（2026-12-30 查證）整理，非僅抄貼文。

![motion-design-skills repo 預覽卡](../../attachments/threads-Dhjp0NfH2S1/photo-01.jpg)

## motion-design-skills

- Repo：[github.com/iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills)（MIT，查證時 443 Stars）
- 定位：把動態設計基礎、引擎與品牌元素做成可安裝的 AI coding agent skills。
- 含 9 個 skills：
  - `animation-principles`：不綁技術的 timing、easing 與動畫 12 原則
  - `color-motion`：配色、漸層、OKLCH/Lab 色彩插值與渲染色彩管理
  - `shot-composition`：格線、安全區、焦點層級與 2D/3D 鏡頭構圖
  - `motion-art-direction`：動態語言、節奏、層級與克制的創意指導
  - `after-effects`：AE expressions、綁定、匯出配方與專案整理
  - `beat-sync-editing`：跟拍剪輯、轉場、變速
  - `remotion-video`：用 React 程式化產資料驅動影片，渲染 MP4/GIF
  - `logo-animation`：logo reveal、stinger、splash 與 loader
  - `motion-background`：mesh gradient、shader aurora、粒子等循環背景
- 觸發情境：修動畫手感（太僵、太飄）、文字/logo/背景動畫、Remotion 程式產片、After Effects 工作、跟音樂剪輯。

## manim-skills

- Repo：[github.com/iart-ai/manim-skills](https://github.com/iart-ai/manim-skills)（MIT，查證時 38 Stars）
- 定位：Manim 數學動畫 skills，用 Manim Community Edition 把方程式、函數圖形做成 3Blue1Brown 風格解說影片，渲染 MP4。
- 含 1 個 skill：`manim`——Python 寫 Scenes 與 Mobjects、LaTeX/MathTex 方程式變形、圖形與 ValueTracker、3D 與移動鏡頭，CLI 渲染 MP4/GIF，含「先渲染一幀驗證」的流程。
- 範例 prompt：畢氏定理證明動畫、畫 f(x)=sin(x) 並追蹤 y 值、二次公式逐項變形、3D 曲面旋轉。

> 注意：原貼第二個連結把 repo 名與主題標籤黏在一起（`manim-skillsprogrammatic_animation`），點了到不了 repo；正確連結如上。

## 安裝方式（兩包相同）

```bash
npx skills add iart-ai/motion-design-skills
npx skills add iart-ai/manim-skills
```

或以 Claude Code plugin marketplace 安裝：

```text
/plugin marketplace add iart-ai/motion-design-skills
/plugin install motion-design-skills
```

適用工具：Claude Code、Cursor、Codex 及 40+ agents（repo 自述）。兩包同屬 iart-ai 的 19 包開源 skills 集合（另有 TikTok、YouTube、電商、解說、地圖動畫等），可只裝需要的；總覽在 [iart.ai/skills](https://www.iart.ai/skills)。

## 備註

- 未登入頁面未顯示留言，無作者回文或重要回覆可收。
- Stars 數為 2026-12-30 查證當下數字，會變動。
