---
theme: unicorn
title: 2026 年 11 月月報
author: andy.lin
info: |
  innovue 月報 — 2026 年 11 月
colorSchema: light
layout: cover
transition: slide-left
mdc: true
fonts:
  sans: Noto Sans TC
defaults:
  layout: default
---

# 2026 年 11 月月報

<div class="pt-4 text-lg">andy.lin</div>

---

# 本月概覽

| 範圍 | 項目 | 狀態 |
|---|---|---|
| STD — EPSCore | .NET 8 升 .NET 10 | <span class="text-teal-600">已完成</span> |
| STD — EPSCore | 換皮與升版兩分支合併、新舊站回歸 | <span class="text-teal-600">已完成</span> |
| STD — EPSCore | 讓 AI 迭代整合 UI 測試 | <span class="text-amber-600">進行中（收斂不完）</span> |
| 客戶專案 | 遠東新、臺大醫、乾瞻、日月光 | <span class="text-teal-600">已完成</span> |
| TIPO — 690 | 雙站建構、正式區資源、twip_finder、全文頁數上限、loc | <span class="text-teal-600">已完成</span> |
| 內部 | EPS log 送 OpenObserve、n8n 接 MCP、應用使用量報告 | <span class="text-teal-600">已完成</span> |

<div class="mt-4 text-sm opacity-70">臺大醫：拆包工具已完成，正式機實際拆包排在 2027/01/04</div>

---
layout: new-section
sectionImage: /section-illustration.svg
---

# 一、EPSCore 換皮＋.NET 10 大版更

升版、合併回歸、AI 迭代 UI 測試

---

# 大版更的三個步驟

<div class="text-sm opacity-70 mb-4">換皮分支與 .NET 10 升版分支各自完成，要合成一次大版更；原本的 UI test 只驗了 layout，沒有驗商業邏輯</div>

<div class="grid grid-cols-3 gap-4">

<div v-click class="p-4 border-t-4 border-teal-500 bg-teal-400/5 rounded">

**1. .NET 8 升 .NET 10**

SDK、net10.0、EF Core 10

<span class="text-teal-600 text-sm">已完成</span>

</div>

<div v-click class="p-4 border-t-4 border-teal-500 bg-teal-400/5 rounded">

**2. 兩分支合併與回歸**

新舊站一致性回歸 200/200

<span class="text-teal-600 text-sm">已完成</span>

</div>

<div v-click class="p-4 border-t-4 border-amber-500 bg-amber-400/5 rounded">

**3. AI 迭代整合 UI 測試**

補上商業邏輯的驗證

<span class="text-amber-600 text-sm">進行中</span>

</div>

</div>

<div class="mt-6 text-xs opacity-50">EPS-1000068、EPS-1000148</div>

---

# .NET 10 升版：實測遇到的兩個問題

<div class="text-sm opacity-70 mb-4">依「不得引入 compiler warning」逐項消除升版後的新警告；以下兩個是站台實測才發現的</div>

<div v-click class="p-4 border-l-4 border-red-500 bg-red-400/5">

**C# 14 下，陣列 Contains 在 LINQ to SQL 執行失敗**

先固定 LangVersion 13 止血 → 再把 61 處改成明確呼叫 `Enumerable.Contains`，回到 C# 14<br>
加上 IL 掃描測試，防止再寫出同樣的呼叫

</div>

<div v-click class="mt-4 p-4 border-l-4 border-red-500 bg-red-400/5">

**static web assets 預先壓縮造成 MIME 錯誤**

覆蓋檔案後仍回傳舊的 `.gz` → 關閉預先壓縮

</div>

<div v-click class="mt-4 p-3 bg-gray-500/10 rounded text-sm">

狀態：<span class="text-teal-600">已完成</span>，後續整合併入大版更

</div>

---

# 兩分支合併與新舊站回歸

<div class="grid grid-cols-2 gap-6">

<div>

<v-clicks>

- 合併後修正 UI 問題
  - 會議圖示對話框未關閉
  - 新增專利後標題變色
- .NET 10 繁中時間格式出現「上午／下午」
  - 語系只屬呈現，不應覆寫底層行為
  - → 移除 zh-Hant 覆寫

