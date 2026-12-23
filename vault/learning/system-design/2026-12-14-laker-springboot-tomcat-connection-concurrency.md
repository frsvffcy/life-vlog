---
title: Spring Boot／Tomcat：連線數與請求併發的差異
collected: 2026-12-14
platform: wechat
author: laker（CSDN 來源文章）
source: https://mp.weixin.qq.com/s/zPdnNYGitqmTQ9bimxMtNg
tags: [Spring Boot, Tomcat, 連線管理, 併發, 執行緒池]
---

# Spring Boot／Tomcat：連線數與請求併發的差異

## 摘要

文章以 Spring Boot 2.7.10 內嵌 Tomcat 9.0.73 為例，從 `max-connections`、`accept-count` 與工作執行緒說明連線容量和請求處理能力。最重要的區分是：**可維持的連線數，不等於同時執行應用程式請求的數量**。Tomcat NIO 可讓連線由 Acceptor／Poller 管理；一般同步請求仍須由工作執行緒處理。

文章亦以 Linux `ss` 指令觀察連線與佇列，並展示 Tomcat 的 Acceptor、Poller 和執行緒池實作。測試結果依賴文中環境，不宜直接當成其他作業系統或部署方式的固定容量公式。

## 版本與參數

文章限定的版本與預設值如下；實際設定仍應以執行中的容器版本、連接器及應用程式設定為準。

| 參數 | 文中值 | 用途 |
| --- | ---: | --- |
| `server.tomcat.accept-count` | 100 | 連線處理能力達上限時，交由作業系統 listen backlog 排隊的請求上限提示 |
| `server.tomcat.max-connections` | 8192 | Tomcat 同時接受／處理的連線上限 |
| `server.tomcat.threads.min-spare` | 10 | 最少保留的工作執行緒 |
| `server.tomcat.threads.max` | 200 | 內部工作執行緒池最大執行緒數 |
| `server.tomcat.connection-timeout` | 20 秒 | 連線被接受後，等待請求行等資料的逾時 |
| `server.tomcat.keep-alive-timeout` | 20 秒 | 等待同一 HTTP 連線上的下一個請求；未另行設定時使用 `connection-timeout` |
| `server.tomcat.max-keep-alive-requests` | 100 | 單一持續連線可處理的 HTTP 請求數上限 |

## 如何理解容量

- **連線不等於正在執行的請求**：`max-connections` 限制的是連線；在 NIO 下，閒置的 keep-alive 連線通常不會各自長時間佔用一條工作執行緒，但仍會使用連線相關資源。
- **執行緒數影響同步請求處理**：一般同步請求需要工作執行緒；`max=200` 是 Tomcat 內部執行緒池的上限，不代表應用一定能穩定處理 200 個請求，也不包括所有非同步處理情境。
- **佇列分屬不同層次**：`accept-count` 對應作業系統提供的連線佇列；Tomcat 的 `TaskQueue` 是工作執行緒池的任務佇列，兩者不是同一個佇列。內部執行緒池會優先擴張到最大執行緒數，再排入任務佇列；實際行為及容量仍取決於配置。
- **Keep-alive 請求數不是併發數**：`max-keep-alive-requests=100` 限制每條持續連線上的請求數，不是全站同時處理 100 個請求。

## 核對與限制

- Tomcat 9.0.73 原始碼將 `maxConnections` 設為 8192、`acceptCount` 設為 100、工作執行緒預設值設為 10／200；`SocketProperties` 的 `soTimeout` 預設為 20000 毫秒。Spring Boot 2.7.10 的 `connectionTimeout` 屬性本身未另設預設值，未覆寫時由 Tomcat 連接器預設承接。
- `accept-count` 會成為 socket backlog 的設定值，但核心參數（例如 Linux `somaxconn`）、作業系統與網路狀況都會影響實際效果。文中「連線數超過 `max-connections + accept-count + 1` 後不完成三次握手」是特定測試的觀察，**不是跨 OS／核心版本通用公式**；listen backlog 與 SYN 階段佇列也不能混為一談。
- `connection-timeout` 不是整條連線的固定存活期限。Tomcat 文件描述它為接受連線後等待請求 URI 行的時間；若未啟用獨立的上傳逾時，讀取請求本文時也可能沿用此逾時。等待同一連線下一個請求則由 `keep-alive-timeout` 控制。
- 執行緒數的「IO 密集型 10 倍 CPU、CPU 密集型 CPU+1」是粗略經驗法則，不能取代依服務時間、阻塞比例、記憶體和負載測試進行的容量規劃。
- 文章包含 RuoYi／Yudao 專案推廣段落，與 Tomcat 容量主題分開看待。正文雖提及多組 Linux 連線測試，這次取得的文章圖片中沒有可辨識的測試狀態截圖。

## 原文圖片

以下保存文章中可取得的三張圖片。第一張是 RuoYi 專案宣傳架構圖，第二張是與技術內容無關的人像，均非 Tomcat 連線架構或測試證據；第三張為依賴樹截圖，可佐證文章示例使用 Tomcat 9.0.73。圖片均未見 AI 生成標示。

### 專案宣傳架構圖（與本文技術主題不符）

![RuoYi Vue Pro 專案宣傳架構圖，圖中含 Vue、Nginx、Spring Boot、MySQL 等服務](../../attachments/wechat-zPdnNYGitqmTQ9bimxMtNg/ruoyi-vue-pro-promo-architecture.gif)

### 版本依賴截圖

![依賴樹截圖顯示 Spring Boot 2.7.10 與 Tomcat 9.0.73](../../attachments/wechat-zPdnNYGitqmTQ9bimxMtNg/spring-boot-tomcat-version.png)

## 來源

- [微信原文：SpringBoot 最大连接数及最大并发数是多少？？？](https://mp.weixin.qq.com/s/zPdnNYGitqmTQ9bimxMtNg)
- [CSDN 來源文章](https://laker.blog.csdn.net/article/details/130957301)
- [Spring Boot 2.7.10 常用屬性](https://docs.spring.io/spring-boot/docs/2.7.10/reference/html/application-properties.html)
- [Spring Boot 2.7.10 `ServerProperties`](https://github.com/spring-projects/spring-boot/blob/v2.7.10/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/web/ServerProperties.java)
- [Spring Boot 2.7.10 Tomcat 客製化程式](https://github.com/spring-projects/spring-boot/blob/v2.7.10/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/web/embedded/TomcatWebServerFactoryCustomizer.java)
- [Tomcat 9.0.73 `AbstractEndpoint`](https://github.com/apache/tomcat/blob/9.0.73/java/org/apache/tomcat/util/net/AbstractEndpoint.java)
- [Tomcat 9.0.73 `SocketProperties`](https://github.com/apache/tomcat/blob/9.0.73/java/org/apache/tomcat/util/net/SocketProperties.java)
