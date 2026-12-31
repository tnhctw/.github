# 台南聖教會技術小組

**TNHC Technical Team**

我們維護[台南聖教會](https://tnhc.org.tw)的資訊系統與網路，協助會友報名課程，也支援同工管理班級、場地和行政報表。

## 服務入口

| 服務 | 用途 |
|---|---|
| [門訓系統](https://service.tnhc.org.tw/) | 門訓選課、會友資料、班級出席與繳費紀錄 |
| [教室借用系統](https://service.tnhc.org.tw/class/) | 申請與管理教室借用 |
| [QuizDock](https://quizdock.091299.xyz/) | 主持即時測驗、輸入遊戲代碼加入作答 |

## 教室借用與門訓共用登入

[門訓會友中心](https://service.tnhc.org.tw/member.php)和[教室借用](https://service.tnhc.org.tw/class/)共用南聖服務網帳號。已在同一瀏覽器登入門訓的會友，只要登入仍有效，就能直接開啟[我的借用](https://service.tnhc.org.tw/class/mine)，不用另辦帳號。

**[使用門訓帳號登入教室借用](https://service.tnhc.org.tw/class/login)** · 可用門訓帳號與密碼，或已綁定的 Google 帳號。從這個入口登入後會開啟「我的借用」。若從借用表單登入，系統會帶你回到原來的表單。

### 如何借用教室與設備

1. 開啟[教室借用總表](https://service.tnhc.org.tw/class/)，查看週五至週日的空檔。每格為 30 分鐘。
2. 在開放登記期間選擇教室、時段和所需設備。首次借用或須知更新後，請先閱讀並同意借用須知。
3. 確認系統帶入的姓名、電話與單位，再送出登記。部分教室限小組長以上借用，申請可能需要同工核實。
4. 到[我的借用](https://service.tnhc.org.tw/class/mine)查看紀錄。登記期間內可變更或取消借用。

## QuizDock 互動測驗

同工可以用 [QuizDock](https://github.com/quizdock/quizdock) 製作題目，在課程或小組聚會中主持即時測驗。參加者用手機輸入主持人提供的遊戲代碼（PIN），就能加入測驗並作答。

技術小組負責架設與維護 QuizDock，使用 Docker Compose 部署服務，並由 Keycloak 管理登入。

## 技術與維運

門訓系統以 TypeScript、Node.js 和 Hono 開發，教室借用系統使用 Rust 與 Axum 框架開發，學期工作台也使用 Rust。資料服務使用 PostgreSQL 和 Redis。

小組負責 Google Cloud 上的服務部署與監控，使用 Linux、Nginx 和 Docker，也維護教會的 UniFi 網路、QNAP 儲存設備與資料備份。

## 南聖服務網沿革與前後對照

南聖服務網先升級 PHP 與資料庫，再分階段將門訓功能從 `disciple`（PHP）移至 `disciple-ts`（TypeScript）。第一階段先切換點名資料的寫入，接著才切換前台與後台主要功能。

| 日期 | 項目 | 變更前 | 變更後 |
|---|---|---|---|
| 2026-05-17 | 應用程式與資料庫 | PHP 5、MySQL | PHP 8.5、PostgreSQL |
| 2026-05-23 | 網站伺服器 | Apache | Nginx、PHP-FPM，搭配 Redis |
| 2026-09-23 | 點名 | PHP 處理點名寫入 | 後台點名、會友點名與掃碼三個寫入入口切換至 TypeScript（`disciple-ts`） |
| 2026-10-06 | 前台 | PHP 處理會友中心與選課 | 會友中心、課程查詢與選課車切換至 TypeScript（`disciple-ts`） |
| 2026-10-06 | 後台 | PHP 處理主要管理頁面 | 後台主要功能切換至 TypeScript（`disciple-ts`），剩餘入口逐項移植或停用 |
| 2026-11-27 | 業務資料表結構 | 在 `disciple/migrations/` 維護 | 改在 `disciple-ts/migrations/` 統一維護，沿用原有 PostgreSQL 資料庫 |
| 2026-12-18 | 教室借用 v1.0.0 | 用 Google 表單與試算表登記 | 使用 Rust 與 Axum 開發，支援線上查詢空檔、登記與變更借用，並以門訓帳號管理個人紀錄 |
| 2026-12-25 | PHP 退場停用 | 舊 PHP-FPM 服務仍在線上待命 | 正式機停用 `php8.5-fpm`，未移植 `.php` 改回 `404` |
| 2026-12-31 | PHP 退場封存 | 舊倉庫尚未封存 | 完成 PHP 退場收尾並封存舊 PHP 倉庫，門訓系統全面由 `disciple-ts` 提供服務 |

**PHP 退場已完成。** 門訓功能已全數由 `disciple-ts`（v1.0.0）處理，舊 PHP 服務已停用並封存。

應用程式原始碼與維運文件存放於私有倉庫，僅供獲授權的小組成員存取。
