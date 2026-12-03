2026 年 11 月月報 — andy.lin

本月概覽
    臺大醫 — EDUCore: AP／DB 分機拆包 — 已完成
    TIPO — 690: 雙站建構、正式區資源擴充、twip_finder 改名 — 已完成
    內部工具 — 可觀測性與小應用: EPS log 送 OpenObserve → 內部 n8n 接 MCP → 應用使用量報告 — 已完成
    STD — EPSCore: 換皮＋.NET 10 大版更 — 升版與合併已完成；AI 迭代整合 UI 測試先暫停（很耗 token，仍一直有問題）

一、臺大醫 — EDUCore

    AP／DB 分機部署（投影片以動畫呈現）
        原本
            從打包開始就是一包，拿到廠商主機走標準流程
            包上就帶有 SQL 檔，AP 透過 compose 的 service name 連到 db
        分機之後的主要問題
            ① SQL 等實體檔案要怎麼移到 DB
            ② 怎麼在 AP 執行標準流程，又要能更新到 DB
        直覺做法與為什麼不採用
            多寫一個工具，把 DB 相關的操作改成遠端執行 → 幾乎全部都要重寫
            我們不想新寫工具
        採取的做法：做一個拆包工具，拆成兩個都走標準流程的包
            完整安裝包 → AP 包＋DB 包（SQL 等實體檔案跟著 DB 包）
            兩包各自走原本的標準流程，AP 改連 DB 主機
        狀態：拆包工具已開發完成；正式機實際拆包與分機安裝排在 2027/01/04

二、TIPO — 690

    2-1 雙站：兩機兩站 → 兩機四站
        原本：局本來就有正式機／測試機，有新版本時先更新測試機，再更新正式機
        任務：一機一站改成一機兩站，測試機與正式機上的 web 都複製一份成 exam，最終兩機四站
            exam 與 web 功能完全一樣，只是資源調小
            同一台機器上，有新版本時先更新 exam，再更新 web
        狀態：已完成

    2-2 正式區 STS 資源定義調整
        OpenSearch data：6 個／1Ti → 27 個／3Ti
        citus-worker：3 個／1Ti → 6 個／5Ti，新增的 worker 納入 Rundeck 備份
        Citus 初始化改成每一步都能重複執行，在測試叢集連跑兩次沒有重複註冊節點
        狀態：已完成

    2-3 測試區 twip_finder 改名
        s690-web 曾誤升到 1.3.x，twip_finder 的 migration 不可逆
        降回 1.2.x 前，在 run-test 前手動改名，不寫進腳本
        同時了解局方 GKE 的連線方式
        狀態：已完成

三、內部工具 — 可觀測性與小應用

    這三步是連貫的：先讓 log 進 OpenObserve，再架可以放小應用的地方，最後用小應用把 OpenObserve 的資料做成報告

    3-1 EPS 的 log 送到 OpenObserve
        EPS server 的 Serilog 可透過設定寫入 OpenObserve，輸出目標由 appsettings 決定，程式碼不寫死
        試用站台的 log 會寫到 OpenObserve
        狀態：已完成

    3-2 內部 n8n 升級並接上 MCP
        升級到官方 2.48.5（舊版 1.115.4 受重大安全漏洞影響）
        接上 n8n 官方 MCP，agent 只靠 MCP 就能新建、執行、編輯 flow
        之後的小應用都可以透過 MCP 簡單放上 n8n
        狀態：已完成

    3-3 應用使用量報告
        資料流：OpenObserve → lt-app-usage-analyzer → n8n
        lt-app-usage-analyzer：從 OpenObserve 撈出各應用的資料，交給 n8n，只輸出純資料（測試覆蓋率強制 100%）
        n8n 負責排程、雜訊排除與輸出：每天產生報告頁並送到 Itsaplan
        已上線 6 個應用
        狀態：已完成

四、STD — EPSCore: 換皮＋.NET 10 大版更

    背景
        換皮分支與 .NET 10 升版分支各自完成，要合成一次大版更
        原本的 UI test 只驗了 layout，沒有驗商業邏輯

    4-1 .NET 8 升 .NET 10、兩分支合併與回歸
        升版與合併已完成，新舊站一致性回歸 200/200（月報不細說升版過程）
        狀態：已完成

    4-2 讓 AI 迭代整合 UI 測試
        做法：以 QC 大測文件為依據，讓 AI 迭代產出可重複執行的 UI 測試
        迭代順序：EPS STD → EPS Getac → EDU STD
        發現很耗 token，但還是一直有問題 → 先止住
        狀態：暫停

總結
    臺大醫 EDUCore — 不新寫遠端執行工具，拆成 AP／DB 兩包各走標準流程；拆包工具已完成，正式機實際拆包排在 2027/01/04
    TIPO 690 — 雙站建構、正式區資源擴充、twip_finder 改名皆已完成
    內部工具 — EPS log 進 OpenObserve、n8n 接 MCP、使用量報告每日產出，皆已完成
    STD EPSCore — .NET 10 升版與兩分支合併已完成，新舊站回歸 200/200；AI 迭代整合 UI 測試（STD → Getac → EDU）耗 token 且仍有問題，先暫停