</v-clicks>

</div>

<div v-click class="p-5 border-l-4 border-teal-500 bg-teal-400/5 rounded">

**新舊站一致性回歸測試**

<div class="text-4xl font-bold text-teal-600 my-3">200 / 200</div>

同日三輪全部通過

<div class="text-sm opacity-70 mt-2">每次執行都重產當天的 golden，只跟當天比對<br>回歸測試已獨立成專案</div>

</div>

</div>

---

# 讓 AI 迭代整合 UI 測試

<div class="p-4 bg-gray-500/10 rounded">

**做法** — 以 QC 大測文件為依據，由 AI 迭代產出可重複執行的 UI 測試<br>
範圍擴大到客製版，先只做 Getac

</div>

<div v-click class="mt-5 p-4 border-l-4 border-amber-500 bg-amber-400/5">

**目前停在收斂不完**

</div>

<div v-click class="mt-5 text-sm">

狀態：<span class="text-amber-600">進行中</span>

</div>

---
layout: new-section
sectionImage: /section-illustration.svg
---

# 二、客戶專案

遠東新、臺大醫、乾瞻、日月光

---

# 遠東新 — EPSCore

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-gray-500/10 rounded">

**人資串接客製化**

<v-clicks>

- 每天透過人資 API 更新部門與人員資料
- 補上 CLI 整合測試、日誌、fake API、錯誤收集與 CI
- 部門資料錯 → 中止整個流程<br>人員資料錯 → 只跳過該筆
- QC 驗測後發 1.0.3，回報的兩個問題已修正

</v-clicks>

</div>

<div class="p-4 bg-gray-500/10 rounded">

**正式機裝機（Rev.8.2610.4）**

<v-clicks>

- 完成標準裝機
- 處理 DNS、憑證、人資 API 連線、JWT 與 HTTPS
- get-users 回 500：一次帶約 2200 個工號，超過 SQL Server 2100 個參數的上限<br>→ 改為每批 500 人

</v-clicks>

</div>

</div>

<div class="mt-4 text-sm">狀態：<span class="text-teal-600">已完成</span> <span class="ml-4 text-xs opacity-50">EPS-178425、EPS-1000384</span></div>

---

# 臺大醫 — AP／DB 分機部署：為什麼不改成遠端執行

<div class="p-4 bg-gray-500/10 rounded">

**問題** — 規格書要求 AP 與 DB 裝在不同主機，目前兩者在同一台 VM<br>
現有安裝包預設 AP 與 DB 在同一台，SQL 等 DB 工具都在本機執行

</div>

<div v-click class="mt-4 p-4 border-l-4 border-red-500 bg-red-400/5">

**直覺做法：多寫一個工具，把 DB 操作搬到 remote 執行**

評估後，這樣幾乎全部都要重寫

</div>

<div v-click class="mt-4 p-4 border-l-4 border-teal-500 bg-teal-400/5">

**採取的做法：直接拆成 AP、DB 兩包**

兩包都走標準裝機流程，只是各自只起自己的服務<br>
沿用既有的標準裝機流程與工具，不必改寫成遠端執行

</div>

---

# 臺大醫 — 拆包工具與人資 API

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-gray-500/10 rounded">

**拆包工具 eps-ap-db-splitter**

<v-clicks>

- 完整安裝包 → AP 包＋DB 包
- 白名單驗證：白名單不從完整包自動產生，避免拆包邏輯自己認證自己
- 產出 HTML 報告、掃描殘留名稱
- 用臺大測試包 8.2610.4 實際拆包並安裝，DB restore 成功

</v-clicks>

<div class="mt-3 text-sm">拆包工具：<span class="text-teal-600">已完成</span><br>正式機實際拆包：排在 2027/01/04</div>

</div>

<div class="p-4 bg-gray-500/10 rounded">

**人資 API 外部連線**

- 打包工具新增 LB 路由，人資 API 經 443 對外

<div class="mt-3 text-sm">狀態：<span class="text-teal-600">已完成</span>（待院方客戶端程式完成後驗證）</div>

</div>

</div>

<div v-click class="mt-4 p-3 border-l-4 border-teal-500 bg-teal-400/5 text-sm">

