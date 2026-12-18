# 台南聖教會技術小組

**TNHC Technical Team**

我們維護[台南聖教會](https://tnhc.org.tw)的資訊系統與網路，協助會友報名課程，也支援同工管理班級、場地和行政報表。

## 服務入口

| 服務 | 用途 |
|---|---|
| [南聖服務網](https://service.tnhc.org.tw/) | 門訓選課、會友資料、班級出席與繳費紀錄 |
| [教室借用系統](https://service.tnhc.org.tw/class/) | 申請與管理教室借用 |
| [學期工作台](https://service.tnhc.org.tw/v2/) | 查閱學期統計與行政報表 |

## 技術與維運

門訓系統以 TypeScript、Node.js 和 Hono 開發，學期工作台使用 Rust。資料服務使用 PostgreSQL 和 Redis。

小組負責 Google Cloud 上的服務部署與監控，使用 Linux、Nginx 和 Docker，也維護教會的 UniFi 網路、QNAP 儲存設備與資料備份。

## 南聖服務網沿革與前後對照

南聖服務網先升級 PHP 與資料庫，再分階段將門訓功能從 `disciple`（PHP）移至 `disciple-ts`（TypeScript）。第一階段先切換點名資料的寫入，接著才切換前台與後台主要功能。

| 日期 | 項目 | 變更前 | 變更後 |
|---|---|---|---|
| 2026-05-17 | 應用程式與資料庫 | PHP 5、MySQL | PHP 8.5、PostgreSQL |
| 2026-05-23 | 網站伺服器 | Apache | Nginx、PHP-FPM，搭配 Redis |
| 2026-09-23 | 點名 | PHP 處理點名寫入 | 繼承站接手後台點名、會友點名與掃碼三個寫入入口 |
| 2026-10-06 | 前台 | PHP 處理會友中心與選課 | 繼承站接手會友中心、課程查詢與選課車 |
| 2026-10-06 | 後台 | PHP 處理主要管理頁面 | 繼承站接手後台主要功能，剩餘入口逐項移植或停用 |
| 2026-11-27 | 業務資料表結構 | 在 `disciple/migrations/` 維護 | 改在 `disciple-ts/migrations/` 統一維護，沿用原有 PostgreSQL 資料庫 |

**PHP 退場仍在進行中。** 門訓主要功能已由繼承站處理，舊 PHP 服務尚未完成退場驗收。

應用程式原始碼與維運文件存放於私有倉庫，僅供獲授權的小組成員存取。
