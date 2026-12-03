2026 年 11 月月報 — andy.lin

本月概覽
    STD — EPSCore: 換皮＋.NET 10 大版更 — 進行中（升版已完成；合併後的整合測試由 AI 迭代，目前停在收斂不完）
    客戶專案 — 遠東新、臺大醫、乾瞻、日月光 — 已完成（臺大醫正式機實際拆包排在 2027/01/04）
    TIPO — 690: 雙站建構、正式區資源擴充、twip_finder 改名、全文頁數上限、loc 資料遺失 — 已完成
    內部 — 可觀測性與小應用: EPS log 送 OpenObserve → 內部 n8n 接 MCP → 應用使用量報告 — 已完成

一、STD — EPSCore: 換皮＋.NET 10 大版更

    背景
        換皮分支與 .NET 10 升版分支各自完成，要合成一次大版更
        原本的 UI test 只驗了 layout，沒有驗商業邏輯

    1-1 .NET 8 升 .NET 10
        SDK 10.0.403、net10.0、EF Core 10.0.14
        依「不得引入 compiler warning」逐項消除升版後的新警告
        實測問題
            C# 14 下陣列 Contains 在 LINQ to SQL 執行失敗
                先固定 LangVersion 13 止血，再把 61 處改成明確呼叫 Enumerable.Contains，回到 C# 14
                加上 IL 掃描測試，防止再寫出同樣的呼叫
            static web assets 預先壓縮造成 MIME 錯誤，且覆蓋檔案後仍回傳舊的 .gz → 關閉
        狀態：已完成

    1-2 兩分支合併與整合測試
        合併後修正 UI 問題（會議圖示對話框未關閉、新增專利後標題變色）
        .NET 10 繁中時間格式出現「上午／下午」
            語系只屬呈現，不應覆寫底層行為 → 移除 zh-Hant 覆寫
        建立可重建的測試環境工具 eps-env：只負責新舊兩站（baseline／candidate）並行
        新舊站一致性回歸測試：同日三輪 200 案全部通過
            每次執行都重產當天的 golden，只跟當天比對
            回歸測試獨立成 tests/client-regression-test
        狀態：已完成

    1-3 讓 AI 迭代整合 UI 測試
        做法：以 QC 大測文件為依據，由 AI 迭代產出可重複執行的 UI 測試，並擴大到客製版（先只做 Getac）
        目前停在收斂不完
        狀態：進行中

二、客戶專案

    遠東新 — EPSCore
        人資串接客製化
            每天透過人資 API 更新部門與人員資料
            補上 CLI 整合測試、日誌、fake API、錯誤收集與 CI
            部門資料錯就中止整個流程；人員資料錯只跳過該筆
            QC 驗測後發 1.0.3，回報的兩個問題已修正
        正式機裝機（Rev.8.2610.4）
            完成標準裝機，處理 DNS、憑證、人資 API 連線、JWT 與 HTTPS
            get-users 回 500：一次帶約 2200 個工號，超過 SQL Server 2100 個參數的上限 → 改為每批 500 人
        狀態：已完成

    臺大醫 — EDUCore
        AP／DB 分機部署
            問題
                規格書要求 AP 與 DB 裝在不同主機，目前兩者在同一台 VM
                現有的安裝包預設 AP 與 DB 在同一台，DB 相關的工具（SQL 等）都在本機執行
            直覺做法與為什麼不採用
                多寫一個工具，把 DB 相關的操作搬到 remote 執行
                評估後這樣幾乎全部都要重寫
            採取的做法：直接拆成兩包
                把完整安裝包拆成 AP 包與 DB 包
                兩包都走標準裝機流程，只是各自只起自己的服務
                理由：沿用既有的標準裝機流程與工具，不必改寫成遠端執行
            交付：拆包工具 eps-ap-db-splitter
                白名單驗證：白名單不從完整包自動產生，避免拆包邏輯自己認證自己
                產出 HTML 報告、掃描殘留名稱
                用臺大測試包 8.2610.4 實際拆包並安裝，DB restore 成功
            狀態：拆包工具已開發完成；正式機實際拆包與分機安裝排在 2027/01/04
        人資 API 外部連線
            打包工具新增 LB 路由，人資 API 經 443 對外
            狀態：已完成（待院方客戶端程式完成後驗證）

        可以帶到的一點
            要把同機部署改成分機時，可以先把安裝包拆開，讓每台都走原本的標準流程，不必把工具改成遠端執行

    乾瞻 — ECS Ten
        資料轉置工具（API 轉入已結案舊案）
            Ten 沒有對應的轉置工具
            新增 7 支匯入 API，放在各既有模組下；原則是「怎麼填就怎麼進，只擋 ECS 不接受的資料」
            範本的缺漏由轉置程式處理，API 只專注處理資料
            用乾瞻真實資料驗證：相對人 394 筆、合約 575 筆
        狀態：已完成

    日月光 — EPSCore
        Mac SSO 登入排查
            Edge 預設不帶 TGT，請客戶設定 AuthServerAllowlist 後 SSO 成功
            實驗讓 Mac 加入 AD 網域，登入時自動取得 TGT（ticket viewer 取得的 TGT 是短期的）
        狀態：已完成