**可以帶到的一點** — 同機改分機時，可以先拆安裝包，讓每台都走原本的標準流程，不必把工具改成遠端執行

</div>

<div class="mt-2 text-xs opacity-50">EPS-177760、EPS-1000002</div>

---

# 乾瞻 — ECS Ten／日月光 — EPSCore

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-gray-500/10 rounded">

**乾瞻：資料轉置工具（API 轉入已結案舊案）**

<v-clicks>

- Ten 沒有對應的轉置工具
- 新增 7 支匯入 API，放在各既有模組下
- 原則：怎麼填就怎麼進，只擋 ECS 不接受的資料
- 範本的缺漏由轉置程式處理，API 只專注處理資料
- 用乾瞻真實資料驗證：相對人 394 筆、合約 575 筆

</v-clicks>

<div class="mt-3 text-sm">狀態：<span class="text-teal-600">已完成</span></div>

</div>

<div class="p-4 bg-gray-500/10 rounded">

**日月光：Mac SSO 登入排查**

<v-clicks>

- Edge 預設不帶 TGT → 請客戶設定 `AuthServerAllowlist` 後 SSO 成功
- 實驗讓 Mac 加入 AD 網域，登入時自動取得 TGT（ticket viewer 取得的 TGT 是短期的）

</v-clicks>

<div class="mt-3 text-sm">狀態：<span class="text-teal-600">已完成</span></div>

</div>

</div>

<div class="mt-3 text-xs opacity-50">ECSTEN-1000048、EPS-1000000</div>

---
layout: new-section
sectionImage: /section-illustration.svg
---

# 三、TIPO — 690

雙站建構、正式區資源、twip_finder、全文頁數上限、loc

---

# 690 雙站並行建構調整

<div class="text-sm opacity-70 mb-3">內部 RKE2／正式區 GKE／測試區 GKE；從單站 s690-web（1.2.x）擴成兩站，加上 s690-exam（1.3.x）</div>

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-gray-500/10 rounded">

**做了什麼**

- 接手 pve88-ops、s690-gke、twip-all_k8s-submodule 三包
- 完成一包兩站發版
- 在內部測試 GKE 跑完整建構
- 補上執行手冊

</div>

<div class="p-4 border-l-4 border-teal-500 bg-teal-400/5 rounded">

**決策**

<v-clicks>

- 兩站同網域，以 path 區分
- 共用服務留在 s690-web；exam 產出的東西不可導向非 exam
- 不申請 web-pool 擴充：exam 尖峰時變慢或被驅逐重啟可接受

</v-clicks>

</div>

</div>

<div class="mt-4 text-sm">狀態：<span class="text-teal-600">已完成</span> <span class="ml-4 text-xs opacity-50">TIPO-1000813</span></div>

---

# 正式區資源擴充／測試區 twip_finder 改名

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-gray-500/10 rounded">

**正式區 STS 資源定義調整**

| | 調整前 | 調整後 |
|---|---|---|
| OpenSearch data | 6 個／1Ti | 27 個／3Ti |
| citus-worker | 3 個／1Ti | 6 個／5Ti |

<div class="text-sm mt-2">

- 新增的 worker 納入 Rundeck 備份
- Citus 初始化改成每一步都能重複執行，測試叢集連跑兩次沒有重複註冊節點

</div>

<div class="mt-2 text-sm">狀態：<span class="text-teal-600">已完成</span></div>

</div>

<div class="p-4 bg-gray-500/10 rounded">

**測試區 twip_finder 改名**

<div class="text-sm">

- s690-web 曾誤升到 1.3.x，twip_finder 的 migration 不可逆
- 降回 1.2.x 前，在 run-test 前手動改名，不寫進腳本
- 同時了解局方 GKE 的連線方式

</div>

<div class="mt-2 text-sm">狀態：<span class="text-teal-600">已完成</span></div>

</div>

</div>

<div class="mt-3 text-xs opacity-50">TIPO-1000819、TIPO-1001152</div>

---

# patent-image-api 全文頁數上限／data-importer loc

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-gray-500/10 rounded">

**全文頁數上限**

<div class="text-sm">

<v-clicks>

