# 台南聖教會技術小組

**TNHC Technical Team** — 維護台南聖教會（[tnhc.org.tw](https://tnhc.org.tw)）對內服務系統的基礎設施與應用程式。

---

## 系統總覽

### [disciple](https://github.com/tnhctw/disciple) — 門訓報名系統

南聖服務網（`service.tnhc.org.tw`）的主體應用程式，供教會成員報名門徒訓練課程、管理班級出席與費用紀錄。

| 項目 | 說明 |
|---|---|
| 前端 | Tailwind CSS v3、HTMX 2.0.4 |
| 後端 | PHP 8.5 + Smarty 3 |
| 資料庫 | PostgreSQL 17 |
| 伺服器 | Nginx + PHP-FPM（GCP, asia-east1-c） |

---

### [rebuilddisciple](https://github.com/tnhctw/rebuilddisciple) — 基礎設施管理

GCP 部署工作流程、伺服器設定參考版本、以及遷移過程中的技術紀錄，供系統管理人員查閱。

| 項目 | 說明 |
|---|---|
| 雲端平台 | Google Cloud Platform（`appserver-194213`） |
| VM | `rebuild-disciple-20260517`（Ubuntu 26.04, asia-east1-c） |
| 備份策略 | 3-2-1 備份（本機 NAS + GCP）、每日健康檢查 |
| Session/Cache | Redis |

---

## 遷移歷程

| 時間 | 里程碑 |
|---|---|
| 2026-05-17 | PHP 5 / MySQL → PHP 8.5 / PostgreSQL 遷移完成 |
| 2026-05-19 | 前台選課流程修復；多重身份 bitmask 系統完成 |
| 2026-05-23 | Apache → Nginx + PHP-FPM + Redis 遷移完成 |

---

*私有倉庫，限內部人員存取。*