三、TIPO — 690

    3-1 雙站並行建構調整（內部 RKE2／正式區 GKE／測試區 GKE）
        背景：從單站 s690-web（1.2.x）擴成兩站，加上 s690-exam（1.3.x）
        接手 pve88-ops、s690-gke、twip-all_k8s-submodule 三包
        決策
            兩站同網域，以 path 區分
            共用服務留在 s690-web；exam 產出的東西不可導向非 exam
            不申請 web-pool 擴充：exam 尖峰時變慢或被驅逐重啟可接受
        完成一包兩站發版，在內部測試 GKE 跑完整建構，並補上執行手冊
        狀態：已完成

    3-2 正式區 STS 資源定義調整
        OpenSearch data：6 個／1Ti → 27 個／3Ti
        citus-worker：3 個／1Ti → 6 個／5Ti，新增的 worker 納入 Rundeck 備份
        Citus 初始化改成每一步都能重複執行，在測試叢集連跑兩次沒有重複註冊節點
        狀態：已完成

    3-3 測試區 twip_finder 改名
        s690-web 曾誤升到 1.3.x，twip_finder 的 migration 不可逆
        降回 1.2.x 前，在 run-test 前手動改名，不寫進腳本
        同時了解局方 GKE 的連線方式
        狀態：已完成

    3-4 patent-image-api 全文頁數上限
        背景：大檔資轉失敗（約 921.8MB、36,289 張 TIF）
        全量統計台灣全文的頁數與檔案大小分佈，P99 頁數為 288（Twa）／427（Twa2），最大 2,373 頁
        超過上限 N（預設 500）就在讀取圖檔前回 403，不採「只組裝到第 N 頁」
        狀態：已完成

    3-5 data-importer loc 父層資料遺失
        原因：批次游標遇到 ORDER BY 欄位為 NULL 時，資料被過濾掉
        資料約 6,000 筆 → 改為一次撈取全部
        已部署到 cluster 並重跑，驗證後不再遺失
        狀態：已完成

四、內部 — 可觀測性與小應用

    這三步是連貫的：先讓 log 進 OpenObserve，再架可以放小應用的地方，最後用小應用把 OpenObserve 的資料做成報告

    4-1 EPS 的 log 送到 OpenObserve
        EPS server 的 Serilog 可透過設定寫入 OpenObserve，輸出目標由 appsettings 決定，程式碼不寫死
        試用站台的 log 會寫到 OpenObserve
        狀態：已完成

    4-2 內部 n8n 升級並接上 MCP
        升級到官方 2.48.5（舊版 1.115.4 受重大安全漏洞影響）
        接上 n8n 官方 MCP，agent 只靠 MCP 就能新建、執行、編輯 flow
        之後的小應用都可以透過 MCP 簡單放上 n8n
        狀態：已完成

    4-3 應用使用量報告
        資料流：OpenObserve → lt-app-usage-analyzer → n8n
        lt-app-usage-analyzer：從 OpenObserve 撈出各應用的資料，交給 n8n，只輸出純資料（測試覆蓋率強制 100%）
        n8n 負責排程、雜訊排除與輸出：每天產生報告頁並送到 Itsaplan
        已上線 6 個應用
        狀態：已完成

    可以帶到的一點
        分析服務只管取資料、輸出純資料；排程、排除條件與呈現放在 n8n，調整報告不用改分析服務

總結
    STD EPSCore — .NET 10 升版與兩分支合併已完成，新舊站回歸 200/200；AI 迭代整合 UI 測試進行中，目前停在收斂不完
    遠東新 EPSCore — 人資串接 1.0.3 與正式機裝機已完成
    臺大醫 EDUCore — 不把工具改成遠端執行，改為拆成 AP／DB 兩包各走標準裝機；拆包工具已完成，正式機實際拆包排在 2027/01/04；人資 API 已對外
    乾瞻 ECS Ten — 7 支匯入 API 與轉置工具已完成，真實資料驗證通過
    日月光 EPSCore — Edge 設定 AuthServerAllowlist 後 Mac SSO 成功
    TIPO 690 — 雙站建構、正式區資源擴充、twip_finder 改名、全文頁數上限、loc 修正皆已完成
    內部 — EPS log 進 OpenObserve、n8n 接 MCP、使用量報告每日產出，皆已完成
