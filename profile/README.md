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

## 南聖服務網沿革

| 時間 | 里程碑 |
|---|---|
| 2026 年 5 月 | 升級 PHP，將資料庫從 MySQL 遷移至 PostgreSQL |
| 2026 年 9 月 | 三個點名入口改由 TypeScript 處理 |
| 2026 年 10 月 | TypeScript 繼承站接手門訓前台與後台主要功能 |
| 2026 年 11 月 | 將業務資料表的結構變更集中到繼承站管理 |

應用程式原始碼與維運文件存放於私有倉庫，僅供獲授權的小組成員存取。