- 背景：大檔資轉失敗（約 921.8MB、36,289 張 TIF）
- 全量統計台灣全文的頁數與檔案大小分佈<br>P99 頁數 288（Twa）／427（Twa2），最大 2,373 頁
- 超過上限 N（預設 500）→ 在讀取圖檔前回 403<br>不採「只組裝到第 N 頁」

</v-clicks>

</div>

<div class="mt-2 text-sm">狀態：<span class="text-teal-600">已完成</span></div>

</div>

<div class="p-4 bg-gray-500/10 rounded">

**data-importer loc 父層資料遺失**

<div class="text-sm">

<v-clicks>

- 原因：批次游標遇到 ORDER BY 欄位為 NULL 時，資料被過濾掉
- 資料約 6,000 筆 → 改為一次撈取全部
- 已部署到 cluster 並重跑，驗證後不再遺失

</v-clicks>

</div>

<div class="mt-2 text-sm">狀態：<span class="text-teal-600">已完成</span></div>

</div>

</div>

<div class="mt-3 text-xs opacity-50">TIPO-1000232、TIPO-1000033</div>

---
layout: new-section
sectionImage: /section-illustration.svg
---

# 四、內部：可觀測性與小應用

log 進 OpenObserve → n8n 接 MCP → 應用使用量報告

---

# 從 log 進 OpenObserve 到使用量報告的三步

<div class="grid grid-cols-3 gap-4">

<div v-click class="p-4 border-t-4 border-teal-500 bg-teal-400/5 rounded">

**1. EPS 的 log 送到 OpenObserve**

<div class="text-sm">

- EPS server 的 Serilog 可透過設定寫入 OpenObserve
- 輸出目標由 appsettings 決定，程式碼不寫死
- 試用站台的 log 會寫到 OpenObserve

</div>

</div>

<div v-click class="p-4 border-t-4 border-teal-500 bg-teal-400/5 rounded">

**2. 內部 n8n 升級並接上 MCP**

<div class="text-sm">

- 升級到官方 2.48.5（舊版 1.115.4 受重大安全漏洞影響）
- agent 只靠 MCP 就能新建、執行、編輯 flow
- 之後的小應用都可以透過 MCP 簡單放上 n8n

</div>

</div>

<div v-click class="p-4 border-t-4 border-teal-500 bg-teal-400/5 rounded">

**3. 應用使用量報告**

<div class="text-sm">

- 用前兩步做出的第一個小應用
- 從 OpenObserve 撈資料，由 n8n 每天產出報告

</div>

</div>

</div>

<div class="mt-5 text-sm">狀態：<span class="text-teal-600">皆已完成</span> <span class="ml-4 text-xs opacity-50">EPS-1000157、EPS-1000216、EPS-1000266、OTHER-1000208</span></div>

---

# 應用使用量報告

<div class="text-sm opacity-70 mb-4">資料流：OpenObserve → lt-app-usage-analyzer → n8n → 報告頁、Itsaplan</div>

<div class="grid grid-cols-2 gap-6">

<div v-click class="p-4 bg-gray-500/10 rounded">

**lt-app-usage-analyzer**

- 從 OpenObserve 撈出各應用的資料，交給 n8n
- 只輸出純資料
- 測試覆蓋率強制 100%

</div>

<div v-click class="p-4 bg-gray-500/10 rounded">

**n8n**

- 排程、雜訊排除與輸出
- 每天產生報告頁並送到 Itsaplan
- 已上線 6 個應用

</div>

</div>

<div v-click class="mt-5 p-3 border-l-4 border-teal-500 bg-teal-400/5 text-sm">

**可以帶到的一點** — 分析服務只管取資料、輸出純資料；排程、排除條件與呈現放在 n8n，調整報告不用改分析服務

</div>

---

# 總結

<div class="text-sm">

