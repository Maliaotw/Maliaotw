# Maliao

運維開發出身的 Python 後端工程師。2016 年從 MIS 起步，2019 年轉做運維開發，把機房、雲、網域、CDN、升級流程這些日常維運做成內部平台；現在做交易所的風控後台，系統跑在 Kubernetes 上。帶過 9 人以下的小組。用 AI 寫程式，需求拆解、審查和測試自己負責。

## 現在：交易所風控後台

內部系統，程式碼不公開：

- 整合多家交易所的現貨與合約帳戶資料，做風控篩選、可疑帳戶監控、每日結算報表與資金總覽，異常交易即時推到通訊軟體。
- 依資料量混用 PostgreSQL、TimescaleDB、ClickHouse、MongoDB、Redis，跨庫報表由 Celery 排程產出，Metabase 給營運自助查詢。
- 把服務從 EC2 搬上 EKS，負責 Kubernetes 設定、監控與事故處理。

## 之前：運維開發（2019 起）

在兩家公司做運維平台，串接混合雲與各家服務商的 API，把重複的維運工作變成後台上的一個按鈕：

- **CMDB 與開機流程**：機房、機櫃、資產、ISP 線路管理；串接 vCenter 與 OpenStack 資源池，一個入口開虛擬機，從建立、業務初始化到堡壘機授權一路自動化，底層用 Terraform。
- **網域、憑證與線路**：高併發 WHOIS／DIG 查詢做網域到期提醒；包 acme.sh 加上商業憑證，到期前自動續簽；標準化 CDN 回源、解析與自測檢查，跟著上下線流程自動更新設定。
- **自建 CDN**：Django 管理節點，下發 Nginx／OpenResty 設定與簡易 CC 防禦；節點 agent 從佇列收變更、重載、回報健康，再配合 DNS 自動增減線路。
- **升級平台**：產品升級標準化，Ansible 更新虛擬機、K8s 與 Spinnaker 升級容器，連同資料庫與 Apollo 設定；健康檢查與重啟參數化，每週統計自動升級成功率。
- **驗證與安全**：多個 AD 網域整合成統一的 LDAP 驗證，閘道後台管 IP 綁定；Wazuh 告警規則定期從 Elasticsearch 篩出異常並通知。
- **團隊流程**：GitLab CI 自動編譯與發佈、打包映像並帶版本號和健康檢查；維護 Nexus 與 Squid 代理，讓內網開發也裝得到套件。

部分工具整理後開源：[pyvsphere](https://github.com/Maliaotw/pyvsphere)、[pyesxi](https://github.com/Maliaotw/pyesxi)、[AnsibleRunner](https://github.com/Maliaotw/AnsibleRunner)、[pyterraform](https://github.com/Maliaotw/pyterraform)。

2020–2021 年在 PyCon TW 開發組當志工，擴充大會網站的 Django Admin 與模板。

## 更早：MIS（2016–2019）

建自動化測試環境、架 Zabbix 監控，寫了 [Zabbix 告警看板](https://github.com/Maliaotw/Zabbix-Alarm-Monitor)、資產管理系統，還有照公司流程做的 [打字測驗](https://github.com/Maliaotw/TypingTest)。

## 自架實驗室

家裡一台 Mac、一台 NAS、兩台 NVIDIA GB10，撐起一個內容網站的資料產線：

- 兩台 GB10 用 vLLM 跑開源模型，一台負責主力生成，一台當判官；另外跑 ComfyUI 生圖、Whisper 轉寫和語音合成。Mac 上的分流器看兩台的負載派工。
- 八條產出線都走「採集 → 查證 → 判斷 → 上站 → 發佈 → 量測」：資料一律先標待查，引文要能在來源頁上逐字對到才上站；stage 先、prod 後。
- Dagu 排程、supervisor 管常駐程式、Cloudflare Tunnel 對外、自建搜尋閘道（SearXNG），加上機器負載與產線看板；靜默失敗的事故都寫成紀錄。

## 作品

| 專案 | 在做什麼 | 技術 |
| --- | --- | --- |
| [django-htmx-backoffice](https://github.com/Maliaotw/django-htmx-backoffice) | 虛構電商「晴木選物」的售後後台：角色權限與資料範圍、AI 分類建議（客服採用才生效）、報表與 CSV 匯入匯出。[示範站](https://django-htmx-backoffice.onrender.com/)（閒置會休眠，首次開啟約需 1 分鐘） | Django、htmx、Celery、PostgreSQL、Tailwind |
| [XCMDB](https://github.com/Maliaotw/XCMDB/tree/v2) | 把工作上做過的 CMDB 從零重寫：權限是「角色 × 業務線」，採集 vCenter、iDRAC、AWS、阿里雲（全用模擬器，免費帳號就能跑） | Django + DRF、Vue 3 + TypeScript、OpenAPI |
| [pastes](https://github.com/Maliaotw/pastes) | macOS 剪貼簿紀錄：⇧⌘V 叫出搜尋，晚上用本機 Ollama 寫日報，資料不離開電腦 | Tauri 2（Rust）、Svelte 5、SQLite FTS5 |
| [iiiedu](https://github.com/Maliaotw/iiiedu) | 資策會課程資料分析：Excel 匯入與清洗，Highcharts 呈現趨勢 | Django、Pandas、PostgreSQL |

## 我寫系統時在意的事

- **邊界先講清楚**：哪一層能呼叫哪一層、哪個角色看得到哪些資料，寫成規則交給 CI 和程式去擋，不靠大家記得。
- **上線後的事也算開發**：背景任務要能重試，看得到上次執行的時間、結果和失敗原因；出事時有錯誤追蹤和告警可查，不用登進機器猜。
- **動正式環境要留退路**：改資料、搬服務之前先備份，先在測試環境演練，每一步都留下查詢結果和數字，出問題時退得回去。
- **AI 只給建議，由人決定**：呼叫 LLM 前遮罩個資、檢查回應格式、設定花費上限。

## 技術

**每天在用**

- Python、Django、DRF、Celery：工作上的風控後台和個人作品都用這套。
- PostgreSQL、TimescaleDB、ClickHouse、MongoDB、Redis：依資料量和查詢方式選資料庫，報表跨庫組合。
- Kubernetes（EKS）、Docker：部署、監控、處理線上事故。
- Django Template、htmx、Alpine.js：畫面由伺服器端模板渲染，htmx 做局部更新，Alpine.js 補小互動，不另寫前端框架。
- vLLM、NVIDIA GB10：自架本機模型推論。

**運維開發時期的主力**

- 自動化與部署：Ansible、Terraform、Jenkins、GitLab CI、Spinnaker、Harbor
- 監控與告警：Zabbix、Grafana、ELK、Sentry、Wazuh
- 基礎設施：vCenter、OpenStack、阿里雲、華為雲、Nginx／OpenResty
- 平台元件：MySQL、RabbitMQ、Apollo、MinIO

**用過、玩過**

- Vue 3 + TypeScript：XCMDB 重寫版的前端。
- FastAPI：作品裡獨立出來的 AI 小服務。
- Rust（Tauri 2）、Svelte 5：自己用的剪貼簿 App。
- GCP：Cloud Run 搭 Cloud SQL 部署小專案。
