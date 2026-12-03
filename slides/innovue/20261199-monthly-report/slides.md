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
| 臺大醫 — EDUCore | AP／DB 分機拆包 | <span class="text-teal-600">已完成</span> |
| TIPO — 690 | 雙站建構、正式區資源、twip_finder | <span class="text-teal-600">已完成</span> |
| 內部工具 | EPS log 送 OpenObserve、n8n 接 MCP、應用使用量報告 | <span class="text-teal-600">已完成</span> |
| STD — EPSCore | .NET 10 升版、換皮與升版兩分支合併 | <span class="text-teal-600">已完成</span> |
| STD — EPSCore | 讓 AI 迭代整合 UI 測試 | <span class="text-amber-600">先暫停（耗 token 仍有問題）</span> |

---
layout: new-section
sectionImage: /section-illustration.svg
---

# 一、臺大醫 — EDUCore

AP／DB 分機部署

---
clicks: 5
transition: fade
---

# 臺大醫 — AP／DB 分機：為什麼做拆包工具

<SplitDeploy :frame="$clicks" />

---
layout: new-section
sectionImage: /section-illustration.svg
---

# 二、TIPO — 690

雙站建構、正式區資源、twip_finder

---

# 690 雙站：兩機兩站 → 兩機四站

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

<div class="text-sm font-bold opacity-60 mb-2">原本：局本來就有測試機／正式機，一機一站</div>

<div class="p-4 rounded border-2 border-gray-300 bg-gray-500/5">

<div class="font-bold mb-2">測試機</div>
<div class="px-3 py-2 rounded bg-white border border-gray-400 text-center">web</div>

</div>

<div class="text-center text-sm opacity-60 my-2">↓ 有新版本先更新測試機，再更新正式機</div>

<div class="p-4 rounded border-2 border-gray-300 bg-gray-500/5">

<div class="font-bold mb-2">正式機</div>
<div class="px-3 py-2 rounded bg-white border border-gray-400 text-center">web</div>

</div>

</div>

<div v-click>

<div class="text-sm font-bold opacity-60 mb-2">這次任務：每台機器的 web 都複製一份成 exam，一機兩站</div>

<div class="p-4 rounded border-2 border-teal-500 bg-teal-400/5">

<div class="font-bold mb-2">測試機</div>
<div class="grid grid-cols-2 gap-3">
<div class="px-3 py-2 rounded bg-white border border-gray-400 text-center">web</div>
<div class="px-3 py-2 rounded bg-white border-2 border-teal-500 text-center font-bold text-teal-700">exam</div>
</div>

</div>

<div class="text-center text-sm opacity-60 my-2">↓ 一樣先測試機、再正式機</div>

<div class="p-4 rounded border-2 border-teal-500 bg-teal-400/5">

<div class="font-bold mb-2">正式機</div>
<div class="grid grid-cols-2 gap-3">
<div class="px-3 py-2 rounded bg-white border border-gray-400 text-center">web</div>
<div class="px-3 py-2 rounded bg-white border-2 border-teal-500 text-center font-bold text-teal-700">exam</div>
</div>

</div>

</div>

</div>

<div v-click class="mt-4 px-4 py-2 border-l-4 border-teal-500 bg-teal-400/5 text-sm">

exam 與 web **功能完全一樣**，只是**資源調小**；同一台機器上，有新版本時**先更新 exam**，再更新 web

</div>

<div class="mt-2 text-sm">狀態：<span class="text-teal-600">已完成</span> <span class="ml-4 text-xs opacity-50">TIPO-1000813</span></div>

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
layout: new-section
sectionImage: /section-illustration.svg
---

# 三、內部工具：可觀測性與小應用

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

---
layout: new-section
sectionImage: /section-illustration.svg
---

# 四、EPSCore 換皮＋.NET 10 大版更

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

<span class="text-amber-600 text-sm">先暫停</span>

</div>

</div>

<div class="mt-6 text-xs opacity-50">EPS-1000068、EPS-1000148</div>

---

# 讓 AI 迭代整合 UI 測試：先止住

