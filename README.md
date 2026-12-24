# Maliao

運維開發出身的 Python 後端工程師。2016 年從 MIS 起步，2019 年轉做運維開發，現在做交易所的風控後台；帶過 9 人以下的小組。用 AI 寫程式，審查和測試自己負責。

- **現在**：交易所風控後台。整合多家交易所資料，跨庫出報表與告警（PostgreSQL、TimescaleDB、ClickHouse），服務跑在 EKS。
- **之前**：運維平台。CMDB 與一鍵開虛擬機、網域與憑證自動續簽、自建 CDN、產品升級平台，串接 vCenter、OpenStack 和各家雲與 DNS 的 API。
- **家裡**：一台 Mac、一台 NAS、兩台 NVIDIA GB10，用 vLLM 跑本機模型，撐起一個內容網站的資料產線。

## 作品

| 專案 | 在做什麼 | 技術 |
| --- | --- | --- |
| [django-htmx-backoffice](https://github.com/Maliaotw/django-htmx-backoffice) | 電商售後後台：角色權限與資料範圍、AI 分類建議、報表與匯入匯出。[示範站](https://django-htmx-backoffice.onrender.com/)（首次開啟約需 1 分鐘） | Django、htmx、Celery、PostgreSQL |
| [XCMDB](https://github.com/Maliaotw/XCMDB/tree/v2) | 把工作上做過的 CMDB 從零重寫，採集 vCenter、iDRAC、AWS、阿里雲（全用模擬器） | Django + DRF、Vue 3 + TypeScript |
| [pastes](https://github.com/Maliaotw/pastes) | macOS 剪貼簿紀錄，晚上用本機模型寫日報，資料不離開電腦 | Tauri 2（Rust）、Svelte 5、SQLite |
| [iiiedu](https://github.com/Maliaotw/iiiedu) | 資策會課程資料分析與趨勢圖表 | Django、Pandas、PostgreSQL |

運維時期開源的小工具：[pyvsphere](https://github.com/Maliaotw/pyvsphere)、[pyesxi](https://github.com/Maliaotw/pyesxi)、[AnsibleRunner](https://github.com/Maliaotw/AnsibleRunner)、[pyterraform](https://github.com/Maliaotw/pyterraform)。

## 我在意的事

- 分層與權限邊界寫成規則，交給 CI 和程式去擋。
- 上線後的事也算開發：任務能重試、看得到失敗原因、出事有告警可查。
- 動正式環境先備份、先演練，出問題退得回去。

## 技術

- **每天在用**：Python、Django、DRF、Celery · PostgreSQL、TimescaleDB、ClickHouse、MongoDB、Redis · Kubernetes（EKS）、Docker · Django Template、htmx、Alpine.js · vLLM
- **運維時期主力**：Ansible、Terraform、GitLab CI、Jenkins、Spinnaker · Zabbix、ELK、Grafana · vCenter、OpenStack、阿里雲 · Nginx／OpenResty
- **用過、玩過**：Vue 3、FastAPI、Rust（Tauri）、Svelte、GCP
