一、EPSCore 通用
1. EPS-1000148 換皮與 .NET 10 大版更合併（17.5h）：合併兩條分支並修正 UI 問題。建了可重建的測試環境工具 eps-env，新舊站一致性回歸測試跑了三輪，都是 200/200。另外規劃以 QC 大測文件讓 AI 迭代產生 UI 測試，以及擴大驗證到 Getac 客製版
2. EPS-1000068 .NET 8 升 .NET 10（6h）：升級 SDK、net10.0 與 EF Core 10，處理警告與實測問題（LINQ、static web assets），並加上 IL 掃描測試

三、客戶專案
10. EPS-178425 遠東新人資串接客製化（12h）：CLI 整合測試、日誌、fake API、錯誤收集與 CI，驗測 1.0.3
11. EPS-1000384 遠東新正式機裝機（4h）：標準裝機，處理 DNS、憑證、人資 API 連線、JWT 與 HTTPS
13. EPS-177760 臺大分機部署（7.5h）：實作 AP／DB 拆包工具 eps-ap-db-splitter，包含白名單驗證、HTML 報告與殘留名稱掃描，並用臺大測試包實拆實裝
14. EPS-1000002 臺大人資 API 外部連線（1h）
15. ECSTEN-1000048 乾瞻 Ten 資料轉置工具（7h）：開發 API 與轉置工具，用真實資料全面驗證
18. EPS-1000000 日月光 Mac SSO 登入排查、Mac 加入 AD 實驗（3h）

四、TIPO（690）
27. TIPO-1000813 接手 690 k8s 部署（15.2h）：pve88-ops、s690-gke、submodule 三包；做到一包兩站發版、web-exam 隔離，在內部測試 GKE 跑完整建構，並補上執行手冊
28. TIPO-1000819 正式區 OpenSearch 與 Citus 擴到全期規格，納入 Rundeck 備份（2h）
29. TIPO-1001152 測試區 twip_finder 改名，同時了解局方 GKE 連線方式（1h）
30. TIPO-1000232 patent-image-api 全文頁數上限：統計頁數分佈，超過上限回 403（2.25h）
31. TIPO-1000033 修正 data-importer loc 父層資料遺失並部署（3h）

五、內部工具／流程優化
5. EPS-1000157／1000299 Serilog 寫入 OpenObserve、stack 內建 OpenObserve（0.5h）
6. EPS-1000216 試用站台更新到含 OpenObserve 的版本（8.5h）： 主要說明試用站台的 log 會寫到 openobserve 即可
7.  OTHER-1000208 公司應用使用量報告（13.5h）：建 lt-app-usage-analyzer 分析服務（強制 100% 測試覆蓋率）＋ n8n 每日報告流程，報告送到 Itsaplan
8.  EPS-1000266 內部 n8n 升到 2.48.5，接上 MCP 讓 agent 自行操作 flow（2h）
