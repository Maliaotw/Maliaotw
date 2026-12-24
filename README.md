# Maliao

Python 後端工程師，從 MIS、DevOps 一路做到後端。現在做交易所的風控後台：接多家交易所的資料、跨資料庫出報表與告警，系統跑在 Kubernetes 上。維運出身，寫完的東西上線後也自己顧。用 AI 寫程式，審查與測試自己負責，也把 LLM 接進實際的業務流程。

## 工作上

交易所風控與營運後台（內部系統，程式碼不公開）：

- 整合多家交易所的現貨與合約帳戶資料，做風控篩選、可疑帳戶監控、每日結算報表與資金總覽，異常交易即時推到通訊軟體。
- 依資料量混用 PostgreSQL、TimescaleDB、ClickHouse、MongoDB、Redis，跨庫報表由 Celery 與 Airflow 排程產出，Metabase 給營運自助查詢。
- 把服務從 EC2 搬上 EKS，負責 Kubernetes 設定、監控與事故處理。

## 業餘作品

| 專案 | 在做什麼 | 技術 |
| --- | --- | --- |
| [django-htmx-backoffice](https://github.com/Maliaotw/django-htmx-backoffice) | 虛構電商「晴木選物」的售後後台：角色權限與資料範圍、AI 分類建議（客服採用才生效）、報表與 CSV 匯入匯出。[示範站](https://django-htmx-backoffice.onrender.com/)（閒置會休眠，首次開啟約需 1 分鐘） | Django、htmx、Celery、PostgreSQL、Tailwind |
| [XCMDB](https://github.com/Maliaotw/XCMDB/tree/v2) | 從機房到雲端的 CMDB，從零重寫：權限是「角色 × 業務線」，採集 vCenter、iDRAC、AWS、阿里雲（全用模擬器，免費帳號就能跑） | Django + DRF、Vue 3 + TypeScript、OpenAPI |
| [pastes](https://github.com/Maliaotw/pastes) | macOS 剪貼簿紀錄：⇧⌘V 叫出搜尋，晚上用本機 Ollama 寫日報，資料不離開電腦 | Tauri 2（Rust）、Svelte 5、SQLite FTS5 |
| [iiiedu](https://github.com/Maliaotw/iiiedu) | 資策會課程資料分析：Excel 匯入與清洗，Highcharts 呈現趨勢 | Django、Pandas、PostgreSQL |

## 我寫系統時在意的事

- 分層與權限邊界寫清楚：哪一層能 import 哪一層，由 CI 擋。
- AI 只給建議，人來決定；呼叫 LLM 前遮罩個資、驗證回應格式、設每日花費上限。
- 示範一定跑得起來：`docker compose up` 加上固定的示範資料，不需要付費帳號。

## 技術

- 後端：Python、Django、DRF、Celery、FastAPI
- 資料：PostgreSQL、TimescaleDB、ClickHouse、MongoDB、Redis、Airflow、Metabase
- 維運：Kubernetes（EKS）、Docker、Ansible、Terraform、Nginx / OpenResty、VMware vSphere
- 前端：htmx、Alpine.js、Tailwind / DaisyUI、Vue 3、TypeScript
- AI：LLM 接入（結構化輸出、遮罩、花費控管）、本機模型（Ollama）、AI 協作開發

## 更早的作品

維運時期寫的工具與 SDK：[pyesxi](https://github.com/Maliaotw/pyesxi)、[pyvsphere](https://github.com/Maliaotw/pyvsphere)、[AnsibleRunner](https://github.com/Maliaotw/AnsibleRunner)、[pyterraform](https://github.com/Maliaotw/pyterraform)。