<div class="text-sm opacity-70 mb-6">以 QC 大測文件為依據，讓 AI 迭代產出可重複執行的 UI 測試，從標準版一路擴到客製版與 EDU</div>

<div class="flex items-center justify-center gap-4">

<div v-click="1" class="w-44 p-4 text-center border-2 border-teal-500 bg-teal-400/5 rounded">

**EPS STD**

</div>

<div v-click="2" class="text-2xl opacity-60">→</div>

<div v-click="2" class="w-44 p-4 text-center border-2 border-teal-500 bg-teal-400/5 rounded">

**EPS Getac**

</div>

<div v-click="3" class="text-2xl opacity-60">→</div>

<div v-click="3" class="w-44 p-4 text-center border-2 border-teal-500 bg-teal-400/5 rounded">

**EDU STD**

</div>

</div>

<div v-click="4" class="mt-8 p-4 border-l-4 border-red-500 bg-red-400/5">

**發現很耗 token，但還是一直有問題**

</div>

<div v-click="5" class="mt-4 p-4 border-l-4 border-amber-500 bg-amber-400/5">

**→ 先止住**　狀態：<span class="text-amber-600">暫停</span>

</div>

---

# 總結

<div class="text-sm">

| 範圍 | 本月 |
|---|---|
| 臺大醫 EDUCore | 不新寫遠端執行工具，拆成 AP／DB 兩包各走標準流程；拆包工具<span class="text-teal-600">已完成</span>，正式機實際拆包排在 2027/01/04 |
| TIPO 690 | 雙站建構、正式區資源擴充、twip_finder 改名<span class="text-teal-600">皆已完成</span> |
| 內部工具 | EPS log 進 OpenObserve、n8n 接 MCP、使用量報告每日產出，<span class="text-teal-600">皆已完成</span> |
| STD EPSCore | .NET 10 升版與兩分支合併<span class="text-teal-600">已完成</span>，新舊站回歸 200/200；AI 迭代整合 UI 測試（STD → Getac → EDU）耗 token 且仍有問題，<span class="text-amber-600">先暫停</span> |

</div>

---

# 參考資料

<div class="text-xs leading-5">

- [EPS-177760 \[臺大醫院_EDU\]\[Core\]:10:00 正式機AP及DB分機部署調整](https://plan.in.twpat.com/eps/issue/EPS-177760)
- [TIPO-1000813 內部站台 RKE2、正式區站台 GKE、測試區站台 GKE 相互配合建構調整](https://plan.in.twpat.com/tipo/issue/TIPO-1000813)
- [TIPO-1000819 調整正式區 STS 資源定義，配合 TIPO-1000813 一起更新建構包](https://plan.in.twpat.com/tipo/issue/TIPO-1000819)
- [TIPO-1001152 追蹤測試區 run-test 前手動改名 twip_finder（s690-web 降回 1.2.x）](https://plan.in.twpat.com/tipo/issue/TIPO-1001152)
- [EPS-1000157 \[STD_EPS\]\[Core\]:EPS server 的 Serilog 可透過設定寫入 OpenObserve](https://plan.in.twpat.com/eps/issue/EPS-1000157)
- [EPS-1000216 EPS 試用站台更新至含 OpenObserve 的版本](https://plan.in.twpat.com/eps/issue/EPS-1000216)
- [EPS-1000266 內部 n8n 升級至官方 2.48.5 並讓 agent 透過 MCP 操作 flow](https://plan.in.twpat.com/eps/issue/EPS-1000266)
- [OTHER-1000208 公司應用使用量報告：lt-app-usage-analyzer 分析服務與 n8n 報告流程](https://plan.in.twpat.com/platform/issue/OTHER-1000208)
- [EPS-1000068 \[EPSCore\] 升級 .NET 8 至 .NET 10](https://plan.in.twpat.com/eps/issue/EPS-1000068)
- [EPS-1000148 \[EPSCore\] 換皮與 .NET 10 升版大版更：合併兩分支並整合測試](https://plan.in.twpat.com/eps/issue/EPS-1000148)

</div>