| 範圍 | 本月 |
|---|---|
| STD EPSCore | .NET 10 升版與兩分支合併<span class="text-teal-600">已完成</span>，新舊站回歸 200/200；AI 迭代整合 UI 測試<span class="text-amber-600">進行中</span>，停在收斂不完 |
| 遠東新 EPSCore | 人資串接 1.0.3 與正式機裝機<span class="text-teal-600">已完成</span> |
| 臺大醫 EDUCore | 拆成 AP／DB 兩包各走標準裝機；拆包工具<span class="text-teal-600">已完成</span>，正式機實際拆包排在 2027/01/04；人資 API 已對外 |
| 乾瞻 ECS Ten | 7 支匯入 API 與轉置工具<span class="text-teal-600">已完成</span>，真實資料驗證通過 |
| 日月光 EPSCore | Edge 設定 AuthServerAllowlist 後 Mac SSO 成功 |
| TIPO 690 | 雙站建構、正式區資源擴充、twip_finder 改名、全文頁數上限、loc 修正<span class="text-teal-600">皆已完成</span> |
| 內部 | EPS log 進 OpenObserve、n8n 接 MCP、使用量報告每日產出，<span class="text-teal-600">皆已完成</span> |

</div>

---

# 參考資料

<div class="text-xs leading-5">

- [EPS-1000068 \[EPSCore\] 升級 .NET 8 至 .NET 10](https://plan.in.twpat.com/eps/issue/EPS-1000068)
- [EPS-1000148 \[EPSCore\] 換皮與 .NET 10 升版大版更：合併兩分支並整合測試](https://plan.in.twpat.com/eps/issue/EPS-1000148)
- [EPS-178425 \[遠東新_EPS\]\[Core\]:FENC.T 260911C.1 服務需求單(人資串接客製化)](https://plan.in.twpat.com/eps/issue/EPS-178425)
- [EPS-1000384 \[遠東新_EPS\]\[Core\]:10:00 正式機裝機(Rev.8.2610.4)](https://plan.in.twpat.com/eps/issue/EPS-1000384)
- [EPS-177760 \[臺大醫院_EDU\]\[Core\]:10:00 正式機AP及DB分機部署調整](https://plan.in.twpat.com/eps/issue/EPS-177760)
- [EPS-1000002 \[臺大醫院_EDU\]\[Core\]: 人資 API 外部連線設定與調整](https://plan.in.twpat.com/eps/issue/EPS-1000002)
- [ECSTEN-1000048 \[乾瞻_ECS\]\[Ten\]:開發資料轉置工具（API 轉入已結案舊案）](https://plan.in.twpat.com/ecs/issue/ECSTEN-1000048)
- [EPS-1000000 \[日月光_EPS\]\[Core\] 10 \:00 MAC 環境設定線上會議](https://plan.in.twpat.com/eps/issue/EPS-1000000)
- [TIPO-1000813 內部站台 RKE2、正式區站台 GKE、測試區站台 GKE 相互配合建構調整](https://plan.in.twpat.com/tipo/issue/TIPO-1000813)
- [TIPO-1000819 調整正式區 STS 資源定義，配合 TIPO-1000813 一起更新建構包](https://plan.in.twpat.com/tipo/issue/TIPO-1000819)
- [TIPO-1001152 追蹤測試區 run-test 前手動改名 twip_finder（s690-web 降回 1.2.x）](https://plan.in.twpat.com/tipo/issue/TIPO-1001152)
- [TIPO-1000232 patent-image-api：全文頁數上限 N 調查與超限處理](https://plan.in.twpat.com/tipo/issue/TIPO-1000232)
- [TIPO-1000033 修正 data-importer loc](https://plan.in.twpat.com/tipo/issue/TIPO-1000033)
- [EPS-1000157 \[STD_EPS\]\[Core\]:EPS server 的 Serilog 可透過設定寫入 OpenObserve](https://plan.in.twpat.com/eps/issue/EPS-1000157)
- [EPS-1000216 EPS 試用站台更新至含 OpenObserve 的版本](https://plan.in.twpat.com/eps/issue/EPS-1000216)
- [EPS-1000266 內部 n8n 升級至官方 2.48.5 並讓 agent 透過 MCP 操作 flow](https://plan.in.twpat.com/eps/issue/EPS-1000266)
- [OTHER-1000208 公司應用使用量報告：lt-app-usage-analyzer 分析服務與 n8n 報告流程](https://plan.in.twpat.com/platform/issue/OTHER-1000208)

</div>
