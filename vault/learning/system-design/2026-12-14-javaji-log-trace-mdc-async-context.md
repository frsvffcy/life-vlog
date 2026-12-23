---
title: Spring Boot 使用 MDC 串接請求與非同步執行緒日誌
collected: 2026-12-14
platform: wechat
author: Java基基（轉載內容標示來源 CSDN；程式碼註記署名 JCccc）
source: https://mp.weixin.qq.com/s/1YY3d0wTIBefpYUtFcPoMg
tags: [Spring Boot, SLF4J MDC, Logback, 日誌關聯, 非同步上下文, 可觀測性]
---

# Spring Boot 使用 MDC 串接請求與非同步執行緒日誌

## 摘要

文章示範以 SLF4J MDC 為每次 Web 請求加上 `TRACE_ID`，再透過 Logback pattern 將 ID 印在每行日誌前，方便從交錯的日誌中搜尋同一請求。Spring MVC 攔截器會從請求標頭讀取 `TRACE_ID`；沒有提供時則產生 UUID。

對 `@Async` 使用的執行緒池，文章以自訂 `ThreadPoolTaskExecutor` 包裝 `Runnable` 和 `Callable`，在提交任務時複製父執行緒的 MDC context，讓非同步任務日誌也帶有相同 ID。這是應用程式內的日誌關聯範例，**不是完整的分散式追蹤系統**。

## 實作脈絡

1. Logback pattern 使用 `%X{TRACE_ID}` 輸出 MDC 欄位。
2. `HandlerInterceptor.preHandle` 從 `TRACE_ID` 請求標頭取值，否則產生 UUID 並放入 MDC。
3. `afterCompletion` 移除請求執行緒的 `TRACE_ID`。
4. `@Async("MyExecutor")` 指定自訂執行緒池；執行緒池提交任務時複製 MDC map，工作完成後清理。
5. 文中日誌截圖對照了同步請求、未傳遞 MDC 的非同步任務，以及包裝後的非同步日誌。

## 核對與限制

- **不是分散式 tracing**：文章只展示單一 Spring Boot 應用程式內的請求 ID 與執行緒池傳遞，沒有展示向下游服務傳播、span／parent 關係或追蹤後端整合。更精確地說，這是 correlation ID（關聯 ID）方案。
- **外部標頭需驗證**：範例允許用戶端傳入 `TRACE_ID`，但未示範格式、長度或來源驗證。正式服務應決定是否信任上游代理提供的值，並限制允許的字元與長度，避免偽造、超長輸入或日誌注入。
- **MDC 清理策略**：範例在非同步任務結束時呼叫 `MDC.clear()`，可能清掉工作執行緒上其他既有 MDC 欄位。若需要保留其他上下文，可在執行前保存舊 map，完成後還原。
- **傳遞範圍有限**：只有經過此自訂 executor 包裝的任務會複製 MDC；不能假設任意新執行緒、其他 executor、Reactive pipeline 或下游 HTTP/RPC 呼叫都會自動帶上 ID。
- **執行緒池設定值得注意**：範例將 `corePoolSize` 與 `maxPoolSize` 都設為 5，佇列容量為 500；因此池不會從 5 條執行緒擴張到更多執行緒。任務佇列滿後的拒絕行為也應依實際需求明確設定與監控。
- **API 名稱釐清**：MDC 是 SLF4J 的診斷上下文 API；Lombok 的 `@Slf4j` 主要是產生 logger 欄位，不是 MDC 的提供者。

## 原文圖片

以下依文章順序保存 12 張內文圖片。前 7 張為問題示意、日誌結果、專案結構及程式碼／日誌截圖；第 4 張是橫向窄圖，細節不易辨讀。第 8 張 QR code 與最後 4 張資源目錄圖屬知識星球／課程宣傳，和本文 MDC 實作無直接關係。部分圖可見 CSDN 或 Java 基基浮水印；未見 AI 生成標示。

### 問題與技術示例

![文章以對話截圖描述線上日誌量大、搜尋困難](../../attachments/wechat-1YY3d0wTIBefpYUtFcPoMg/01-log-search-problem.png)

![日誌輸出範例，展示以請求識別碼串起相關日誌](../../attachments/wechat-1YY3d0wTIBefpYUtFcPoMg/02-correlated-log-example.png)

![Trackdemo 範例專案目錄結構](../../attachments/wechat-1YY3d0wTIBefpYUtFcPoMg/03-demo-project-structure.png)

![原文中的橫向窄幅截圖，畫面內容不易辨讀](../../attachments/wechat-1YY3d0wTIBefpYUtFcPoMg/04-narrow-article-screenshot.png)

![程式碼截圖標示以 @Async 指定 MyExecutor](../../attachments/wechat-1YY3d0wTIBefpYUtFcPoMg/05-async-executor-code.png)

![尚未傳遞 MDC 時，非同步子執行緒的日誌缺少 TRACE_ID](../../attachments/wechat-1YY3d0wTIBefpYUtFcPoMg/06-async-without-trace-id.png)

![包裝執行緒池後，非同步日誌也帶有 TRACE_ID](../../attachments/wechat-1YY3d0wTIBefpYUtFcPoMg/07-async-trace-id-propagated.png)

## 來源

- [微信原文：Spring Boot 实现日志链路追踪，无需引入组件，让日志定位更方便！](https://mp.weixin.qq.com/s/1YY3d0wTIBefpYUtFcPoMg)
- [CSDN 來源文章](https://blog.csdn.net/qq_35387940/article/details/125062368)
- [SLF4J MDC 文件](https://www.slf4j.org/manual.html#mdc)
- [Logback：Layouts 與 MDC](https://logback.qos.ch/manual/layouts.html#mdc)
