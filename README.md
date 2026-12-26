<div align="center">

# flow-gatekeeper

**即時流程監控 × 串流式 AI 診斷面板 — 一個致敬 Argo CD 的高頻 WebSocket 工程展示**

以 buffer + `requestAnimationFrame` 每幀批次提交壓制高頻遙測、以獨立 worker + BullMQ + Redis 削峰 AI 診斷，
並把「背壓比值」與「逐字串流的 AI 推理」直接畫在同一個畫面上——
再把整套系統做進**受監督的容器**、補齊**崩潰自癒**與**可觀測性基線**，讓它不只是能跑，而是禁得起斷線、崩潰與被監控。

**現況為 2.1.0**（2026-10-18）：修掉 2.0.0 已公開的 P1（Redis 認證失敗時密碼經 BullMQ 明文進 api stderr）與第三輪審查 quick-fix，契約升 asyncapi 1.3.0；有對外可見的相容性變更，升級前請讀 [`CHANGELOG.md`](CHANGELOG.md) `[2.1.0]` 的「相容性注意」。
更早的 2.0.0（2026-10-17）：feature 013 把監控台整體換皮為「實驗室玻璃與蝕刻刻度」、介面文案改為繁體中文，AI 預設模型改為 Gemini `gemini-3.5-flash-lite`，demo 影片以新介面重錄。
更早的 1.1.0（2026-09-28）在 1.0.0 之後經三輪全面審查修復、技術棧升級（NestJS 11／Express 5、Vite 7、Zod 4、Pinia 3、Vitest 4、pnpm 10）
與測試基礎建設補齊（覆蓋率門檻、真 Redis／Mongo 整合測試、跨 process e2e、變異測試）。逐項變更與升級注意事項（含 2.0.0 的不相容變更與 2.1.0 的相容性注意）見 [`CHANGELOG.md`](CHANGELOG.md)。

<br/>

![Release 2.1.0](https://img.shields.io/badge/release-2.1.0-0f6cbd)
![asyncapi 1.4.0](https://img.shields.io/badge/asyncapi-1.4.0-6b7280)
![Vue 3.5](https://img.shields.io/badge/Vue-3.5-42b883?logo=vuedotjs&logoColor=white)
![NestJS 11](https://img.shields.io/badge/NestJS-11-e0234e?logo=nestjs&logoColor=white)
![TypeScript strict](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![Native ws](https://img.shields.io/badge/realtime-native%20ws-000000?logo=socketdotio&logoColor=white)
![BullMQ](https://img.shields.io/badge/queue-BullMQ%20%2B%20Redis-dc382d?logo=redis&logoColor=white)
![MongoDB 7](https://img.shields.io/badge/MongoDB-7%20time--series-47a248?logo=mongodb&logoColor=white)
![Zod contracts](https://img.shields.io/badge/contracts-Zod%20single%20source-3e67b1)
![pnpm workspace](https://img.shields.io/badge/monorepo-pnpm%20workspace-f69220?logo=pnpm&logoColor=white)
![Docker Compose](https://img.shields.io/badge/deploy-Docker%20Compose%20supervised-2496ed?logo=docker&logoColor=white)
![Observability baseline](https://img.shields.io/badge/observability-pino%20%2B%20healthz%20%2B%20metrics-6b7280)

</div>

---

## 端到端操作 Demo（實機錄影）

> 不想自己 `docker compose up` 也能感受這個系統跑起來的樣子——以下是**對正在跑的一鍵 demo 容器**（`docker compose --profile demo up -d --build` → `http://localhost:8080`）用 Playwright 腳本化操作、原始無剪接錄下的 23 秒全程，**非後製動畫**：

<div align="center">

![Demo 海報](https://github.com/sylvia-H/flow-gatekeeper/raw/main/docs/demo/flow-gatekeeper-demo-poster.jpg)

## 🎬 [下載完整 Demo（23 秒）](https://github.com/sylvia-H/flow-gatekeeper/releases/download/2.0.0/flow-gatekeeper-demo.mp4)

</div>

**23 秒 demo 劇本（2.0.0 介面）**：在 1440×900（≥ 1366px，AI 診斷面板為右側推擠式）、不收合 AI 診斷面板的情況下照下表操作，同一輪就能依序找到三個機制的畫面證據——背壓 strip 的合併比與液柱、串流中逐格填入的結果骨架、快取命中的耗時對比橫條與「再次診斷」（鏡頭 1～3）。上方影片即依本表錄製；串流與完成的時間點隨 LLM 回應速度浮動（本片首次診斷約 2.0 秒、快取約 220 ms）。

| 時間 | 操作 | 畫面位置 |
| --- | --- | --- |
| 0:00 | 打開首頁（第一屏就是工作台，AI 診斷面板預設收合） | **鏡頭 1：背壓 strip**——主區頂端、工具列正下方常駐，讀數依序為「每秒訊息 · 近 60 秒 → 每秒批次 · 近 60 秒 → 合併比 · 訊息 ÷ 批次」，三者同一個 60 秒視窗；下緣 0–60 比值刻度從 1:1 錨點起畫實心液柱，液位線標出目前合併比、蝕刻短線標近 60 秒最高水位（超過 60 釘在右端並標「>60」）；右側常駐一行白話「每幀合併約 N 則 · 近 60 秒最高 X」，旁邊是近 60 秒合併比走勢線 |
| 0:02 | 看主區三 stage 拓樸 | 「前處理 → 成型烘烤 → 包裝分揀」三欄與欄間連線；壓製機 02（`press-02`）約每 13 秒一次嚴重尖峰（mock 名目 12 秒，一鍵 demo 容器內實測約 13.0～13.3 秒；影片第 2 秒即是一次），回到正常後卡片保留「曾嚴重 · N 秒前回復」標記 30 秒，側欄最近異常列與底部事件流（同類事件合併成「HH:mm:ss–HH:mm:ss · ×N」一列）同步記錄 |
| 0:04 | 在工具列搜尋框（或按 `/`）輸入片段（影片輸入「p」） | 只留命中的卡片，三欄寬度與順序不變，沒有命中的欄顯示空狀態 |
| 0:06–0:08 | 清除搜尋，點選壓製機 02，按「診斷」 | 選取即自動展開右側 AI 診斷面板（348px，推擠主區；閒置時只有機台名、狀態、「診斷」鈕與一行說明，標頭 chip「未診斷」）；背壓 strip 仍在主區頂端 |
| 0:08–0:11 | 等串流 | **鏡頭 2：串流骨架**——面板狀態為「進行中」，卡片 id 列同步顯示「診斷中 N%」；進度列與「中止診斷」下方的結果骨架依完成態順序排好「摘要與嚴重度 → 建議動作 → 可能原因 → 證據」，各欄解析到就逐格填入（先後依 LLM 輸出順序），還沒解析到的欄位顯示佔位；「原始串流」可展開看逐字文字 |
| 0:11 | 完成 | 狀態轉為「已完成」（中性色 chip）：嚴重度色條與一行 meta「完成 HH:mm:ss · N.N s」，其下是次要鈕「再次診斷」；卡片 id 列出現方角 tag「AI：<嚴重度>」。此次**非快取**，真的呼叫了一次 Gemini |
| 0:19–0:23 | 對同一台再診斷一次（面板的「再次診斷」、工具列「主要動作」的診斷鈕，或按 `d`） | **鏡頭 3：快取耗時對比**——結果整塊直接出現、不走逐字動畫，meta 以大字顯示「快取 · 耗時」（不到 1 秒以 ms 顯示），下方兩條同刻度耗時橫條「快取」對「上一次」（例如數百 ms 對數秒），卡片 tag 加上「· 快取」（cache-aside + dedupe lock 的可視化證據） |

> 照劇本操作前先執行 `./scripts/demo-reset.ps1` 清掉 AI 快取，第一次診斷才看得到串流。快取簽章含該台**最近一筆 state**：第二次診斷時若剛好碰上尖峰（狀態與第一次不同），會再呼叫一次 LLM 而不是命中快取——等卡片回到正常再按即可。

> 錄製方式（2.0.0，2026-10-17）：本機清空 `ai-cache:*`／`ai-lock:*` 後，以錄影劇本 `apps/web/scripts/record-demo.cjs`（Playwright 驅動 headless Chromium、CDP 逐格擷取再以 ffmpeg 轉 H.264，畫面上的游標是劇本注入的假游標）對著跑在容器裡的真實全棧（api／worker／web／Redis／MongoDB，AI 由 Gemini `gemini-3.5-flash-lite` 即時回覆）一鏡到底錄影，全程無手動剪輯或字卡。想自己重現，見下方「[快速開始](#快速開始)」的「截圖劇本」段末。1.0.0 影片同樣是對容器全棧腳本化操作、無剪輯，當時以 Playwright 內建錄影（即時 VP8、無游標），AI 為 Gemini 2.5 Flash。

> **版本註記**：影片與海報為 **2.0.0** 的畫面（2026-10-17 重錄，feature 013 UI 全面改版之後的繁中介面），下載連結指向 2.0.0 release 的資產；1.0.0 的舊介面影片仍留在 1.0.0 release，不再代表現況（1.1.0 未重錄、沿用 1.0.0；2.1.0 介面只多一句「結果未送達」失敗訊息、該失敗的串流標籤不加「（中斷前）」，未重錄、沿用 2.0.0）。下方「功能逐項展示」的 14 張截圖於 2026-10-17 由截圖劇本 `apps/web/scripts/screenshots.cjs --readme` 單輪重拍（用法見「[快速開始](#快速開始)」的「截圖劇本」）。影片刻意**同時**放在 git（`docs/demo/`）與 GitHub Release：Release 供上方連結直接下載，git 內一份供 clone 後離線閱讀 README，兩者維持現狀。

---

## 目錄

- [端到端操作 Demo（實機錄影）](#端到端操作-demo實機錄影)
- [專案概述](#專案概述)
- [專案亮點](#專案亮點)
- [功能逐項展示（實機截圖）](#功能逐項展示實機截圖)
- [技術亮點深入](#技術亮點深入)
- [系統架構與資料流](#系統架構與資料流)
- [技術棧](#技術棧)
- [資料模型](#資料模型)
- [功能導覽（依 feature 逐一交付）](#功能導覽依-feature-逐一交付)
- [Monorepo 結構](#monorepo-結構)
- [快速開始](#快速開始)
- [執行模式：開發模式與一鍵 demo](#執行模式開發模式與一鍵-demo)
- [環境變數](#環境變數)
- [測試與品質門檻](#測試與品質門檻)
- [版本與變更紀錄](#版本與變更紀錄)
- [開發方法論：Spec-Driven Development](#開發方法論spec-driven-development)
- [關鍵架構決策（ADR）](#關鍵架構決策adr)
- [已宣告的取捨](#已宣告的取捨)
- [已知限制](#已知限制)

---

## 專案概述

**flow-gatekeeper** 是一個模擬工廠機台艦隊（fleet）的即時監控台：5 台示範機台以 10–50ms 的節拍持續吐出遙測（溫度、振動、吞吐、錯誤率），前端即時渲染每台的健康狀態；當某台轉為 warning／critical 時，操作者可以**就地對那台機台觸發一次 AI 診斷**，並在同一畫面的 Copilot 面板中，看著 AI 的推理**逐字串流**出現，最後收斂成一份結構化診斷（嚴重度、可能原因、佐證、建議動作）。

它的定位不是「把即時通訊接起來」而已，而是刻意親手實作即時／分散式系統裡**較難、較有展示價值的那幾塊**，並把整個系統一路做到「能被單一指令跑起來、崩潰能自癒、自己也能被監控」的程度：

- **資料面**：前端高頻背壓、跨進程串流 relay、佇列削峰、cache-aside 去重、契約優先的全棧型別安全（Feature 001–006）。
- **運維面**：worker/api/web 的 process 監督與 let-it-crash 崩潰語意、整棧一鍵容器化、結構化日誌與健康探針／關鍵指標的可觀測性基線（Feature 007–009）。
- **加固面（1.1.0，非 SDD 維護分支）**：三輪全面審查的 P0～P2 修復（去重鎖真正生效、LLM 限流改 worker 取鎖後固定窗、Gateway 出口閘門與輸入加固、日誌遮蔽祕密、env fail-fast）、技術棧升級、測試金字塔補齊（覆蓋率門檻、整合測試、e2e、變異測試）。

前半段回答「這個系統怎麼把資料正確、即時地流過去」，後半段回答「這個系統怎麼在無人值守時活下來、又怎麼讓人看見它活得好不好」——兩段合起來才是完整的工程紀律展示，而不只是一個能連線的 demo。整個專案以 [GitHub Spec Kit](https://github.com/github/spec-kit)（Spec-Driven Development）逐 feature 開發，工程原則以 `.specify/memory/constitution.md`（專案憲章）為準；重大跨 feature 的技術取捨另記錄於 `docs/adr-*.md`（見下方「[關鍵架構決策（ADR）](#關鍵架構決策adr)」）。

**一分鐘看懂資料怎麼流**：前端面對 10–50ms 級的 WebSocket telemetry，不逐筆寫 reactive state，而是先進 buffer、再以 `requestAnimationFrame` 每幀批次提交，藉此穩住畫面；後端以 NestJS Gateway 承接 WebSocket，並把耗時的 AI 診斷交給 BullMQ 丟進獨立 worker，避免阻塞主服務。worker 本身沒有前端連線，AI token 因此改走 Redis Pub/Sub 回到 Gateway、再轉送前端；資料層由 MongoDB 保存 telemetry、errorlogs、maintenanceRecords 與 diagnoses，Redis 則負責 queue、Pub/Sub、cache 與 dedupe lock，以及 LLM 限流窗、worker heartbeat 與指標快照。這一整套資料流本身跑在**三個受監督的容器**裡（api／worker／web，`docker compose --profile demo`），任一行程非預期崩潰即由 restart policy 拉起乾淨行程；三端同時把結構化日誌、健康探針與關鍵指標（queue 深度、WS 連線數、LLM latency、cache 命中率）往外送，讓「這套系統本身是否健康」也是一個**畫得出來、查得到**的問題，而不必登進容器看 stdout 猜測。整個開發流程以 Spec Kit 的 constitution / spec / plan / tasks / implement 管理，每條 feature 都帶可驗收條件。

> 本專案重點在於**工程紀律的可驗證性**——每個賣點都有對應的量化驗收（SC）與可重播 demo。

---

## 專案亮點

| 亮點 | 一句話 | 佐證 |
| --- | --- | --- |
| ⚡ **高頻 WebSocket 背壓** | telemetry 先進 buffer、`requestAnimationFrame` 每幀批次提交，**不逐筆寫 reactive state** | 畫面上直接顯示 `收到數 : 渲染批次數` 比值——收到數以**遙測資料點**計（非 WS 訊息數），且**含**溢位合併／格式不符而未渲染的丟棄筆數；比值**隨節拍、機台數與瀏覽器幀率而異**，不宣稱固定值（可重跑的量測自動化列為 roadmap 011） |
| 🔌 **原生 `ws`，不用 Socket.IO** | 前端 `new WebSocket()`／後端 `ws` 掛在 NestJS，完全掌控 wire format | 決策取捨見 [ADR-001](docs/adr-001-native-websocket.md) |
| 🧵 **跨進程 AI 串流 relay** | worker 不直接 emit WS；AI token 走 Redis Pub/Sub → Gateway 轉發到對應連線 | 單一 WebSocket 連線同時承載遙測與診斷串流 |
| 🚦 **佇列削峰 + 韌性** | BullMQ + Redis：`attempts` 重試、指數退避、worker 崩潰不拖垮 API；LLM 限流在 worker **取鎖後**以 Redis 固定窗（`ai-rpm:<分鐘>`，`AI_RPM`）計數，cache 命中與等待者不吃額度 | 20 筆並發診斷不超過每分鐘 LLM 上限 |
| 💰 **Cache-aside + dedupe lock** | 相同機台／狀態簽章直接回快取、`ai-lock:<sig>` 讓同情境只打一次 LLM | 第二次同類診斷秒回，面板顯示「快取 · N ms」並列上一次耗時 |
| ✅ **Schema 驗證的 AI 輸出** | AI 回傳必經 `DiagnosisResultSchema.parse()`，失敗走 `ai/error`，不把未驗證物件當結果；Gemini 端另以同一份 schema 產生的 `responseJsonSchema` 走原生 structured output | Zod 為單一真實來源，型別由 `z.infer` 推導 |
| 📐 **契約優先的全棧型別安全** | web／api／worker 三端共用 `packages/contracts` 同一份事件／結果型別 | strict TypeScript、`asyncapi.yaml` 契約 lint + asyncapi↔Zod 漂移測試 |
| 🤖 **每機台狀態機的 Copilot Drawer** | `Map<machineId, CopilotJobState>`：多台可並存診斷，切換選取即還原各自呈現 | idle／active／streaming／completed／failed 五態 |
| 🩺 **let it crash + process 監督** | worker／api 崩潰語意從「log + 續跑」翻成 `exit(1)` 交監督者以乾淨行程重啟，不再帶著未定義狀態硬撐 | Redis heartbeat key 偵測「活著但卡住」；連續失敗 5 次即停止重啟，防崩潰迴圈打爆 LLM 額度——見 [ADR-002](docs/adr-002-productionization-scope.md) |
| 📦 **整棧容器化 + 單一入口** | `docker compose --profile demo up -d --build` 起 api／worker／web 三端受監督容器，瀏覽器只面對單一入口 | nginx 同源反代 `/ws`、`/diagnoses`；`down -v` 可乾淨重設、劇本可重播 |
| 🔭 **可觀測性基線** | 三端補齊結構化 JSON 日誌（pino）、`GET /healthz` 依賴探針、queue 深度／WS 連線數／LLM latency／cache 命中率週期入 log 並廣播 `system/metrics` | 「這個專案本身是監控台，但它自己也該可被監控」——dev-only Metrics Panel 即時顯示這些數字 |
| 🛡️ **Gateway 出口／入口閘門（1.1.0）** | 慢讀者背壓（`bufferedAmount` 高水位＋連續 3 tick terminate）、帶 nonce 的心跳、連線數上限與未授權子上限（滿則 upgrade 回 503）、授權期限、違規累計 10 次即 `1008` 關閉；`POST /diagnoses` 的 `socketId` 必須是在線且已授權的連線 | 真實 Nest app＋ws client 實測：偽造 pong 者 1.65 s 回收、不回 close frame 者 2 s 內 terminate 並釋放名額（第三輪審查） |
| 🧪 **測試金字塔補齊（1.1.0）** | 982 支單元測試＋覆蓋率不退步門檻、27 項真 Redis／Mongo 整合測試、5 場景跨 process e2e（含 worker `SIGKILL` 後 stalled 重派）、五個接線層核心檔的 Stryker 變異測試 | 第三輪審查 57 個手工變異殺死 54 個；e2e 斷言 `job/status` 進度序列與 `ai/token` `seq`／`attempt` |

---

## 功能逐項展示（實機截圖）

> 以下皆為**實際執行中的 app 截圖**（前端 Vue + 後端 NestJS Gateway + 獨立 worker + Gemini 全棧跑起來後擷取），逐一對應每個可操作的功能。14 張（12 張功能截圖為淺色，另附拓樸裁切與深色全景各 1 張）於 2026-10-17（feature 013）由可重播的截圖劇本 `apps/web/scripts/screenshots.cjs --readme` 單輪一次產出，桌機 1440×900、手機 390×844；劇本步驟與前置見「[快速開始](#快速開始)」的「截圖劇本」。介面文案為繁體中文，下文介面詞首次出現時附 1.1.0 的英文標籤對照。視覺真實來源見 [`apps/web/PRODUCT.md`](apps/web/PRODUCT.md)（產品定位、介面約束與無障礙門檻）與 [`apps/web/DESIGN.md`](apps/web/DESIGN.md)（雙主題 token 與元件）；舊的 `apps/web/design/design-spec.md` 已於 2026-10（feature 013）退役、保留全文作歷史，`refs/` 參考圖已移除。

### 1. 第一屏工作台 + 背壓 strip

打開應用**第一屏即是可操作的監控台**（非 landing page），自動連上 `/ws` 並訂閱 5 台示範機台。版面分四區：左側欄是品牌列、**機群健康**（Fleet Health）、**最近異常摘要列**與主題切換；頂部工具列分「導航（搜尋）／播放控制（暫停切換鈕、Mock 頻率；暫停時主區另有橫幅與「恢復」鈕）／系統狀態（連線 chip 含延遲毫秒、未授權 chip、快捷鍵說明鈕（鍵盤圖示）；開發模式另有「指標」面板開關）／主要動作（診斷）」四組，暫停鈕文字固定為「暫停」、以按下態表示暫停中；主區由上而下是**背壓 strip**、三 stage 拓樸與**事件流**（Event Stream）；**AI 診斷**面板（AI Copilot）預設收合，選取機台才展開。

背壓 strip 取代 1.1.0 工具列上的 BackpressureBadge，常駐於主區頂端：讀數依序是「每秒訊息 · 近 60 秒 → 每秒批次 · 近 60 秒 → **合併比** · 訊息 ÷ 批次」，三者同取**最近 60 秒視窗**（前兩者為視窗平均、合併比為視窗內訊息總數 ÷ 批次總數，相除對得上），最近 1 秒瞬時值與自載入起的累計比值只留在 tooltip；下緣是 0–60 的線性比值刻度（1 格 = 1:1、每 10 格標數字，起點標 1:1 錨點，代表「每則訊息各自重繪、沒有合併」），0 到液位為實心液柱、液位線在液面上、另有視窗內最高比值的蝕刻短線，超過 60 時釘在右端並標「>60」；右側常駐一行白話「每幀合併約 N 則 · 近 60 秒最高 X」，旁邊的近 60 秒走勢線只畫單秒合併比一條；60 秒內有丟棄時才以警示色顯示「丟棄 N 則」，斷線或暫停時另以狀態 pill 標「已斷線／重新連線中／已暫停」。「訊息」是**遙測資料點數**而非 WS 訊息數，含溢位合併丟棄與格式不符剔除的筆數。比值隨節拍、機台數與瀏覽器幀率而異，截圖上的數字只代表當下、不是固定規格：預設節拍（`MOCK_TELEMETRY_INTERVAL_MS` 50ms、每 tick 一個含全部已訂閱機台的批次）下，一個 tick 通常落在一幀內，比值因此**約等於機台數**——主要來自伺服器端「一 tick 一批」，rAF 合併本身約只貢獻 1 倍；節拍調快到一幀內收到多個 tick、或分頁切到背景時，rAF 合併的貢獻才會拉開。strip 的資料由 store 每秒取樣，不逐筆寫 reactive state——把「收到多少資料點、實際渲染幾次」直接畫在畫面上，不用開 DevTools。

![第一屏工作台：側欄機群健康與最近異常摘要、主區背壓 strip、三 stage 拓樸與事件流](docs/screenshots/monitoring-live.png)

### 2. 三 stage 產線拓樸

主區不是無序的卡片網格，而是 Argo CD 式的**產線 stage 拓樸**：「**前處理 → 成型烘烤 → 包裝分揀**」（Prep／Forming & Baking／Fulfilment）三欄，機台歸屬沿用前端靜態對照 `machine-groups.ts`（不在任何分組的機台歸最後一欄）。欄間連線的粗細與流速隨下游 stage 的產能變化，作業系統設定「減少動態效果」時只變粗細、不流動。版面依**容器寬度**而非視窗斷點判斷：內容寬 < 708px 時改為單欄堆疊，連線改成朝下的短箭頭。下圖為拓樸區裁切，卡片上可見「最近異常」標記。

![三 stage 拓樸：前處理 → 成型烘烤 → 包裝分揀，欄間連線與最近異常標記](docs/screenshots/topology.png)

### 3. 機台狀態：正常／警告／嚴重 + 最近異常標記

每張卡片固定 footprint，狀態切換只改**狀態文字徽章**（**正常／警告／嚴重**，Healthy／Warning／Critical）、狀態燈、數值顏色與數值旁的 3 格小刻度（越過嚴重門檻時刻度全填實），**不造成 layout shift**（由截圖劇本 `--viewports` 的 rect 量測驗證）；狀態**不只靠顏色**（徽章帶文字、狀態燈帶 `aria-label`）。卡片顯示**溫度／振動／產能／錯誤率**（Temp／Vibration／Throughput／Errors；單位 °C、mm/s、u/min、% 維持原文）與更新時間：標頭第二列是 id 列（machine id、更新時間只在 ≥ 3 秒前或停滯時顯示「N 秒前」，否則留給螢幕閱讀器、停滯徽章、診斷 chip）。機台進入警告或嚴重時，卡片底部出現「**最近異常**」pill（「嚴重 · 剛進入」／「嚴重 · 進入 N 秒前」），回到正常後改為過去式「曾嚴重 · N 秒前回復」並保留 30 秒；pill 只是標記、不可點，確認在側欄最近異常列的確認鈕（Check 圖示）、聚焦卡片按 `x` 或手機覆蓋層進行，確認後改為劃線的「已確認」、期滿消失。id 列的診斷 chip 為方角 tag、不帶圖示，標示這是 AI 判定：進行中「診斷中 N%」、完成「AI：<嚴重度>」（如「AI：嚴重」）、命中快取「AI：<嚴重度> · 快取」、失敗「AI 失敗」。下圖為壓製機 02（`press-02`）嚴重、烤爐 04（`oven-04`）警告同屏的瞬間。遙測由 mock producer 以決定性規律產生，內含週期性的警告與嚴重尖峰，確保 demo 可重播。

![機台正常／警告／嚴重三態同屏，機群健康、最近異常摘要與事件流同步](docs/screenshots/monitoring-states.png)

### 4. 機群健康 + 最近異常摘要列

側欄的**機群健康**面板把全隊狀態即時聚合成**正常／警告／嚴重／停滯**（Healthy／Warning／Critical／Stale）四類計數與一條比例條；四類計數之和**恆等於**納入統計的機台總數（停滯亦計入總數），停滯沿用 `isStale` 判定（預設 10 秒未更新）。其下的**最近異常摘要列**列出目前異常與最近 30 秒內曾異常的機台（狀態燈、名稱、相對時間），點列即選取該台、每列右側有確認鈕（Check 圖示，名稱為「確認 … 的異常標記」），與卡片上的標記讀寫同一份狀態；全部正常時顯示「目前沒有異常」。監控台開在背景分頁時，分頁本身也會提示：有嚴重機台時標題為「● 嚴重 N · flow-gatekeeper」、favicon 帶紅色狀態點；即時通道重新連線中時標題為「○ 重新連線中 · flow-gatekeeper」、favicon 換成空心灰圈（警告不上分頁；favicon 在執行期依目前主題的色彩 token 組成）。下圖與第 3 張同一瞬間（劇本從第 3 張全景直接裁切出第 4、5 張與拓樸）。

![機群健康：四類計數與比例條，下方為最近異常摘要列](docs/screenshots/fleet-health.png)

### 5. 事件流

主區底部的**事件流**列出最近的門檻跨越事件，每列含時間（`HH:mm:ss`）、嚴重度、機台與短訊息。事件**只在狀態轉換時記一筆**；同機台、同嚴重度的新事件在自首筆起算的 **60 秒固定窗**內**合併**為一列、顯示起訖時間「HH:mm:ss–HH:mm:ss」並標 `×N`（移到頂端；滿窗另起一列），機台回到正常時另記一筆中性色的「回復正常」。清單上限 **50 筆**（超過淘汰最舊）。每一列可點擊選取對應機台。事件流由前端從既有 telemetry 衍生，不新增任何 `packages/contracts` 事件、也不加後端負擔；面板高度可拖曳上緣把手或聚焦後用方向鍵調整（100–360px）。

![事件流：時間、嚴重度、機台與短訊息，同類事件合併標 ×N](docs/screenshots/event-stream.png)

### 6. 搜尋過濾（空欄保留）

工具列搜尋做**實際過濾**（非僅外觀），按 `/` 可直接聚焦：比對鍵涵蓋 machine id 與中文名稱（任一 `includes` 命中；查詢的空白會正規化為 `-`、並容忍去掉連字號的寫法，所以 `Press 02`、`press02` 都能找到 `press-02`，空查詢回全部）。過濾只收斂拓樸中的卡片，**三欄仍在、欄寬與順序不變**，沒有命中的欄顯示空狀態而不塌掉；機群健康仍以全隊為母數（過濾只影響呈現、不改統計）。搜尋結果只剩一台時按 Enter 直接選取並把焦點移到該台卡片。工具列寬度 < 640px 時搜尋收成圖示鈕，點開為覆蓋式輸入。下圖輸入 `p` 後只留壓製機 02（`press-02`，成型烘烤）與包裝機 03（`pack-03`，包裝分揀），前處理欄為空狀態。

![搜尋過濾：輸入 p 後只留壓製機 02 與包裝機 03，前處理欄保留空狀態](docs/screenshots/monitoring-search.png)

### 7. 選取機台（驅動診斷對象）

點選卡片、事件列項或最近異常摘要列（或用方向鍵在卡片間移焦後按 Enter）即設定選取（同時至多一台），以卡片外側的深青 outline 標示、保留卡片原本的狀態框與底色（嚴重卡被選取時仍是紅框紅底）；卡片 hover 或取得焦點時右下角另有診斷圖示鈕；這個選取就是「**診斷**」（Diagnose）的作用對象。沒有手動收合偏好時，選取即自動展開 **AI 診斷**面板（≥ 1366px 為右側 348px 的推擠式面板，1366px 以下為底部 bottom-sheet，見第 13 節）；閒置的面板只帶出機台名、狀態徽章、「診斷」按鈕與一行說明，不重複卡片上的遙測數值，標頭 chip 為「未診斷」。以面板收合鈕手動收合後，之後選台不再自動展開（偏好記在本機），觸發診斷或點展開把手才展開並清除偏好。下圖選取了正處於嚴重的壓製機 02（紅框紅底外加深青 outline），側欄與事件流中該台的列同步高亮。

![選取壓製機 02：卡片外側深青 outline，AI 診斷面板展開為閒置態「未診斷」與診斷按鈕](docs/screenshots/monitoring-selected.png)

### 8. 斷線自動重連 + 停滯標示

即時通道中斷（含 ping 後 5 秒未回 `pong`——連同 15 秒心跳間隔，最長約 20 秒內偵測，不等瀏覽器 close 事件）時，工具列連線 chip 轉為「**重新連線中**」（Reconnecting），主區顯示「重新連線中…（畫面保留最後已知資料）」橫幅，背壓 strip 的狀態 pill 同步標「重新連線中」（放棄重連後為「已斷線」），並以指數退避 + 抖動自動重連；期間**不清空**最後已知資料，而是把超過門檻（預設 10 秒）未更新的機台標為「**停滯**」（Stale；虛線邊框、id 列的「N 秒前」與停滯徽章，數值保留），機群健康同步計入停滯類。恢復連線後自動重新訂閱並繼續推送。下圖由截圖劇本在瀏覽器端攔下 `/ws` 並拒絕重連而得（不必關掉 api），壓製機 02 停格在斷線前的嚴重讀數。

![斷線重連中：重新連線中橫幅、全部機台停滯、讀數停格於斷線前](docs/screenshots/monitoring-reconnecting-stale.png)

### 9. 觸發診斷 + 串流骨架

對選取機台按「**診斷**」（工具列主要動作、卡片上的診斷圖示、面板內按鈕與 `d` 走同一條路；只在連線就緒時可按——已收到本次連線的 `system/connected` 且已完成 `machine/subscribed`、未斷線、未收到 `system/unauthorized`，停用時以 tooltip 說明原因）：前端帶著目前的 `socketId`（即 WS `clientId`）呼叫 `POST /diagnoses`，面板**立即進入「進行中」**（Active），卡片 id 列同步顯示「診斷中 N%」，不等任何 AI 內容。串流中以容錯的漸進解析，把已解析的欄位填入**與完成態同順序的結果骨架**（摘要與嚴重度 → 建議動作 → 可能原因 → 證據；各欄解析到就填，先後依 LLM 輸出順序），還沒解析到的欄位顯示佔位、解析失敗不對操作者報錯；「原始串流」預設收合，可展開看逐字文字。骨架上方是進度與「中止診斷」，進度列下為目前步驟與任務 meta（佇列 `diagnosis`、嘗試 `N / 3`——換輪時看得出串流為何重來）；骨架與「原始串流」之下是帶小標「處理步驟」的**步驟清單**（以分隔線與原始串流隔開；依 `job/status` 進度里程碑 0/20/40/60/80/100 由待辦 → 進行中 → 已完成推進）。面板標頭標示對應機台 id 與任務短碼。

![AI 診斷進行中：進度與中止診斷，結果骨架各欄依解析到的順序填入，未到的欄位為佔位](docs/screenshots/copilot-streaming.png)

### 10. 結構化診斷結果

`ai/done` 抵達後，面板原地渲染**通過 `DiagnosisResultSchema` 驗證**的結構化結果，順序固定為「**摘要**與嚴重度（正常／警告／嚴重）→ **建議動作**（含 `priority` 與可選的 `command`）→ **可能原因** → **證據**」（Summary／Suggested actions／Likely causes／Evidence）。證據預設展開前 2 筆，`source`（telemetry／errorlog／maintenance）相同且摘錄正規化後相同者合併為一列並標 `×N`。完成時標頭 chip 轉為中性色的「已完成」，以嚴重度色條與一行 meta「完成 HH:mm:ss · 耗時」收尾、不再用滿版進度條，meta 下方是次要鈕「**再次診斷**」，卡片 id 列出現「AI：<嚴重度>」tag；耗時由前端從送出請求量到收到完成事件（< 1000 ms 顯示整數 ms，否則顯示一位小數的秒）。原始串流收合在結果下方可回看；AI 回覆內容依 LLM 輸出原樣呈現。

![診斷完成：嚴重度色條、完成 meta 與再次診斷鈕，摘要與建議動作在前，可能原因與證據接在下方](docs/screenshots/copilot-completed.png)

### 11. 快取命中與耗時對比（Cache before API）

對同一機台、同一狀態簽章（含該台最近一筆 state、近期錯誤類型、prompt 版本與模型）再次診斷時，後端 cache-aside 直接回既有結果、**不再呼叫 LLM**：結果整塊直接呈現（不走逐字動畫），完成 meta 以大字顯示「**快取 · 耗時**」（Cached；不到 1 秒以 ms 顯示），下方是兩條同刻度的耗時橫條「快取」與「上一次」（該台上一次非快取的耗時；這個分頁只有一筆紀錄時不畫），卡片 tag 變為「AI：<嚴重度> · 快取」——把「第二次同樣的診斷為什麼秒回」量化在畫面上。下圖即兩次耗時的實測對比（數值每輪不同）。這是 003「Cache before API／dedupe lock」在前端的可視化證據；快取屬後端行為，前端只負責呈現。

![快取命中：完成 meta 大字「快取 · 耗時」，下方快取與上一次兩條同刻度耗時橫條](docs/screenshots/copilot-cached.png)

### 12. 失敗與重試

當診斷因佇列不可用、worker 停擺、AI 錯誤或連線中斷使綁定失效時，面板進入「**失敗**」（Failed），顯示**分類後的可讀錯誤**（非原始堆疊）與「**重試**」（Retry）；有中斷前的串流時以「原始串流（中斷前）」保留，不顯示骨架。按「重試」對同機台重新發起診斷、回到進行中流程（簽章相同時照常命中快取）。下圖由截圖劇本在瀏覽器端把 `POST /diagnoses` 攔成 `503` 而得，畫面為「診斷佇列暫時無法使用，請稍後再試」，卡片 tag 為「AI 失敗」。

![診斷失敗：可讀錯誤訊息與重試按鈕](docs/screenshots/copilot-failed.png)

### 13. 響應式 / 手機 bottom-sheet

五個驗收 viewport（1366×768、1440×900、1024×768、768×1024、390×844）在淺色與深色下皆無文字溢出、無控制項重疊、無橫向捲動（截圖劇本 `--viewports` 量測）。工具列依自身寬度分三段：≥ 820px 全部顯示、640–819px 控制項只留圖示、< 640px 搜尋收成圖示鈕。AI 診斷面板在 ≥ 1366px 為右側推擠式面板，< 1366px（含 1024 橫式與 768 直式）改為**底部 bottom-sheet**：有抓取把手；選了機台、尚未診斷時是約 51px 的單列（機台名、狀態徽章、行內「診斷」、收合鈕），非 modal、不加遮罩，主區依 sheet 實際高度在底部留白、不被蓋住；診斷進行中或完成後 sheet 才展高並成為 modal（遮罩＋焦點陷阱）。收合後只要仍有選取機台就退為 32px 的 peek 條（顯示機台名與診斷狀態 chip）。手機（< 768px）側欄隱藏，主畫面頂端改為常駐的**機群健康摘要條**（比例條與四個計數，點擊展開異常清單覆蓋層），主題切換移入工具列；背壓 strip 保留每秒訊息、合併比、縮小的 0–60 刻度與液位線及丟棄則數。下圖為 390×844 診斷完成後的 modal bottom-sheet，內含一份完整的結構化診斷（命中桌機劇本留下的快取；這個分頁只有一筆紀錄，故不畫耗時對比橫條）。

![手機 390×844：精簡工具列、機群健康摘要條與 bottom-sheet 內的快取診斷結果](docs/screenshots/responsive-mobile.png)

### 14. 深淺雙主題

淺色為預設，深色以單一控制項切換（桌機在側欄底部、手機在工具列），切換在同一幀完成、無閃爍與版面位移，選擇記在本機（localStorage `fg.theme`；首次載入不跟隨作業系統設定）。兩套主題共用同一組語意 token、只有值不同，色值只存在 `apps/web/src/styles/theme.css`；兩主題下功能性文字皆不小於 12px、對比 ≥ 4.5:1。下圖為深色主題全景，與第 11 張同一畫面切到深色：選取壓製機 02，AI 診斷面板為快取命中與耗時對比橫條。

![深色主題全景：選取壓製機 02，AI 診斷面板為快取命中與耗時對比橫條](docs/screenshots/dark-theme.png)

---

## 技術亮點深入

### ⚡ 1. 高頻遙測的前端背壓（本專案核心賣點）

遙測以 10–50ms 級湧入（5 台 × 每 tick 一筆）。若每筆都寫 reactive state，Vue 會被逼著逐筆重繪，畫面必卡。做法是：

```
WebSocket.onmessage ──▶ 只 push 進 buffer（不碰 reactive state）
                              │
        requestAnimationFrame ─┘ 每一幀 flush 一次 buffer ──▶ 批次提交到 store
```

- `useHighFrequencyWs` 的 `onmessage` **只**把訊息推進 buffer，絕不直接寫 reactive state（憲章硬規則 #1）。
- 每一幀（rAF）才把累積的 buffer 一次性提交：一幀內不論收到幾則 WS 訊息都只提交一次，渲染次數以幀率為上限、不隨訊息速率線性成長。
- buffer 設**上限**，避免分頁切到背景時逐幀暫停、記憶體無限成長。溢位時不再單純截斷最舊，而是**合併**：每台保留「第一筆＋每個 state 轉換點＋最新一筆」，丟掉中間同態的重複值——事件流因此不會漏掉背景期間的 warning／critical（此規則最初記於 `apps/web/design/design-spec.md` v0.5，該檔已於 013 退役）。
- store 維護 `receivedMessages`（以遙測資料點計，**含** `droppedMessages` 與格式不符的丟棄筆數）與 `renderedBatches` 兩個計數，自載入起的累計比值由 `shared/lib/backpressure.ts` 的 `backpressureRatio` 單一實作（013 起只放在背壓 strip 的 tooltip）；畫面主顯示是背壓 strip 的**最近 60 秒視窗比值**（`shared/lib/rate-series.ts`，store 每秒取樣），**把背壓從抽象說法變成畫面上看得見的比值**——這是整個決策最直接的證據。比值隨節拍與機台數而異，不宣稱固定值：預設節拍（50ms、一 tick 一批含全部已訂閱機台）下一幀通常只落一個 tick，比值**約等於機台數**，主要反映伺服器端的逐 tick 批次，rAF 合併只貢獻約 1 倍；rAF 的效果要在一幀內湧入多個 tick（節拍調快、主執行緒忙、分頁回前景時）才明顯。
- Pause 且連線中時凍結 stale 判定；重連退避在收到 `machine/subscribed`（訂閱成功）才歸零——token 錯誤被 `1008` 關閉的連線也會收到 `system/connected`，若在那時歸零會以約 1 秒週期無限重連；瀏覽器 `online` 事件會立即重連。

### 🔌 2. 即時通道統一用原生 WebSocket

前端 `new WebSocket()`、後端 `ws` 套件掛在 NestJS HTTP server（path `/ws`）。刻意**不用 Socket.IO**：高頻場景需要 wire format 的完全控制（直接推裸 JSON 陣列、少一層封包開銷），也避免函式庫內部緩衝與自己的 rAF 批次策略打架、讓「背壓由誰負責」變模糊。代價（reconnect、heartbeat、訂閱表、jobId 對應）全部手刻並列入驗收。完整取捨見 **[ADR-001](docs/adr-001-native-websocket.md)**。

- **指數退避 + 抖動**重連（非使用者主動關閉才重連）。
- 應用層 `ping`/`pong` heartbeat：連上即送第一次 ping、之後每 15 秒一次；ping 後 5 秒未回 `pong` 即視為斷線（連同 15 秒心跳間隔，最長約 20 秒內偵測），立即顯示「重新連線中」並退避重連，不等瀏覽器的 close 事件。
- 伺服器端主動探活，回收「半死」連線（網路硬中斷）：協定層 ping 帶 nonce，pong 必須原樣帶回才算存活（瀏覽器與 `ws` 會自動回；自寫 client 若關閉 autoPong 需自行回），未經請求或 nonce 不符的 pong 不算。反方向不回應：client 送來的協定層 ping frame，Gateway 不自動回 pong（`autoPong: false`），因為那條路徑會繞過入站限速與違規計數；client 判活一律走應用層 `ping`／`pong`。
- **慢 client 背壓**：單一連線 `bufferedAmount` 超過 `WS_SEND_HIGH_WATER_BYTES` 即略過該筆**高頻流**推送（遙測批次與 `ai/token`；`ai/done`／`ai/error`／`job/status` 等終態與控制訊息照送，漏掉的 token 由 `ai/done` 補齊，記憶體由下一句的 terminate 兜底），連續 3 個心跳 tick 仍超標則 terminate；應用層 `pong` 不受背壓略過，超過高水位時照回（擁塞但健康的連線不會被 web 判為斷線），只灌 ping 的放大量由下述入站 token bucket 壓在每秒 20 則以內；同時連線數達 `MAX_WS_CONNECTIONS` 時 upgrade 直接回 HTTP 503；有設 `WS_AUTH_SECRET` 時，尚未授權的連線另有子上限 `max(1, min(MAX_WS_CONNECTIONS − 1, max(10, floor(MAX_WS_CONNECTIONS × 20%))))`（上限 ≤ 10 的部署也不讓未授權者單獨佔滿全域名額），達到即回 503——這限制的是未授權者可佔的總名額（已授權者不受未授權洪水影響），持 token 的新連線同樣得先經過未授權池，池滿時一樣 503，不保證新授權連線必能進入。
- **Gateway 輸入加固**：客戶端控制訊息一律以 `ClientControlMessageSchema` `safeParse`（`machineIds` ≤ 50、每個 ≤ 64 字、token ≤ 512 字），`maxPayload` 16 KiB、每條連線掛 `error` listener、`machineIds` 與後端機台名冊取交集；可選 Origin 白名單 `WS_ALLOWED_ORIGINS`。任何畸形輸入只會被拒絕，不會讓 api 崩潰；每條連線另有入站速率上限（token bucket，穩態每秒 20 則、容量 40 則），超速的訊息不解析、直接丟棄並各計一次違規；同一連線累計 10 次違規（無法解析、schema 不符、錯誤 token、超速）即以 close code `1008` 關閉。
- **授權期限**：有設 `WS_AUTH_SECRET` 時，連線須在 `WS_AUTH_GRACE_MS`（預設 10 秒）內以正確 token 完成 `machine/subscribe`，否則以 `1008` 關閉，避免未授權連線佔住名額。期限由獨立的授權 sweep 檢查（間隔 `min(WS_HEARTBEAT_MS, WS_AUTH_GRACE_MS)`），實際關閉時間 ≤ grace + sweep 間隔（預設約 20 秒內）。
- **授權語意**：有設 `WS_AUTH_SECRET` 時，`ai/*`、`job/status`、`system/metrics` 只送給通過 `machine/subscribe` token 驗證的連線；未設時連上即視為已授權。

### 🧵 3. 跨進程 AI 串流：Redis Pub/Sub relay

worker 是獨立 process、沒有前端連線，**不得直接 emit WebSocket**（憲章硬規則 #3）。因此：

```
worker ──publish── ai-stream:<jobId> (Redis Pub/Sub) ──▶ Gateway 訂閱 ai-stream:*
                                                              │
                                        依 Map<jobId, clientId> 轉發 ai/token/done/error
                                                              ▼
                                               對應的那一條前端 WebSocket 連線
```

- job **生命週期**（`job/status`）走 BullMQ QueueEvents；AI **token 串流**走 Redis Pub/Sub——**兩條流分開**，不混為一談（憲章原則 IV）。
- 診斷事件與遙測**共用同一條前端 WebSocket 連線**：004 的 `useHighFrequencyWs` 以 `onDiagnosisEvent` 回呼分流，`ai/token` 直接 append（人可讀低頻），**MUST NOT 混入遙測 buffer**，遙測的 rAF 批次背壓因此不被破壞。

### 🚦 4. 佇列削峰與失敗韌性（BullMQ + Redis）

- `POST /diagnoses` 只負責驗證、入列並立即回 jobId，**耗時工作全在獨立 worker**——API process 不做 long-running 診斷。body 以 `CreateDiagnosisBodySchema` 驗證（`machineId` `^[a-z0-9-]{1,32}$`、`socketId` 必須是 uuid、`requestedBy` ≤ 64 字），`jobId` 由前端 `crypto.randomUUID()` 產生並作 idempotency key（job 仍在進行中時同 jobId 重送回同一結果、**不改綁**連線；job 已 completed、綁定在 10 秒寬限內保留時重送回 `409`「jobId 已使用過」；012-lite 起 failed 也有同樣的 10 秒寬限）。狀態碼：`201` 成功、`400` 不符契約或 body 不是合法 JSON（固定 message `Invalid JSON body`）、`413` body 超過 16 kb（固定 message `Payload too large`）、`404` `machineId` 不在名冊（`mixer-01`、`press-02`、`pack-03`、`oven-04`、`sorter-05`）、`415` 非 JSON、`409` jobId 衝突或綁定已失效、或 `socketId` 對應的 WS 連線不在線／未授權、`503` 入列逾時（5 秒）或 Redis 不可用；一鍵 demo 經 nginx 時另有 `429`（每來源 IP 每分鐘 10 次、burst 5；Docker Desktop 下實為全體共用一桶，見「注意事項」）。
- LLM 限流：worker 在**取得去重鎖且 cache 仍未命中**、真的要打 LLM 時，才對 Redis 固定窗 `ai-rpm:<分鐘序號>` 計數；超過 `AI_RPM`（預設 8）即 `moveToDelayed` 延後到下一窗（不消耗 attempts）；延後（含重試退避）期間 api 把 QueueEvents 的 `delayed` 以 `job/status: waiting` 轉發並每 15 秒補送一次，前端 45 秒無進展 watchdog 不會把仍在排隊的 job 誤判為逾時。cache 命中與等待他人結果的 job 不吃額度——這取代了先前只能計 job 啟動數的 BullMQ limiter。`WORKER_CONCURRENCY`（預設 2）與限流是獨立維度。
- `attempts`（預設 3）+ 指數退避；單次 AI streaming 以 `AbortSignal.timeout(AI_TIMEOUT_MS)`（預設 **30 秒**）**真正中止**底層串流，逾時後不再有殭屍 token。非最終嘗試的失敗**不**送 `ai/error`（只交 BullMQ 重試），最終嘗試或不可重試錯誤（金鑰無效、請求格式錯、空脈絡 `no_context`）才送；所有 `ai/*` 事件帶 `attempt`，前端換輪即清空串流文字；worker 崩潰後 stalled 重派不遞增 `attempt`，前端以同一輪內 `seq` 不大於上一個（`seq <= lastSeq`）判定為重播並同樣清空（只比 `seq` 0 時，Pub/Sub 弄丟新一次執行的 seq 0 就認不出來）。最終失敗時 api 另送一則 `ai/error(worker_failed)` 作安全網。worker 的終態事件（`ai/done`／`ai/error`）await 送出後才結束 job，從 worker 送出的順序因此固定在 BullMQ `completed`／`failed` 之前；api 送出 `job/status: completed` 後綁定再保留 10 秒，讓走另一條 Redis 連線、稍晚抵達的 `ai/done` 仍送得到原連線（2.1.0 時 `failed` 不加寬限；012-lite 起 `failed` 套用同一段 10 秒寬限，具體的 `ai/error` 稍晚抵達也送得到）。
- **完成語意與續接（012-lite）**：完成以 BullMQ `returnvalue` 為權威——worker 回傳 `{ result, cached }`，api 經 QueueEvents `completed` 讀出、以契約 schema 驗證後放進 `job/status: completed`（帶 `result`、`cached`）；`ai/done` 降為「可重複、可遺失」的提前通知，畫面以 `ai/done`、帶 `result` 的 `completed`、`GET /diagnoses/:jobId` 三者先到者收尾。Pub/Sub 斷線時結果仍由 `completed` 送達；`completed` 不帶結果時 web 2 秒後先 `GET` 一次；重連後 web 在授權成功時逐台 `GET` 續接，進行中的 job 改綁到新連線（綁定由 `JobRoutingRegistry` 持有）。設計見 [ADR-003](docs/adr-003-completion-semantics.md)。
- **崩潰重派的上界（012-lite）**：BullMQ Worker 參數寫成具名常數（`apps/worker/src/lib/bullmq-options.ts`）：`LOCK_DURATION_MS` 15000、`STALLED_INTERVAL_MS` 5000、`MAX_STALLED_COUNT` 2（BullMQ 預設 30000／30000／1；`lockRenewTime` 維持預設 `L/2`＝7.5 秒，續租計時器每 `lockRenewTime/2` 約 3.75 秒觸發、最慢 7.5 秒，因此 Redis 卡頓約 11.25～15 秒就會觸發 stalled 重派，由 jobId 冪等吸收），另有 worker keepalive `KEEPALIVE_INTERVAL_MS` 10000——一次執行中 10 秒沒有對外事件就以 `updateProgress(目前里程碑)` 補送一則。worker 被 `SIGKILL` 後畫面最長無事件 `K + L + 2S`＝10＋15＋2×5＝**35 秒**，低於前端 45 秒 watchdog（新 worker 冷啟動 `W ≤ L` 時成立）；relay 監聽 BullMQ `stalled` 並送 `job/status: waiting`＋`reason: "stalled"`，面板顯示「後端處理程序中斷，任務已重新排入佇列（第 N 次執行）」。任一值調整都要重算上界。45 秒 watchdog 觸發時先 `GET` 一次，查得到結果就照常完成，否則顯示「超過 45 秒沒有收到進度，結果未知，請重試」；WS 斷線期間 watchdog 與 2 秒退路凍結，改由重連 → 授權 → 續接收尾（長時間斷線時任務停在「進行中」，可中止）。
- 空脈絡短路：worker 組完脈絡後，若**窗口內無 telemetry、最近一筆 state 為 `unknown`（從未有遙測）、窗口內無 errorlog、也無維修紀錄**，直接送 `ai/error(no_context)`——不查快取、不取鎖、不吃 `AI_RPM` 額度、**不打 LLM**，且不可重試（`UnrecoverableError`，第一次嘗試即通知前端；trigger 照常補寫）。典型來源是不存在的 `machineId`；名冊內持續有遙測的機台不會觸發；唯一例外是一鍵 demo 剛啟動的數秒內（history 尚未 flush 第一批），名冊內機台也可能回 `no_context`，稍候再按一次即可。
- worker 崩潰／停擺時，API 與即時通道**不崩潰**；worker 恢復後積壓任務可被消化。

### 💰 5. Cache-aside + dedupe lock（成本守門）

- worker 呼叫 LLM **前**先以「機台／當前嚴重度／近期錯誤類型／prompt 版本（worker 的 `PROMPT_VERSION`）／provider id＋模型」組出的簽章查 Redis 快取（`Cache before API`，憲章硬規則 #5）；快取讀回一律 `safeParse`，不合 schema 即刪除並視為 miss。
- 命中直接回傳並標 `cached: true`，**不呼叫 LLM、不重複寫入 `diagnoses`**（只記一筆輕量觸發稽核，`diagnosisTriggers` 保留 30 天）。
- 同簽章以 `ai-lock:<sig>`（具過期時間、`randomUUID` 鎖值、Lua compare-and-del 只刪自己的鎖）去重：同情境同時湧入多筆，**只有一筆真正打 LLM**，等待者搶到鎖後會**再查一次 cache** 才決定是否呼叫；啟動時驗證 `AI_DEDUPE_LOCK_SECONDS × 1000 ≥ AI_TIMEOUT_MS + 5000`（5 秒餘裕），確保鎖不會比 LLM 呼叫先過期。持鎖者逾時／崩潰不會讓後續永久卡死。
- **同一請求重跑不重打 LLM（012-lite）**：jobId 是一次診斷請求的身分，重試、stalled 重派與限流延後的再執行都產生同一個結果、同一筆 trigger、同一次 hit／miss。processor 開頭依序以 jobId 查 `ai-result:<jobId>`（LLM 成功後、寫庫前的暫存，1 小時）與 `diagnoses`，命中即只補做寫庫並回原結果；`diagnosisTriggers` 以 jobId unique＋upsert 每個 jobId 一筆；hit／miss 以 `SET ai-metric:<jobId> NX` 只計一次。MongoDB 拒寫 `diagnoses` 時以可重試的 `persist_failed` 收尾（「診斷結果無法寫入資料庫，請稍後重試」），重試只重做寫庫。
- **同簽章失敗不放大計費（012-lite）**：LLM 階段失敗時寫 `ai-fail:<sig>`（10 秒），同簽章的其他 job 在取鎖前與限流計數前看到它就直接拿到同一個錯誤、不打 LLM、不吃 `AI_RPM`；持鎖者成功寫快取時清除。2 個同簽章 job 在供應商持續失敗時由 6 次降到至多 4 次 LLM 呼叫。
- 寫入順序為**先 insert `diagnoses`（`jobId` unique）再寫 cache**：寫 cache 失敗而重試時，第二次 insert 撞 unique 即視為成功，不會出現「命中快取但診斷從未落庫」。

### ✅ 6. Schema 驗證的 AI 輸出 + LLM provider 抽象

- LLM 包在 `AiProvider` interface 後面（憲章硬規則 #4）：主邏輯只依賴 interface，換 provider 只改 adapter（目前預設為 Gemini `gemini-3.5-flash-lite`，SDK 為 `@google/genai`）。介面帶 `id`／`model`（進快取簽章）、`signal`（取消）、回傳 `finishReason`／`usage`，錯誤一律包成 `AiProviderError{retryable}`，不可重試者轉 BullMQ `UnrecoverableError`；thinking 依模型系列設定：`gemini-2.5-flash` 系列送 `thinkingBudget: 0`（關閉），3.x 以後的 `flash`／`flash-lite` 送 `thinkingLevel: MEDIUM`（它們不接受 `thinkingBudget: 0`），其餘不送。
- AI 回傳**必經** `DiagnosisResultSchema.parse()`（憲章硬規則 #6）；失敗走 `ai/error`，絕不把未驗證物件當結果。
- 診斷結果的結構、即時事件的型別，全部以 `packages/contracts` 的 **Zod schema 為單一來源**，型別由 `z.infer` 推導——不讓「驗證」與「型別」各寫一份而分歧。

### 📐 7. 契約優先的全棧型別安全

- `packages/contracts` 定義即時通道的訊息契約——`asyncapi.yaml`（`info.version` 1.4.0）共 **12 個 channel**（`machine/subscribe`、`machine/subscribed`、`machine/data`、`job/status`、`ai/token`、`ai/done`、`ai/error`、`ping`、`pong`、`system/connected`、`system/unauthorized`、`system/metrics`）——以及 `DiagnosisResultSchema`、`CreateDiagnosisBodySchema`（`POST /diagnoses`）、`DiagnosisLookupQuerySchema`／`DiagnosisLookupResponseSchema`（`GET /diagnoses/:jobId`，012-lite）、佇列常數與 `DiagnosisJobPayload`（不含 prompt 版本，改由 worker 自行管理），以及 api↔worker 經 BullMQ 傳遞的 `DiagnosisJobReturnValue`（`returnvalue`）與 `DiagnosisJobProgress`（progress 物件）——兩者從 Redis 讀回時在 api 端 `safeParse`。
- 需要 runtime 驗證的方向一律 Zod：客戶端控制訊息 `ClientControlMessageSchema`、`AiStreamEventSchema`（含 `attempt`）、`JobStatusSchema`、`WorkerMetricsSchema`；`machine/data` payload 為裸陣列、由 `isTelemetryPoint` 守衛逐點驗證（高頻路徑不逐筆 `safeParse`）。伺服器→客戶端的控制訊息（`SystemConnectedSchema`、`MachineSubscribedSchema`、`PongSchema`、`SystemUnauthorizedSchema`、`SystemMetricsSchema`）與 `TelemetryPointSchema` 也以 Zod 定義、型別由 `z.infer` 推導，供漂移測試做結構比對。
- web／api／worker 三端**共用同一份**契約，新增 event/payload 一律**先改契約再改各端**；`asyncapi.yaml` 以 Spectral 做契約 lint，另有 asyncapi↔Zod **漂移測試**（`packages/contracts/src/asyncapi-drift.test.ts`，以 Zod 4 內建 `z.toJSONSchema()` 轉出後逐一比對全部 12 則 message 的結構，含 `format`）防止兩份來源分岔。
- 全棧 strict TypeScript（`noUncheckedIndexedAccess`），避免 `any` 擴散。

### 🤖 8. 每機台狀態機的 Copilot Drawer

- `copilot.store` 以 `Map<machineId, CopilotJobState>` 維護**每台各自**的診斷狀態機，多台可並存進行；drawer 同一時間只呈現目前選取機台的那一份，切換選取即還原該台的呈現。
- 進度**純事件驅動**：progress 完全以 `job/status` 攜帶值為準（前端不合成假值），未帶值時 indeterminate。worker 把里程碑綁**真實處理階段**：`0` job active → `20` 組完 context → `40` 取鎖即將呼叫 LLM → `60` 首個 token → `80` 串流結束且 schema 解析成功 → `100` 寫庫/快取並發 `ai/done`。這些里程碑在 006 進一步於 active drawer 呈現為可見的**處理步驟清單**（待辦／進行中／已完成），旁列任務 meta：Queue `diagnosis`、Attempt `N / 3`（換輪時看得出串流為何重來；queue 自契約常數、attempt 取自串流事件）；concurrency 為 worker 端設定值 `WORKER_CONCURRENCY`，前端不顯示。（006 當時顯示 `queue` / `concurrency` / `attempts` 三項靜態值。）
- `jobId` 由前端產生，**送出 `POST /diagnoses` 之前**就先建立 pending 狀態，早於 HTTP 回應抵達的 `job/status`／`ai/*` 也對得上；同機台進行中的請求在前端去重，fetch 設 15 秒逾時；`ai/done` 在前端再過一次 schema 驗證。
- **012-lite 起的收斂規則**（取代本條下方 2.1.0 敘述中的「重連即標中斷」與「救回上限」兩點）：重連後任務維持「進行中」並顯示「已重新連線，正在取回診斷狀態…」，授權成功後 `GET /diagnoses/:jobId` 續接——completed 直接顯示結果（完成 meta 可見「重新連線後取回」、不作耗時對比基準）、failed 依錯誤分類文案、進行中改綁並繼續等待、404 →「連線中斷期間的診斷結果已無法取回，請重試」、409 `job_bound_elsewhere` →「這個診斷正由另一個視窗接收，請在該視窗查看或重試」、其他 →「連線中斷，請重試」。`completed` 不帶結果時 2 秒後先 GET 一次，GET 回 failed 依分類文案，其餘才轉「結果未送達」；轉「結果未送達」之後，同 jobId 的結果從三個來源中任一抵達畫面都會救回為完成——但實際送得到畫面的仍只限 api 綁定的 10 秒終態寬限內，重連後也不會主動替這種失敗取回（ADR-003 代理裁決第 55 條）。45 秒 watchdog 觸發時同樣先 GET。「嘗試 N / 3」改由 `job/status.attempt` 推進。
- （2.1.0 敘述）重連（新 `clientId`）即把該台進行中任務**標中斷 + 提供「重試」**（不用逾時偵測）；過期／亂序的舊 job 串流片段一律忽略，不覆蓋目前任務；`attempt` 換輪（或同一輪內 `seq` 回頭）時清空已累積的串流文字。收到 `job/status: completed` 後 2 秒仍等不到 `ai/done`（單調時鐘計時、不受系統時鐘調整影響；每秒檢查一次，實際 2–3 秒）即轉失敗，訊息「診斷已在後端完成，但結果未送達畫面，請重試」，串流標題為「原始串流」，沿用「重試」鈕；只有這種失敗允許同 jobId 遲到的 `ai/done` 把狀態救回完成——上限是後端完成後約 10 秒內（api 綁定寬限）且中間沒有重連——其他失敗一律忽略遲到事件。StreamingPanel 自動跟隨到底：每幀至多捲一次；只有捲到比程式上次捲動的位置更上方才算使用者上捲並停止跟隨，回到底部即恢復。StreamingPanel 不再逐 token 朗讀（a11y），< 1366px 的 bottom-sheet 以 dialog 語意呈現：閒置選台時為非 modal 單列，診斷進行中／完成才成為 modal＋focus trap。

### 🩺 9. let it crash + process 監督（007）

在 Feature 007 之前，`api`／`worker` 都是 host 上直開的 PowerShell 視窗跑 `tsx watch`，`uncaughtException`／`unhandledRejection` 只是 log 完繼續跑——Node 官方明言這時行程狀態已 not safe to resume，「log + 續跑」等於帶著未定義狀態硬撐。007 把這個語意整個翻轉：

- worker／api 對兩個致命事件掛全域 handler，記一則明確標示「致命」的訊息（含 stack）後**立即 `process.exit(1)`**、不嘗試優雅收尾——重建交給監督者，不靠行程自己「修復」。
- 監督者選擇**容器化**而非 pm2／systemd：dev 是 Windows，systemd 直接出局；pm2 只給 restart 卻不給環境隔離與可攜性，而 compose 裡本來就有 Redis／Mongo，worker 加入後整個系統收斂成一份 `docker-compose.yml`，Docker 內建的重啟指數退避即可當 crash-loop 防護，完整取捨見 [ADR-002](docs/adr-002-productionization-scope.md)。
- `restart: on-failure:5`：非零退出才重啟（`exit(0)` 優雅關閉不觸發），**連續失敗 5 次即停止**，避免熱迴圈打爆 LLM 額度與資料庫連線；`stop_grace_period` 依行程收尾需求分別設定（worker 45s 涵蓋 `AI_TIMEOUT_MS`、api 15s 只需關連線）；兩端行程內另有關閉總時限，比 grace 早幾秒自行 `exit(0)`，不被 SIGKILL（137）而讓 `on-failure` 誤判為崩潰：api 12 秒（stopProducer → flush → `app.close()`，兩支 relay 的 Redis 連線關閉各限 3 秒）、worker `AI_TIMEOUT_MS`＋10 秒（預設 40 秒）。逾時記 warn 後照樣 `exit(0)`。關閉中再收到訊號：第一次訊號後 1 秒內（< 1000 ms）的**同名**訊號視為重送、忽略並記 info（POSIX dev 的 watch 工具會把一次 Ctrl+C 送成兩次 SIGINT）；第 1000 ms 起的同名訊號、或任何不同名的訊號立即 `exit(0)`，exit 至多一次。
- `restart: on-failure` 只能偵測「行程死亡」，補不到「活著但卡住」——worker 因此每 10 秒寫一次**自身實例**的 `worker:heartbeat:<instanceId>`（TTL 30 秒；`instanceId` 預設為 hostname，容器內即 container id），容器 healthcheck 只讀自己那把 key 判定 unhealthy（僅示警不重啟），多副本時不會互相續命；watchdog 逾時亦會令 healthcheck 自身 `exit(1)`，避免探針卡死。
- 崩潰情境**可決定性重現**：worker 內建故障注入旗標，可在指定條件下觸發真實的 `unhandledRejection`／`uncaughtException` 路徑，用於驗收與 demo「崩潰自癒」——演練時 MUST 用 in-process kill（`docker exec <容器> pkill -KILL -f dist/main.js`），`docker kill` 是 daemon 端手動停止，會被 Docker 判定為非 failure 而**不**觸發 restart policy。

### 📦 10. 整棧容器化 + 單一入口（008）

008 把「只監督 worker」擴大成「三端都有部署形態」：api（Gateway）崩潰的後果其實更嚴重——所有 WebSocket 連線、訂閱表、`jobId` 路由同時蒸發，只監督 worker 等於保護了錯誤後果較輕的那一端。

- api／web 比照 007 容器化，收進同一份 `docker-compose.yml` 的 `demo` profile；`seed` 一次性服務先備妥示範資料、成功完成才啟動 api（`depends_on: condition: service_completed_successfully`），示範資料與服務啟動順序因此有保證。
- **瀏覽器只面對單一入口** `http://localhost:8080`：nginx 同時提供 web 靜態產物、並把 `/ws`、`/diagnoses` 同源反向代理至 `api:3000`——api **不對外暴露連接埠**，拓樸關鍵值（`API_PORT`、`REDIS_HOST`、`MONGO_URL`）一律由 compose `environment` 釘死，不受各 app `.env` 檔漂移影響。
- 開發模式（host 直跑，`dev-up.ps1`）與 demo 容器模式共用**同一份** `docker-compose.yml`，只以 profile 分組切換，不是兩份平行設定；兩者刻意不同時啟動（`redis`／`mongo` 為共用資料層，混跑會互相干擾）。
- `docker compose --profile demo down -v` 連同 volume 清除，重新 `up` 即回到初始狀態——demo 劇本因此**可重播**，不必擔心殘留狀態污染下一次展示。
- **運維加固（2026-09 審查修復）**：base image 一律「tag＋digest」雙釘（`node:26.15.1-alpine`（2026-12-26 由 22.23.4 升級）、`nginxinc/nginx-unprivileged:1.31.6-alpine`、`redis:7.4.12-alpine`、`mongo:7.0.50`）；建置用 BuildKit cache mount＋`pnpm fetch`＋`install --offline`，runtime image 不帶 packages 的 src／測試（`deploy --legacy` 產出的相依版本與 lockfile 一致，2026-09-27 乾淨 cache 實測，見「技術棧」部署列）；redis／mongo 加 healthcheck，api／worker／seed 以 `service_healthy` 等依賴真正可用；每個服務都有 `deploy.resources.limits` 與 json-file log 輪替（10MB × 3）；redis 設 `maxmemory 256mb`＋`noeviction`（BullMQ 要求）；web 改非 root 的 `nginx-unprivileged`，並加安全 header（CSP 等）、gzip 與靜態資源快取策略。

### 🔭 11. 可觀測性基線（009）

「這個專案本身是監控台，但它自己目前不可被監控」——009 把這句話收掉，範圍刻意壓在**基線**（結構化日誌 + 健康探針 + 指標入 log），不做 Prometheus／Grafana／OTel（理由見 [ADR-002 §7](docs/adr-002-productionization-scope.md)）。

- **結構化日誌**：api／worker／web 三端統一用 pino 輸出逐行 JSON（`LOG_LEVEL` 可調、`LOG_PRETTY` 於 dev 預設開、容器內一律釘 `false`），關鍵路徑帶關聯鍵（`jobId`／`machineId`）方便串接查詢；高頻路徑（`publishTelemetry` 與 telemetry 批次寫入）刻意**不**逐筆記錄，只在週期結算時輸出一則摘要，避免日誌本身變成新的高頻背壓源。祕密遮蔽集中在共用 logger：`formatters.log` 對整個 log 物件任意深度剝除 Redis 錯誤的 `command.args`（`AUTH` 指令帶密碼；`command` 只留 `{name}`、`args` 鍵整個移除，不輸出 `[redacted]` 字樣；child bindings（含 `setBindings` 與子代）同樣在交給 pino 前剝除，正常寫法下不會出現 `[redacted]`；陣列形狀的 `command` 只留命令名，字串形狀的 `command` 原樣輸出（已知限制）；舊版只有一層萬用 redact，兩層以上與陣列內的命令物件曾以明文輸出），api 的 Nest logger 收到 Error 時導到 `err` 鍵、並剝掉 body-parser 錯誤夾帶的請求本文；api 的 BullMQ producer `Queue` 掛有 `error` listener（節流 warn），Redis 認證失敗時密碼不會經 BullMQ 的 `console.error` 明文進 stderr。
- **`GET /healthz`**：免認證、不快取、每次請求即時探測（MUST NOT 回傳快取結果），二態回應——Redis 與 Mongo 皆連通回 `200 healthy`，任一失聯回 `503 unhealthy`，body 逐依賴列出 `status`／`latencyMs`／`error`；容器 healthcheck 即由它判定 api 是否就緒，各依賴探測獨立設逾時（`HEALTH_PROBE_TIMEOUT_MS`）避免一個依賴卡死拖垮整個探針。
- **關鍵指標週期入 log + 廣播**：api 每 `METRICS_INTERVAL_MS`（預設 60s）結算一次 queue 深度（waiting／active／failed）、WS 連線數，並以 `SCAN MATCH metrics:worker:*` 讀取各 worker 實例寫進 Redis 的快照（`metrics:worker:<instanceId>`：LLM latency 的 count／avg／p95/max（只統計完整回應的呼叫，截斷與安全攔截不計入）、cache 命中率），逐筆 schema 驗證、排除超過 2.5 個結算窗的舊快照（容忍漏寫一次）後合併（count／hits／misses 加總、avg 以 count 加權、p95 與 max 取最大——p95 為近似上界、命中率重算）成一份摘要，用**專屬 metrics logger**（`METRICS_LOG_LEVEL` 獨立於 `LOG_LEVEL`）輸出一則，同時以新事件 `system/metrics` 廣播給所有已連線 client——摘要本身是 **at-most-once**（單輪結算失敗即略過、下一輪恢復，不重送不補發），worker 缺席或快照過期則整體降級為 `worker: null`，不讓「讀不到」被誤讀成「等於 0」。
- **dev-only Metrics Panel**：web 端以 `VITE_METRICS_PANEL` 開關（dev 預設開、production build 預設關）呈現上述指標，唯讀、預設收合，訂閱同一條 `/ws` 連線收 `system/metrics`——不新增任何額外連線或輪詢。
- **有損寫入語意明文化**：順帶把兩項既有的「有損」設計決策寫清楚（telemetry 持久化——009 當時為 fire-and-forget，**已變更**為有上限 buffer＋每秒批次，現況見「[已宣告的取捨](#已宣告的取捨)」；errorlog 去重僅存於行程內記憶體），程式碼註解、README「[已宣告的取捨](#已宣告的取捨)」與 ADR-002 §6.4 三處指向同一份事實，不各自表述——這也是本專案「有損可以，未宣告的有損才是問題」原則的具體落地。

---

## 系統架構與資料流

```
                    ┌──────────────────────────── apps/web (Vue 3 + Pinia) ────────────────────────────┐
                    │  monitoring domain            ai-copilot domain                                   │
                    │  ┌────────────────────┐       ┌──────────────────────────┐                        │
                    │  │ useHighFrequencyWs │       │ copilot.store             │                        │
                    │  │  buffer + rAF flush│──────▶│ Map<machineId, JobState>  │                        │
                    │  │  onDiagnosisEvent ─┼──────▶│ copilotReducer (純函式)   │                        │
                    │  └─────────┬──────────┘       └──────────────────────────┘                        │
                    └────────────┼───────────────────────────────┬──────────────────────────────────────┘
             native ws  /ws  ▲   │ machine/data, job/status,      │  POST /diagnoses (socketId=clientId)
             (單一連線)       │   │ ai/token, ai/done, ai/error    ▼
    ┌───────────────────────┼───┴────────────────────────────────────────── apps/api (NestJS) ──────────┐
    │  MonitoringGateway (ws) │ ── mock telemetry producer (10–50ms) ──┐   JobsController                 │
    │   ├ 訂閱表 clientId→Set<machineId>   ├ 訂閱過濾（只推訂閱者）      │        │ enqueue                 │
    │   ├ heartbeat / 離線回收             └ 緩衝後每秒批次落地 ────────┼──┐     ▼                         │
    │   └ AiStreamRelay: 訂閱 ai-stream:*，Map<jobId,clientId> 轉發 ◀───┼──┼── BullMQ Queue (Redis)        │
    └──────────────────────────────────────────────────────────────────┼──┼──────────┬───────────────────┘
                                                                        │  │          │ consume
                     ┌──────── Redis ────────┐          ┌─────── MongoDB 7 ───────┐   ▼
                     │ BullMQ queue          │          │ telemetry (time-series, │  ┌──── apps/worker (獨立 process) ────┐
                     │ ai-cache:<sig>        │◀────────▶│   TTL 7d)               │  │ 1. 讀 Mongo 組 context            │
                     │ ai-lock:<sig> dedupe  │  cache   │ errorlogs (狀態轉換)    │◀─┤ 2. 查 ai-cache（命中即回）        │
                     │ Pub/Sub ai-stream:*   │◀─────────┤ maintenanceRecords(seed)│  │ 3. 取 ai-lock 去重                │
                     └───────────────────────┘  publish │ diagnoses / triggers    │◀─┤ 4. AiProvider streaming (Gemini)  │
                          token │ done │ error           └─────────────────────────┘  │ 5. DiagnosisResultSchema.parse()  │
                                │                                                     │ 6. 寫 Mongo + 快取 + 發 ai/done    │
                                └──────── publish 每個 token ─────────────────────────┤    （每 token publish 到 Pub/Sub） │
                                                                                      └────────────────────────────────────┘
```

**兩條流刻意分開**：機台生命週期 / job 狀態走 BullMQ QueueEvents，AI token 串流走 Redis Pub/Sub。前端則只有**一條** WebSocket 連線同時承載兩者，靠 composable 分流。

> 圖中 Redis 方塊只畫出資料流主角；Redis 實際承擔的全部職責（BullMQ、Pub/Sub、cache／lock、LLM 限流窗 `ai-rpm:*`、`worker:heartbeat:<id>`、`metrics:worker:<id>`）見下方「[資料模型](#資料模型)」的 Redis 表。

### 一次診斷走一遍（端到端）

以操作者對某台按下「**診斷**」為例，資料在多個進程間如此流動：

1. **web → api**：前端先以 `crypto.randomUUID()` 產生 `jobId` 並建立 pending 狀態，再帶當前 `socketId`（＝ WS `clientId`）呼叫 `POST /diagnoses`；`JobsController` 以 `CreateDiagnosisBodySchema` 驗證後只負責**綁定＋入列**並立即回 `jobId`，不做任何 long-running 工作（狀態碼見「[注意事項](#注意事項)」）。
2. **api → Redis**：任務進 BullMQ `diagnosis` queue（`attempts: 3`＋指數退避），由 worker 以 `WORKER_CONCURRENCY` 並行消化。
3. **worker 取件**：獨立 worker 消費任務，先讀 Mongo 組 context（近期遙測彙總、`errorlogs`、維修紀錄），再以「機台／嚴重度／錯誤類型／worker 的 `PROMPT_VERSION`／provider id＋`model`」組出**快取簽章**。
4. **cache before API**：命中 `ai-cache:<sig>` 直接回既有結果並標 `cached`；未命中則取 `ai-lock:<sig>` 去重，取到鎖後**再查一次 cache**，確認仍未命中才對 `ai-rpm:<分鐘>` 固定窗計數（超過 `AI_RPM` 即延後到下一窗），確保同情境只有一筆真的打 LLM、且只有真正的 LLM 呼叫吃額度。
5. **AiProvider streaming**：worker 透過 `AiProvider`（Gemini，`@google/genai`）串流生成，以 `AbortSignal` 控制逾時，**每個 token** 都帶 `attempt` `publish` 到 `ai-stream:<jobId>`（Redis Pub/Sub）。
6. **relay 轉發**：Gateway 訂閱 `ai-stream:*`，依 `Map<jobId, clientId>` 把 `ai/token` 逐段轉發到**發起診斷的那一條** WebSocket 連線。
7. **schema 驗證 + 落地**：串流結束後 worker 以 `DiagnosisResultSchema.parse()` 驗證（最終嘗試失敗才走 `ai/error`，非最終嘗試交 BullMQ 重試），成功則**先 insert `diagnoses`（`jobId` unique）再寫快取**，並發 `ai/done`。
8. **前端收斂**：drawer 依 `job/status` 進度里程碑推進步驟清單，收到 `ai/done` 後原地渲染結構化結果。

### 即時通道事件契約

單一 `/ws` 連線同時承載遙測與診斷，所有訊息型別以 `packages/contracts` 為單一來源。核心事件：

| 事件 | 方向 | 用途 |
| --- | --- | --- |
| `machine/subscribe` | web → api | 帶 token 與 machineIds 訂閱遙測（Zod 驗證：`machineIds` ≤ 50、每個 ≤ 64 字、token ≤ 512 字；與後端名冊取交集） |
| `machine/subscribed` | api → web | 訂閱成功回執（回報當前訂閱集合） |
| `machine/data` | api → web | **高頻**機台遙測資料點；payload 是**裸 `TelemetryPoint[]` 陣列**（無 `type` 包裝），前端以 `isTelemetryPoint` 逐點守衛後進 buffer、rAF 批次提交 |
| `job/status` | api → web | 診斷任務狀態（`waiting`／`active`／`completed`／`failed` + `progress`）；012-lite（契約 1.4.0）起另帶 optional `attempt`（＝`attemptsMade + 1`）、`execution`（＝`attemptsStarted`，重試、stalled 重派、限流延後都會遞增）、`reason`（開放字串，已知值 `"stalled"`）、`cached`；`completed` 帶通過 schema 的 `result` 與 `cached`，是**權威的完成訊號** |
| `ai/token` | api → web | **串流** AI token 區塊（`seq` 保序、逐段 append；帶 `attempt`，換輪或同輪 `seq` 未遞增（`seq <= 上一個 seq`）即清空） |
| `ai/done` | api → web | 最終診斷結果（含 `cached` 旗標、`attempt` 與通過驗證的 `result`；前端再驗一次 schema）。012-lite 起為 **best-effort**：同一 jobId 可能收到多次（再執行時重送相同結果）、也可能遺失（Pub/Sub at-most-once）；自寫 client 須以 jobId 去重、以第一個完成為準 |
| `ai/error` | api → web | AI 供應商／worker 錯誤（`code` + 可讀 `message` + `attempt`）；只在最終嘗試或不可重試時送出，api 對最終失敗另補一則 `worker_failed` 作安全網；空脈絡（無遙測／errorlog／維修紀錄）時 worker 不打 LLM、直接送 `no_context`；`diagnoses` 寫入失敗的最終嘗試送 `persist_failed`（012-lite） |
| `ping` / `pong` | 雙向 | 應用層心跳；web 連上即送第一次 ping、之後每 15 秒一次，ping 後 5 秒未回 `pong` 即視為斷線（含 15 秒心跳間隔，最長約 20 秒內偵測）、立即退避重連，並由 RTT 導出延遲 ms（伺服器端探活另用帶 nonce 的協定層 ping，不走此訊息）；送出緩衝超過 `WS_SEND_HIGH_WATER_BYTES` 時 pong 照回，client 送的協定層 ping frame 則不回應（`autoPong: false`）；入站 `ping` 與 `machine/subscribe` 合計受每連線 20 則／秒的速率上限 |
| `system/connected` | api → web | 連線確認並派發 `clientId`（重連即換新，用於收尾中斷任務） |
| `system/unauthorized` | api → web | 訂閱授權失敗（`WS_AUTH_SECRET` 不符）；前端 TopBar 顯示「未授權」chip，下次訂閱成功（`machine/subscribed`）自動消失。錯誤 token 計入違規（無法解析、schema 不符、超過入站速率同樣計入），累計 10 次以 `1008` 關閉 |
| `system/metrics` | api → web | **009**：週期廣播的營運指標摘要（queue 深度、WS 連線數、worker 端 LLM latency／cache 命中率），廣播給所有**已授權**連線（未設 `WS_AUTH_SECRET` 時即所有連線）、與訂閱的機台無關；供 dev-only Metrics Panel 消費。另有 optional `persist: { dropped, failed }`——api 啟動以來累計的歷史寫入遺失紀錄數與 `insertMany` 失敗批數（舊版 api 不帶，讀者須容忍缺席） |

> 所有 WS 訊息都以 `packages/contracts` 的 Zod schema 定義、型別由 `z.infer` 推導（憲章 Principle III）。需 runtime 驗證的 payload 在入口 `safeParse`——來自任意連線者的客戶端控制訊息（`ClientControlMessageSchema`：`ping`、`machine/subscribe`）、`DiagnosisResult`、`AiStreamEvent`、`JobStatus`、`WorkerMetrics`；伺服器→客戶端的純分派控制訊息（`pong`／`system/*`）與高頻的 `machine/data` 則只用 schema 做漂移比對，runtime 走手寫守衛或 `switch(type)` 分派。契約全貌另見 [`asyncapi.yaml`](asyncapi.yaml)（`info.version` 1.4.0，共 12 個 channel），並由 `asyncapi-drift.test.ts` 自動比對與 Zod 是否漂移。

**HTTP 端點**：`POST /diagnoses`（入列，見「佇列削峰與失敗韌性」）、`GET /diagnoses/:jobId?socketId=<uuid>[&previousSocketId=<uuid>]`（012-lite：讀結果並在重連時改綁）、`GET /healthz`。GET 的 query 與 200 回應以 `http.ts` 的 `DiagnosisLookupQuerySchema`／`DiagnosisLookupResponseSchema` 定義（以 `status` 區分 `completed`／`failed`／`waiting`／`active`，四種都帶 `jobId`；進行中回 `rebound: true` 表示之後的事件送到本連線）。查詢順序 BullMQ（`returnvalue`，保留 1 小時或至多 1000 筆、先到者；failed 保留 24 小時）→ MongoDB `diagnoses` → 404。授權模型是「jobId 即存取憑證」：`socketId` 必須是在線且已授權的連線；已完成的結果任何已授權連線都可讀；進行中的 job 只在原連線已離線、綁定不存在，或原連線等於 `previousSocketId`（同一分頁重連、舊連線還沒被心跳回收）時才改綁。回應碼見「注意事項」。

### 部署與監督拓撲（demo 容器模式，007–009）

上面兩張圖是「資料怎麼流」；這張圖是「這些行程實際跑在哪裡、崩潰了誰來救、健康狀態誰來看」——`docker compose --profile demo up -d --build` 起完之後的樣子：

```
瀏覽器（僅此一個對外入口）
        │  http://localhost:8080
        ▼
┌──────────── web 容器（nginx-unprivileged，容器內 :8080，restart:on-failure:5 監督）──────────┐
│  靜態產物（Vue build）＋ 同源反向代理：/ws、/diagnoses ──────────────────────┐               │
└────────────────────────────────────────────────────────────────────────────┼───────────────┘
                                                                               ▼  api:3000（不對外開埠）
┌──────────────────────── api 容器（NestJS，restart:on-failure:5，stop_grace 15s）─────────────┐
│  MonitoringGateway／JobsController／AiStreamRelay                   GET /healthz ◀── compose  │
│                                                                      healthcheck（30s 週期）   │
│  MetricsService：每 METRICS_INTERVAL_MS 讀 queue/ws/worker 快照      pino JSON 日誌 ──▶ stdout │
│  → 專屬 metrics logger 一則摘要 + 廣播 system/metrics                （容器 log driver 收集）  │
└───────────────┬───────────────────────────────────────────────────────────────────────────────┘
                 │ depends_on: seed 完成才啟動
    ┌────────────┴────────────┐         ┌──────────────────── worker 容器 ─────────────────────┐
    │ seed 一次性服務           │         │ (restart:on-failure:5，stop_grace 45s 涵蓋 AI 收尾)  │
    │ restart:"no"，備妥示範資料│         │ 每 10s 寫 worker:heartbeat:<id>（TTL 30s）──▶ Redis   │
    └────────────┬─────────────┘         │ healthcheck 讀 heartbeat 判定 unhealthy（僅示警）     │
                 │                       │ uncaughtException/unhandledRejection → log「致命」  │
                 ▼                       │  訊息 + exit(1)，重建交監督者（let it crash）         │
        ┌── Redis 7 ──┬── MongoDB 7 ──┐  │ pino JSON 日誌 ──▶ stdout                            │
        │ (共用資料層) │ (共用資料層)  │◀─┴────────────────────────────────────────────────────┘
        └─────────────┴───────────────┘
```

- **監督層**：三個長跑服務皆 `restart: on-failure:5`——Docker 內建指數退避重啟乾淨行程，連續失敗 5 次即停止（crash-loop 防護）；`docker kill` 屬 daemon 手動停止不觸發重啟，只有行程自身非零退出才算 failure，這是刻意的區分（演練「崩潰自癒」須用 in-process kill）。
- **健康層**：api 靠 `GET /healthz`（探 Redis／Mongo 連通性）、worker 靠自身實例的 Redis heartbeat key、web 靠入口位址是否有回應——三種判準對應三種「活著」的定義；redis（`redis-cli ping`）與 mongo（`mongosh` ping）也各有 healthcheck，api／worker／seed 以 `depends_on: condition: service_healthy` 等它們真正可用才啟動。`docker compose ps -a` 需四項（含一次性的 `seed`）全部就緒才算可 demo。
- **資源層**：每個服務都有 `deploy.resources.limits`（redis 384m／0.5 CPU、mongo 1g／1.0、api 512m／1.0、worker 512m／1.0、seed 256m／0.5、web 128m／0.5），json-file 日誌每服務 10MB × 3 輪替；redis `maxmemory 256mb` 且 `noeviction`——滿載時寫入報錯，而不是讓 BullMQ 的 key 被淘汰、job 靜默遺失。
- **可觀測層**：三端統一 pino JSON 落 stdout（由容器 log driver 收集，`docker compose logs` 可查），api 另外每個結算週期把 queue／連線數／worker 指標**廣播回前端**，是唯一會回流到瀏覽器的可觀測性訊號（其餘留在日誌層，供人工或未來的日誌集中系統查閱）。
- 開發模式（host 直跑，見下方「[快速開始](#快速開始)」）沒有這層監督與容器 healthcheck——行程崩潰後停在等待檔案變更，這是文件化的已知差異，不是 bug。

---

## 技術棧

| 層 | 選型 |
| --- | --- |
| **前端** | Vue 3.5（SFC, `<script setup>`）、Pinia 3、Tailwind CSS 3、lucide-vue-next、Vite 7 |
| **API / Gateway** | NestJS 11（Express 5）、原生 `ws`（掛 HTTP server，path `/ws`）、`@nestjs/bullmq` |
| **Worker** | 獨立 Node ESM process、BullMQ、`@google/genai`（Gemini，包在 `AiProvider` 後；原生 structured output） |
| **即時通道** | 原生 WebSocket（前後端）+ Redis Pub/Sub 跨進程 relay |
| **佇列 / 快取** | Redis 7（BullMQ queue、Pub/Sub、cache-aside＋dedupe lock、LLM 限流固定窗、worker heartbeat、worker 指標快照） |
| **資料庫** | MongoDB 7（telemetry time-series + TTL、errorlogs、maintenanceRecords、diagnoses） |
| **契約** | `packages/contracts`（Zod 4 單一來源，`z.infer` 推導型別）+ `asyncapi.yaml` |
| **可觀測性** | pino（結構化 JSON 日誌 + 專屬 metrics child logger）、`GET /healthz` 依賴探針、`system/metrics` 廣播 |
| **部署 / 監督** | Docker 多階段建置（BuildKit cache mount、`pnpm fetch`＋`install --offline`、`pnpm deploy --legacy --prod` 裁剪 workspace 依賴——pnpm 10 起非 injected workspace 須加 `--legacy`，否則 `ERR_PNPM_DEPLOY_NONINJECTED_WORKSPACE`；**2026-09-27 乾淨 cache 實測**：legacy deploy 仍依共用 lockfile 取版本，api image 內 139 個 production 套件名與 `pnpm-lock.yaml` 逐一相同、範圍內較新的 `ws`／`bullmq` 未被選入，第三輪審查另以模擬 builder 條件複驗 worker（91 個套件全在 lockfile、無 dev 依賴）；計數口徑與限制見指南 §15.6 運維段與 ADR-002 §6.5；它仍需 registry metadata（故用 `--prefer-offline`），升 pnpm 時需重驗；base image tag＋digest 雙釘）、`restart: on-failure:5`、redis／mongo healthcheck＋`service_healthy`、資源上限與 log 輪替、Redis heartbeat 存活探針（每實例一把）、`nginx-unprivileged`（web 容器內同源反代 `/ws`、`/diagnoses`，安全 header＋gzip） |
| **測試** | Vitest 4＋`@vitest/coverage-v8`（root `vitest.config.ts` 聚合五套件、不退步門檻）、真 Redis／Mongo 整合測試（`test:integration`）、跨 process e2e（`tests/e2e`＋`docker-compose.e2e.yml`，worker 換 fake `AiProvider`）、Stryker 變異測試（`test:mutation`，nightly）、happy-dom＋`@vue/test-utils` 元件測試 |
| **語言 / 工具鏈** | Node 26（`.nvmrc` 26.15.1，`engines >=26`）、strict TypeScript 5.9、pnpm workspace、ESLint 9、Vitest 4、vue-tsc 3、Spectral（contract lint） |
| **本機 infra** | Docker Compose：不帶分組起 Redis 7 + MongoDB 7（開發模式）；`demo` profile 起 api／worker／web／seed 全棧受監督容器 |

---

## 資料模型

**MongoDB 7**（`flow-gatekeeper` db；由 `apps/api` 落地／seed，worker 讀取組診斷 context）：

| Collection | 內容 | 備註 |
| --- | --- | --- |
| `telemetry` | 每個 tick 的機台遙測資料點 | **time-series** collection + TTL（`TELEMETRY_TTL_SECONDS`，預設 7 天）自動過期；collection 已存在時以 `collMod` 更新，改值重啟即生效 |
| `errorlogs` | 機台**狀態轉換**記錄（healthy↔warning↔critical） | 以「上一狀態」去重，只在轉換時寫一筆；TTL 30 天 |
| `maintenanceRecords` | 維修紀錄（seed 產生） | 診斷 context 的佐證來源之一 |
| `diagnoses` | 完成的結構化診斷結果 | 通過 `DiagnosisResultSchema` 才落地；快取命中不重複寫；`jobId` unique（重試冪等）。worker 寫；api 經 `GET /diagnoses/:jobId` **唯讀查詢**（BullMQ `returnvalue` 過期後的第二來源——`removeOnComplete` 為 1 小時或超過 1000 筆、先到者；api 不寫、不建索引）。快取命中的 job 不寫這裡，所以它的結果 1 小時後無法以 GET 取回 |
| `diagnosisTriggers` | 每次診斷觸發的輕量稽核 | 即使命中快取也記一筆（誰、何時、對哪台）；`jobId` unique＋upsert，**每個 jobId 一筆**（成功或最終失敗擇一，012-lite）；TTL 30 天 |

**Redis 7**（BullMQ／Pub/Sub／cache／lock／限流窗／heartbeat／指標；連線分兩類：BullMQ Worker／QueueEvents／subscriber 為 blocking 連線，其餘 command 連線斷線即失敗、不無限排隊）：

| 鍵 / 通道 | 用途 |
| --- | --- |
| BullMQ `diagnosis` queue | 診斷任務佇列（attempts + backoff；已不使用 BullMQ limiter） |
| `ai-cache:<sig>` | cache-aside 診斷結果（`AI_CACHE_TTL_SECONDS`；讀回 `safeParse`，不合 schema 即刪） |
| `ai-lock:<sig>` | 同簽章去重鎖（`AI_DEDUPE_LOCK_SECONDS`，具過期避免死鎖；`randomUUID` 鎖值＋Lua compare-and-del） |
| `ai-result:<jobId>` | LLM 成功後、`diagnoses` 寫入前的結果暫存（TTL 3600 秒，對齊 `removeOnComplete`；寫庫成功即刪；寫入失敗只 warn）——寫庫失敗的重試只重做寫庫、不重打 LLM（012-lite） |
| `ai-fail:<sig>` | 同簽章最近一次 LLM 階段失敗的負向標記 `{ code, message, jobId, at }`（TTL 10 秒；持鎖者成功寫快取時刪除）——同簽章其他 job 看到即直接失敗、不打 LLM（012-lite） |
| `ai-metric:<jobId>` | 快取 hit／miss 以 jobId 只計一次的標記（`SET NX`，TTL 86400 秒，對齊 `removeOnFail`）（012-lite） |
| `ai-rpm:<分鐘序號>` | LLM 呼叫固定窗計數（`INCR`，TTL 兩個窗長）；取鎖且 cache 未命中才計數，超過 `AI_RPM` 即延後 |
| `ai-stream:<jobId>` | Pub/Sub：worker 逐 token publish → Gateway 訂閱轉發到對應連線 |
| `worker:heartbeat:<instanceId>` | 每個 worker 實例各一把存活探針（每 10s 寫、TTL 30s；依處理槽進度判斷卡死），容器 healthcheck **只讀自己的**（007）；優雅關閉時主動刪除 |
| `metrics:worker:<instanceId>` | 每個 worker 實例的指標快照（LLM latency、cache 命中率；TTL 3 × `METRICS_INTERVAL_MS`）；api 以 `SCAN` 分頁＋`MGET` 讀取、排除超過 2.5 個結算窗的舊快照（容忍漏寫一次）後合併進 `system/metrics`（009）；優雅關閉時主動刪除，崩潰則靠 TTL＋讀取端過濾 |

> `instanceId` = `WORKER_INSTANCE_ID`，留空則用 `os.hostname()`（容器內即 container id，天然唯一）；只允許 `[A-Za-z0-9._-]`、最長 128。compose 內一律使用 hostname（`WORKER_INSTANCE_ID` 被釘為空字串）。

> 簽章 `<sig>` 由「機台／當前嚴重度／近期錯誤類型／`promptVersion`／provider id／`model`」組成——刻意**不含** timestamp 或過細欄位，才能讓「同機台同情境」穩定命中快取；含 `promptVersion`（取自 worker `ai/prompt.ts` 的 `PROMPT_VERSION`，與 prompt 內容同處，改 prompt 不會忘記升版）與 provider id／`model` 則避免換 prompt、供應商或模型後錯誤命中舊結果。

---

## 功能導覽（依 feature 逐一交付）

專案以 Spec Kit 逐 feature 開發，每條 feature 都有完整的 `spec / plan / tasks / checklist` 與量化驗收（`specs/00x-*/`）。

| # | Feature | 交付重點 |
| --- | --- | --- |
| **001** | [Monorepo 基礎、共用契約、本機 infra](specs/001-foundation-contracts/spec.md) | pnpm workspace 骨架、`packages/contracts`（001 當時 6 條通道事件 + `DiagnosisResultSchema`；現為 12 個 channel）、Docker Compose、祕密衛生與 CI 四道檢查 |
| **002** | [即時 Gateway、遙測產生器、MongoDB 歷史層](specs/002-gateway-telemetry/spec.md) | WebSocket Gateway（連線／訂閱／心跳／離線回收）、mock producer（10–50ms、healthy/warning/critical 週期尖峰）、訂閱過濾、time-series 落地 + TTL、errorlogs（狀態轉換去重）、維修紀錄 seed |
| **003** | [診斷任務佇列、AI 串流、Redis 快取](specs/003-bullmq-ai-streaming/spec.md) | `POST /diagnoses`、BullMQ（limiter/attempts/backoff；limiter 已於 2026-09 改為 worker 取鎖後的 Redis 固定窗）、獨立 worker、cache-aside + dedupe lock、`AiProvider` streaming、Pub/Sub relay、`DiagnosisResultSchema` 驗證、diagnoses 持久化 + 觸發稽核 |
| **004** | [前端高頻 WebSocket 監控台](specs/004-frontend-ws-gatekeeper/spec.md) | monitoring domain、`useHighFrequencyWs`（buffer + rAF 批次）、BackpressureBadge、機台卡片六態、指數退避重連、stale 標示、`selectedMachineId`、四 viewport 響應式 |
| **005** | [AI Copilot Drawer](specs/005-ai-copilot-drawer/spec.md) | `ai-copilot` domain、`Map<machineId>` 狀態機、逐段串流 + 游標、結構化結果五區塊、`Cached` badge、同機台去重、Retry、桌機常駐 / 手機 bottom-sheet、worker 進度里程碑細化 |
| **006** | [監控台前端保真補完（Monitoring Console Fidelity）](specs/006-monitoring-console-fidelity/spec.md) | 對齊當時的 design-spec／`refs`（013 起已退役，現況見 `apps/web/PRODUCT.md`、`apps/web/DESIGN.md`）把 004／005 漏做或未對齊的前端項補齊（**全前端-only、不動契約與後端**）：卡片保真（狀態文字徽章、warning 越界值染 amber 而邊框維持 subtle、遙測單位、`Ns ago` 相對時間戳）、**Fleet Health** 聚合面板（healthy／warning／critical／stale 計數 + 比例條）、**Event Stream** 狀態轉換事件列（去重、上限 50、前端衍生）、**TopBar**（pause／resume、connection 延遲 ms、search 實際過濾）、主區「Fleet monitor · N machines」標題列、sidebar 機台分組、Drawer active 任務 meta + 處理步驟清單 |
| **007** | [Worker 生產化與 process 監督](specs/007-worker-process-supervision/spec.md) | worker 容器化（多階段 Dockerfile）、崩潰語意由「log + 續跑」翻轉為 **let it crash**（`exit(1)`）交給 Docker `restart: on-failure` 監督重啟、Redis heartbeat key 偵測「活著但卡住」、可決定性重現的故障注入旗標、崩潰迴圈防護（連續 5 次失敗即停止重啟，避免熱迴圈打爆 LLM 額度） |
| **008** | [整棧容器化與一鍵 Demo](specs/008-fullstack-containerization/spec.md) | api／web 比照 007 容器化並收進 `demo` compose profile，nginx 反向代理 `/ws`、`/diagnoses` 至 api，瀏覽器**單一入口** `http://localhost:8080`；`seed` 一次性服務備妥示範資料；開發模式（host 直跑）零影響；乾淨收場（`down -v` 可重播） |
| **009** | [可觀測性基線](specs/009-observability-baseline/spec.md) | 三端補齊「監控台自己也該可被監控」的基線：pino 結構化 JSON 日誌（含關聯鍵）、`GET /healthz` 依賴狀態探針（Redis／Mongo 二態回應）、queue 深度／WS 連線數／LLM latency／cache 命中率等關鍵指標週期入 log、dev-only **Metrics Panel**（`VITE_METRICS_PANEL`，唯讀、預設收合，production build 預設關閉）、有損寫入語意明文化（見下方「[已宣告的取捨](#已宣告的取捨)」） |
| **1.1.0 維護**（2026-09，非 SDD） | [`CHANGELOG.md`](CHANGELOG.md)、指南 §15.6 | 四條維護分支：兩輪審查修復（第一輪 P0～P2、第二輪 Batch A～D）、技術棧升級（NestJS 11／Express 5、Vite 7、Zod 4、Pinia 3、Vitest 4、pnpm 10、`@google/genai`）、測試基礎建設（覆蓋率門檻、整合測試、e2e、變異測試）、契約升 1.2.0 與新增 `CHANGELOG.md`；第三輪審查報告與其修復留待 1.1.0 之後 |
| **013** | [UI 全面改版（實驗室玻璃與蝕刻刻度）](specs/013-ui-redesign/spec.md) | web 監控台整體換皮：三 stage 產線拓樸取代機台網格、背壓 strip（60 秒視窗合併比＋液柱刻度）、診斷串流漸進骨架與快取耗時對比、深淺雙主題、繁中文案、≥ 1366px 推擠式／< 1366px bottom-sheet 的 AI 診斷面板；視覺真實來源改為 `apps/web/PRODUCT.md`／`DESIGN.md` |
| **2.0.0 維護**（2026-10，非 SDD） | [`CHANGELOG.md`](CHANGELOG.md)、指南 §15.6 | 暫停鈕維持按下換字（中文「恢復」、拿掉 `aria-pressed`、暫停橫幅改 `role=status`）、預設模型改 `gemini-3.5-flash-lite`（3.x flash 送 `thinkingLevel: MEDIUM`、輸出上限預設 4096）、demo 影片重錄與錄影劇本 `record-demo.cjs`；第三輪審查報告（`docs/20260927-research-review03.md`）已併入，其修復見下一列 |
| **012** | [串流韌性（012-lite，Stream Resilience）](specs/012-stream-resilience/spec.md) | 完成改以 BullMQ `returnvalue` 為權威（`job/status: completed` 帶結果、`ai/done` 降為 best-effort）、新增 `GET /diagnoses/:jobId` 與重連續接（`JobRoutingRegistry` rebind）、BullMQ lock 15／5／2＋keepalive 讓 worker 崩潰後最長約 35 秒無事件、jobId 冪等與同簽章失敗負向標記；契約 1.4.0。變更見 [`CHANGELOG.md`](CHANGELOG.md) `[Unreleased]`，藍圖與落地摘要見指南 §15.7、設計見 [ADR-003](docs/adr-003-completion-semantics.md) |
| **2.1.0 維護**（2026-10-18，非 SDD） | [`CHANGELOG.md`](CHANGELOG.md)、指南 §15.6 | 第三輪審查 quick-fix：P1 Redis 密碼外洩、日誌全深度遮蔽、HTTP 錯誤回應與 16 kb 上限、Gateway 入站限速與協定層 ping、worker 終態事件順序、關閉總時限、web 結果未送達收尾、覆蓋率門檻 89／85；契約升 1.3.0 |

---

## Monorepo 結構

```
flow-gatekeeper/
├── apps/
│   ├── api/           # NestJS：WebSocket Gateway、mock producer、POST /diagnoses、Pub/Sub relay、
│   │   │               #   MetricsService、GET /healthz、seed
│   │   ├── Dockerfile           # ← 多階段建置（008）：pnpm deploy --legacy --prod 裁剪 workspace 依賴（pnpm 10 需 --legacy；實測仍依 lockfile 版本）
│   │   ├── .env.example        # ← host 直跑（軌道 A）的 env 範本（複製成 apps/api/.env）
│   │   └── .env.demo.example   # ← demo 容器（軌道 B）的 env 範本（複製成 apps/api/.env.demo）
│   ├── worker/        # 獨立 process：BullMQ consumer、cache/dedupe、AiProvider(Gemini) streaming、
│   │   │               #   heartbeat、let-it-crash 致命守門
│   │   ├── Dockerfile           # ← 多階段建置（007）；第二進入點 dist/healthcheck.js 供容器 healthcheck
│   │   └── .env.example   # ← worker 專屬 env 範本（GEMINI_API_KEY 只在這；複製成 apps/worker/.env）
│   └── web/           # Vue 3 + Pinia：monitoring / ai-copilot domains、雙主題 token（src/styles/theme.css）、
│       │               #   dev-only MetricsPanel（VITE_METRICS_PANEL）
│       ├── Dockerfile          # ← 建置靜態產物 + nginx 同源反代 /ws、/diagnoses（008）
│       ├── PRODUCT.md          # 產品定位與介面約束（視覺真實來源之一，impeccable 工件）
│       ├── DESIGN.md           # 雙主題 token 與元件規格（視覺真實來源之一，impeccable 工件）
│       ├── design/             # design-spec.md（2026-10 已退役，保留全文作歷史；refs/ 已移除）
│       ├── scripts/screenshots.cjs  # 截圖劇本（playwright-core）：--viewports 版面驗收、--readme 產出 docs/screenshots/
│       ├── scripts/record-demo.cjs  # demo 錄影劇本（playwright-core＋ffmpeg）：產出 docs/demo/ 的影片與海報
│       ├── scripts/lib/browser.cjs  # 兩支劇本共用：Chromium 尋找、面板狀態 chip 對照
│       └── .env.example        # ← 選用：僅 VITE_METRICS_PANEL 開關（複製成 apps/web/.env）
├── packages/
│   ├── contracts/     # Zod schema 單一來源（events / DiagnosisResult / job payload / SystemMetrics）
│   │                   #   → z.infer 型別
│   └── shared/        # 跨端共用工具（遙測門檻等）＋ @flow-gatekeeper/shared/logging 子路徑（pino 等級／間隔解析、日誌節流器）
├── tests/
│   └── e2e/           # 跨 process e2e（@flow-gatekeeper/e2e）：起 compose 全棧 + fake AiProvider，見 tests/e2e/README.md
├── specs/             # 001–009 每條 feature 的 spec / plan / tasks / checklist
├── docs/              # ADR、SDD 完整實作指南、design-spec（v0.3 歷史起點，已退役）、demo 影片與截圖
├── scripts/           # dev-up.ps1（一鍵起全棧）、demo-reset.ps1（清 AI 快取）
├── asyncapi.yaml      # 即時通道契約（Spectral lint；info.version 1.4.0）
├── CHANGELOG.md       # 產品版本（2.1.0）與 asyncapi 契約版本的變更紀錄與版本策略
├── docker-compose.yml # Redis 7 + MongoDB 7（不帶分組）＋ demo profile：api/worker/web/seed 全棧受監督容器
├── docker-compose.e2e.yml # 只給 tests/e2e 用的 override（獨立專案名、18080、AI_PROVIDER=fake）
├── vitest.config.ts   # 只給 test:coverage：test.projects 聚合五個套件、合併覆蓋率與門檻
├── stryker.config.mjs # 變異測試（test:mutation）範圍與門檻
├── .env.example       # 環境設定「總覽指引」（非載入檔；指向各 app 的 .env.example）
├── .nvmrc             # Node 版本單一來源（22）；CI、engines 與 Dockerfile 對齊
└── .specify/memory/   # 專案憲章 constitution.md（工程原則單一來源）
```

---

## 快速開始

> 環境為 **Windows / PowerShell**；套件管理用 **pnpm workspace**。

有**兩種啟動軌道**，用途不同、前置需求不同、各自成段——依你的目的擇一：

| 軌道 | 適合誰 | 前置需求 | 入口 |
| --- | --- | --- | --- |
| **開發模式** | 日常改 code、要熱重載的開發者 | Node 26（`.nvmrc`）、pnpm 10（`corepack enable`（Node 25 起須先 `npm install -g corepack`），版本依 `packageManager`）、Docker Desktop | web `http://localhost:5173` |
| **一鍵 demo（全棧容器）** | 拿到 repo 想最快看到系統跑起來的展示者／評估者 | **只需** Docker Desktop + 此 repo + 填妥兩份設定範本 | 單一入口 `http://localhost:8080` |

> 兩軌**不要同時啟動**——`redis`／`mongo` 為兩模式共用，資料層會互相干擾（詳見下方「執行模式」的注意事項）。

### 軌道 A — 開發模式（日常開發，熱重載）

**前置需求**：Node.js 26（版本以 repo 根的 `.nvmrc` 為準，root `engines` 要求 `>=26`；用 nvm／fnm 可直接讀它）、pnpm 10（`packageManager` 釘選 `pnpm@10.34.5`）、Docker Desktop（跑 Redis 7 + MongoDB 7）、一組 Gemini API key（選用，僅診斷會用到；留空也能跑，見「[注意事項](#注意事項)」）。

> PATH 上沒有 `pnpm` 時，先執行一次 `npm install -g corepack` 再 `corepack enable`（Node 25 起不再內附 corepack；依 root `package.json` 的 `packageManager` 取得對應 pnpm）。`corepack pnpm <指令>` 只適用於**單一套件**指令（如 `corepack pnpm --filter @flow-gatekeeper/api test`、`corepack pnpm -r test`）；root 的 `check`／`check:coverage`／`lint`／`typecheck`／`test`／`build`／`test:e2e` 內部會再呼叫 `pnpm`，而 pnpm 執行 script 時**不會**把自己加進 PATH，未 `corepack enable` 時會以「`pnpm` 不是內部或外部命令」失敗——此時改用 `corepack pnpm -r <script>`（`test:e2e` 則用 `corepack pnpm --filter @flow-gatekeeper/e2e test:e2e`），或先 `corepack enable`。`test:coverage`（直接呼叫 `vitest`）與 `test:mutation`（直接呼叫 `stryker`）不經裸 `pnpm`，`corepack pnpm test:coverage` 即可。`scripts/dev-up.ps1` 同樣呼叫裸 `pnpm`，執行前也要先 `corepack enable`。

```powershell
# 1) 安裝所有 workspace（乾淨 clone 不需先 build packages：typecheck／test／worker、web dev 經 exports 的
#    development condition 直接吃 packages/*/src）
npm install -g corepack; corepack enable   # 只需一次；已有 pnpm 可略過
pnpm install

# 2) 準備環境變數 —— env 是「每個 app 各一份」，不是根目錄一份（根 .env 不會被讀取）
Copy-Item apps/api/.env.example    apps/api/.env
Copy-Item apps/worker/.env.example apps/worker/.env
Copy-Item apps/web/.env.example    apps/web/.env   # 選用：只含 VITE_METRICS_PANEL 開關
#   → 編輯 apps/worker/.env，填入 GEMINI_API_KEY（僅 worker 需要；api/web 不需要；留空則診斷立即失敗、其餘照常）
#   → 本機 live 驗收把 apps/api/.env 的 WS_AUTH_SECRET 留空，前端才能以空 token 訂閱
#   → apps/web/.env 只有 dev 指標面板開關（VITE_METRICS_PANEL），前端仍不持有任何祕密；
#     不建也行——dev 模式下面板預設就是開的

# 3) 起本機 infra（Redis + MongoDB）
docker compose up -d

# 4) 一鍵起 host 端全棧：seed → api → worker → web（各開一個 PowerShell 視窗，方便分開看 log）
./scripts/dev-up.ps1
#   已 seed 過可加 -SkipSeed
#   新環境若被 PowerShell ExecutionPolicy（預設 Restricted）擋下：powershell -ExecutionPolicy Bypass -File .\scripts\dev-up.ps1

# 5) 開瀏覽器
#   web → http://localhost:5173   （api → http://localhost:3000，ws 在 /ws）
```

Demo 前若想「清 AI 快取讓首次診斷看得到逐字串流」，另外單獨執行 `./scripts/demo-reset.ps1`（與啟動分開、職責清楚）。

**開發模式三端的熱重載差異**（packages 改動何時生效）：

| app | dev 指令 | 改 `packages/contracts`／`shared` 後 |
| --- | --- | --- |
| worker | `tsx watch --conditions=development` | 即時生效（直接吃 packages `src`） |
| web | `vite` | 即時生效（Vite 依 development condition 解析 packages `src`） |
| api | `start:dev`：先以 `tsc` build contracts／shared，再 `nest start --watch` | **不會**自動生效——api watch 吃的是 packages 的 `dist`，改完 packages 需**重跑** `pnpm --filter api start:dev`（或重開 `dev-up.ps1` 的 api 視窗） |

### 軌道 B — 一鍵 demo（全棧容器，單一入口）

**前置需求**：**只需**容器執行環境（Docker Desktop，需 Docker Engine 25+／Compose 2.20.2+：BuildKit 預設開啟，且 compose 用到 healthcheck `start_interval`，更舊的 Engine 不認得此鍵）、此 repo、依範本填妥的祕密——**不需**安裝 Node 或 pnpm。

```powershell
# 1) 準備設定範本（demo 容器讀 apps/api/.env.demo，與 host 軌道 A 的 apps/api/.env 刻意分開，
#    避免 dev 的 WS_AUTH_SECRET／API_PORT 滲入 demo；apps/api/.env.demo 可全用預設值）
Copy-Item apps/api/.env.demo.example apps/api/.env.demo
Copy-Item apps/worker/.env.example   apps/worker/.env
#   → 編輯 apps/worker/.env，填入 GEMINI_API_KEY
#   → 沒有 Gemini 帳號也能跑：遙測與背壓比值照常，只有 AI 診斷會失敗並指名金鑰（見下方「祕密缺漏」）
#   → 選用：要啟用 Redis 認證，在 repo 根目錄建一個 .env 寫 REDIS_PASSWORD=<值>（compose 會讀它），
#     並在 apps/api/.env.demo 與 apps/worker/.env 填同一個值（三處一致，見「注意事項」）

# 2) 一道指令起完整系統（seed → api → worker → web，全為受監督容器）
docker compose --profile demo up -d --build
#   ⚠ 首次啟動需建置三個映像，視網路與機器約需數分鐘——這是預期行為，不是卡住
#   ⚠ Dockerfile 使用 RUN --mount=type=cache，需 BuildKit；舊版 Docker 請先設 $env:DOCKER_BUILDKIT=1
#   → 對外入口仍是 8080（web 容器內改由非 root 的 nginx 監聽 8080），預設只綁 127.0.0.1；
#     要讓同網段其他機器連進來示範，先 $env:WEB_BIND="0.0.0.0"（或寫進 repo 根 .env）再 up（見「注意事項」）

# 3) 判讀「全部就緒」（見下），然後開單一入口
#   http://localhost:8080
```

**判讀「全部就緒」**（複合訊號——單一服務健康不代表可 demo）：

```powershell
docker compose ps -a      # -a 不可省：seed 完成後即 exited，預設不列出
```

四項全部成立才算就緒：

| 服務 | 就緒的樣子 | 未就緒代表 |
| --- | --- | --- |
| `seed` | `Exited (0)` | 非 0 → 示範資料備妥失敗，api 不會啟動 |
| `api` | `Up (healthy)` | `start_period` 30s 內顯示 `starting` 屬正常；逾時未 healthy → `/ws` 未可服務 |
| `worker` | `Up (healthy)` | heartbeat 未更新 |
| `web` | `Up (healthy)` | 入口位址無回應；api 未 healthy 時 web 不會啟動（`depends_on: service_healthy`），`up` 會報 dependency failed |

**停止／重設**：

```powershell
docker compose --profile demo down       # 乾淨收場（各服務依寬限期收尾，不留孤兒行程）
docker compose --profile demo down -v    # 連同資料清除的重設（清 volume）→ 再 up 即回初始狀態、劇本可重跑
```

### 全域檢查（契約 lint + typecheck + lint + test）

```powershell
pnpm check
pnpm check:coverage  # 同 check，但以 test:coverage 取代 test（合併覆蓋率 + 不退步門檻；CI 走這條）
pnpm build   # 選用：走一次 production 建置路徑（packages build → apps 依 dist 編譯），CI 最後一步也會跑
```

整合測試（真 Redis／Mongo）、跨 process e2e 與變異測試不在 `pnpm check` 內，指令與前置見「[測試與品質門檻](#測試與品質門檻)」。

### 截圖劇本（選用：README 截圖與版面驗收）

`apps/web/scripts/screenshots.cjs` 以瀏覽器操作正在跑的監控台並截圖，有兩種用法。它需要先起好軌道 A（或以 `--url` 指向軌道 B 的 `http://localhost:8080/`），手動執行、不進 CI；`pnpm check`、`pnpm build` 與 demo 容器都不需要瀏覽器。

- **`playwright-core`** 是 `apps/web` 的 devDependency（`~1.64.1`），隨 `pnpm install` 安裝；它**不下載瀏覽器**，只驅動本機已安裝的 Chromium。
- **Chromium 路徑**（依腳本現狀的尋找順序）：
  1. 環境變數 `PLAYWRIGHT_CHROMIUM`：可執行檔的絕對路徑（chrome 或 chrome-headless-shell），指到不存在的檔案會直接報錯。
  2. 未設定時，在 `PLAYWRIGHT_BROWSERS_PATH`（設為 `0` 時略過）與預設的 ms-playwright 目錄（Windows `%LOCALAPPDATA%\ms-playwright`、macOS `~/Library/Caches/ms-playwright`、Linux `~/.cache/ms-playwright`）下找 `chromium_headless_shell-<revision>` 與 `chromium-<revision>`，取 revision 最新者，同 revision 時 headless shell 優先。
  3. 目前以 `chromium_headless_shell-1243`（Chrome 153）實測；`playwright-core` 1.64.1 對應的 revision 是 1248，目錄裡有哪個就用哪個。
  4. 都找不到時印出安裝指引並以非 0 結束：執行一次 `pnpm --filter web exec playwright-core install chromium-headless-shell`，或設定 `PLAYWRIGHT_CHROMIUM` 指向既有的瀏覽器。

```powershell
# 選用：指定瀏覽器（未設定時自動尋找 ms-playwright 目錄）
$env:PLAYWRIGHT_CHROMIUM = "$env:LOCALAPPDATA\ms-playwright\chromium_headless_shell-1243\chrome-headless-shell-win64\chrome-headless-shell.exe"

# --viewports：五個驗收 viewport（1366×768、1440×900、1024×768、768×1024、390×844）× 淺色／深色 × AI 診斷面板展開，
#   共 10 張，輸出到 apps/web/.screenshots/（不入 git）；每張另存 .json，量測 hover、選取、嚴重脈動、搜尋過濾前後的
#   卡片與 stage 欄 rect，有差值或橫向溢出即以 exit 1 結束（版面位移驗收）
node apps/web/scripts/screenshots.cjs --viewports

# --readme：README「功能逐項展示」的 14 張（12 張淺色功能截圖＋ dark-theme ＋ topology），輸出到 docs/screenshots/，約 1.5–3 分鐘（視嚴重尖峰的時機）
./scripts/demo-reset.ps1                       # 先清 AI 快取，第一次診斷才拍得到串流骨架
node apps/web/scripts/screenshots.cjs --readme

# 其他選項：--url、--out、--settle、--search、--no-fail（--viewports 另有 --pulse-wait、--only）；完整說明見 --help
node apps/web/scripts/screenshots.cjs --help
```

`--readme` 的注意事項：worker 需有效的 `GEMINI_API_KEY`（整輪只真正呼叫一次 LLM，其餘命中快取）；「斷線」與「失敗」兩張由劇本在自己的瀏覽器分頁內攔截 `/ws` 與 `POST /diagnoses` 重現，不必關掉 api，也不影響其他連線。拍不到的截圖（例如快取沒清、第一次診斷就命中）不寫檔、保留舊檔，結束時列出缺漏並以 exit 1 結束。量測期間避免同時修改 `apps/web/src`，Vite HMR 會讓 `--viewports` 的差值無法判讀。

**demo 影片**（`apps/web/scripts/record-demo.cjs`）：依上方「[端到端操作 Demo](#端到端操作-demo實機錄影)」的劇本表一鏡到底錄 1440×900，輸出 `docs/demo/flow-gatekeeper-demo.mp4` 與海報（快取命中後的最後一格）。以 CDP 逐格擷取 JPEG、再用 ffmpeg 轉 30fps H.264（比 Playwright 內建錄影的即時 VP8 清楚）；headless 沒有游標，劇本只在錄影頁面注入假游標、不動產品程式碼。開錄前量 `press-02` 的尖峰週期，讓尖峰落在鏡頭第 2 秒、兩次診斷都在回到正常後送出（第二次才會命中快取）。Chromium 的尋找規則與截圖劇本相同（共用 `apps/web/scripts/lib/browser.cjs`）。需要含 **libx264** 的 ffmpeg（Playwright 自帶的只有 VP8），以 `--ffmpeg` 或環境變數 `FFMPEG` 指定，Windows 可下載 [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) 的 essentials 建置解壓即用。對齊失準（尖峰週期量不出來、第一格晚於鏡頭 0 秒）時在呼叫 LLM 之前中止；第一次診斷就命中快取、或第二次沒命中時也中止。影片在暫存目錄編碼完成才覆寫 `docs/demo/`；覆寫失敗（例如影片正被播放器開著）時保留暫存成品並印出路徑，手動複製即可、不必重錄。劇本不自動重試（避免多打 LLM）。

```powershell
docker compose --profile demo up -d --build    # 對一鍵 demo 容器錄（預設 --url http://localhost:8080/）
./scripts/demo-reset.ps1
node apps/web/scripts/record-demo.cjs --ffmpeg C:\tools\ffmpeg\bin\ffmpeg.exe   # 約 1 分鐘（含 20 秒暖機與對齊尖峰），呼叫 LLM 一次
```

---

## 執行模式：開發模式與一鍵 demo

系統有兩種執行形態，以**同一份** `docker-compose.yml` 的 profile 分組切換（單一真實來源；開發模式不帶分組，全棧 demo 掛 `demo` 分組，涵蓋 web／api／worker／seed 三端加一次性服務）：

| 模式 | 使用情境 | 執行方式 | 崩潰後的行為 |
| --- | --- | --- | --- |
| **開發模式**（不帶分組） | 日常開發、熱重載 | app 於 host 直跑（`dev-up.ps1`：`tsx watch`／`nest start --watch`／`vite`） | 行程結束後停在**等待檔案變更**，不自動重啟（無監督者，已知且刻意的差異） |
| **一鍵 demo**（`demo` 分組） | demo、評估、貼近生產情境 | 三端皆 Docker 容器＋`restart: on-failure:5` | 監督者自動以乾淨行程重啟（指數退避）；連續失敗 5 次後停止 |

> Feature 008 起：`demo` 分組涵蓋全棧三端（不再只是 worker）；api（Gateway）與 web 一併容器化，瀏覽器只面對單一入口 `http://localhost:8080`（nginx 同源反代 `/ws`、`/diagnoses` 至 api，api 不對外暴露埠）。

### 指令對照

| 情境 | 指令 |
| --- | --- |
| 開發模式（零變化） | `docker compose up -d`（只起 infra）→ `./scripts/dev-up.ps1` |
| 一鍵 demo 啟動 | `docker compose --profile demo up -d --build`（單一入口 `http://localhost:8080`） |
| 判讀全部就緒 | `docker compose ps -a`（`-a` 不可省——seed 完成後即 exited）→ seed `Exited (0)`＋api／web／worker `Up (healthy)` 四項全成立 |
| 乾淨停止 | `docker compose --profile demo down` |
| 連同資料清除的重設 | `docker compose --profile demo down -v`（清 volume）→ 再 `up` 回初始狀態 |
| 單獨起某一端 | `docker compose --profile demo up -d worker`（指名服務；分組不影響指名） |
| 健康／重啟狀態查詢 | `docker inspect --format "{{.RestartCount}} {{.State.Status}} {{.State.Health.Status}}" <容器名>` |
| 記錄判讀 | `docker compose logs --timestamps <服務名>` |

### 崩潰迴圈防護（達重試上限停止與復原）

api 或 worker 連續快速失敗（如設定錯誤導致啟動即崩潰）時，Docker 內建的重啟退避會讓間隔逐次遞增（100ms 起翻倍），連續失敗 **5 次**（`restart: on-failure:5`）後**停止重啟**——避免熱迴圈打爆 LLM 額度與資料庫連線。

- **判讀「已達上限停止」**（展示者看到的症狀是「web 入口正常載入、但即時通道／診斷連不上」）：
  ```powershell
  docker compose ps -a               # 該服務顯示 Exited，不再自動拉起
  docker inspect --format "{{.RestartCount}} {{.State.Status}}" <容器名>   # 預期 5 exited
  docker compose logs <服務名>       # 看崩潰原因
  ```
- **復原手段**：先排除故障根因，再 `docker compose --profile demo up -d <服務名>` 重新拉起（重建容器並歸零重試計數）。注意：Docker 的失敗計數只在重新 `up`／`start` 時歸零——容器穩定運行超過 10 秒只會把**重啟退避間隔**歸零，不會清掉累計次數，長跑 demo 累積 5 次崩潰仍會停下。另外 Docker 引擎或主機重開後只有 `unless-stopped` 的 redis／mongo 會自動回來，api／worker／web 是 `on-failure` 且優雅關閉為退出碼 0，**不會**自動回來，請重跑 `docker compose --profile demo up -d`。
- **worker 致命注入演練（`WORKER_CHAOS`）在容器內需另設 `WORKER_CHAOS_ALLOW_IN_PRODUCTION=true`**：worker 映像內建 `NODE_ENV=production`，chaos 守衛在 production 預設拒絕武裝（只記一則 error）。演練時於 `apps/worker/.env` 同時設 `WORKER_CHAOS=uncaught`（或 `rejection`）、`WORKER_CHAOS_AT=job`（或 `startup`）與 `WORKER_CHAOS_ALLOW_IN_PRODUCTION=true`，`docker compose --profile demo up -d worker` 重建；**演練後三個變數都清空**再重建。劇本見指南 §16.3 第 5 列與 `specs/007-worker-process-supervision/quickstart.md` 場景 3／4；變數語意見下方「環境變數」表。
- **要演練「崩潰自癒」給人看**：MUST 用 **in-process kill** 觸發真實崩潰——`docker exec <api 容器名> pkill -KILL -f "dist/main.js"`。**不要用 `docker kill <容器>`**：那是「經 daemon 對容器下的手動停止」，Docker 會抑制所有 restart policy，容器停在 `exited` 不會自動重啟（只有行程自身非零退出才算 failure）。

### 注意事項

- **兩模式擇一運行、不要混跑**：`redis`／`mongo` 為兩模式共用，同時啟動兩模式會使資料層互相干擾、演練與驗收不可判讀（8080 與 5173 雖不互撞，但那不是安全的理由）。切換時先 `docker compose --profile demo down` 再走另一軌。
- **Redis／Mongo 只綁 `127.0.0.1`**：`docker-compose.yml` 把 `6379`／`27017` 發佈在 `127.0.0.1`，同網段其他主機連不到（兩者預設皆無認證）。
- **demo 入口 8080 預設也只綁 `127.0.0.1`**：demo 無認證（`.env.demo` 的 `WS_AUTH_SECRET`／`WS_ALLOWED_ORIGINS` 刻意留空），綁所有介面等於把監控台與會打 LLM 的 `POST /diagnoses` 交給同網段任何人。要對外示範時在 host shell 或 repo 根 `.env` 設 `WEB_BIND=0.0.0.0` 再 `up`；示範完移除。nginx 另對 `/diagnoses` 以來源 IP 限流（每分鐘 10 次、可瞬間多 5 次，超過回 `429`），作為無認證時的配額煞車。注意「來源 IP」是 nginx 看到的位址：Docker Desktop（Windows／macOS）或啟用 userland-proxy 時，所有連線的來源都是 docker gateway，實際上是**全體共用同一個 10 r/m 桶**——`WEB_BIND=0.0.0.0` 多人同時示範會互相卡到 429；只有 Linux 直連（iptables DNAT、保留原始來源 IP）時才是真正的每 IP 限流。`/ws` 另有 `limit_conn` 每來源同時 20 條連線，同樣在 Docker Desktop 下是全體共用——多人示範（每個分頁一條連線）超過 20 條時新連線會被拒。`GET /diagnoses/:jobId`（012-lite）走**獨立的** `diag_read` 桶（regex location `location ~ "^/diagnoses/[0-9a-fA-F-]{36}$"`（regex 含 `{36}`，nginx 設定中 MUST 整段加雙引號，否則 nginx 拒絕啟動），每來源 60 r/m、burst 10、超限 `429`），不與 POST 的 10 r/m 桶互搶：5 台同時重連續接加上退路 GET，不會擠掉使用者接著按的「重試」POST；同樣受 Docker Desktop 全體共用一桶的限制。
- **infra 自動回復**：redis／mongo 為 `restart: unless-stopped`——被 OOM kill 或意外退出會自動拉起，手動 `docker compose stop` 則維持停止（故障演練不受影響）。web 以 `service_healthy` 等 api 就緒才啟動。
- **啟用 Redis 認證（選用）**：在 repo **根目錄 `.env`** 設 `REDIS_PASSWORD=<值>`——compose 讀它並以 `--requirepass` 啟動 redis，redis 健康探針以 `REDISCLI_AUTH` 同步帶密碼；兩種模式（開發模式的 `docker compose up -d` 與 demo）都適用。啟用後 **api 與 worker 都讀 `REDIS_PASSWORD`**，`apps/api/.env`（demo 為 `apps/api/.env.demo`）與 `apps/worker/.env` MUST 填同一個值——三處不一致時佇列與 `/healthz` 一起失效：只設 `apps/*/.env` 而根 `.env`／shell 沒設 → redis 未啟用認證，api／worker 對無密碼 Redis 送 AUTH 被拒；反之 shell 裡殘留同名全域變數（或根 `.env` 有值）而 app 端留空 → redis 悄悄啟用認證，api／worker 全部 NOAUTH。（根 `.env` 只給 compose 插值用，app 行程不讀它；已知取捨：密碼會出現在 redis 容器的行程參數中。）
- **資源上限與日誌輪替**：demo 各服務有記憶體／CPU 上限（redis 384m、mongo 1g、api 512m、worker 512m、seed 256m、web 128m），日誌每服務 10MB × 3 輪替；redis `maxmemory 256mb`＋`noeviction`，滿載時寫入報錯（顯性浮現），不會悄悄淘汰 BullMQ 的 key。
- **依賴就緒順序**：redis／mongo 各有 healthcheck（mongo `start_period` 40s），api／worker／seed 以 `service_healthy` 等待——冷啟動時 api 顯示 `starting`／尚未建立屬正常，不會白白消耗 `on-failure:5` 的額度。
- **連接埠被佔用**：入口 `8080`（或 `6379`／`27017`）已被 host 上其他行程佔用時，compose 會以 **bind 失敗訊息指名該埠**中止——改 `docker-compose.yml` 的 `ports` 一行即可（只改中間的 host 埠；前端走同源相對路徑，改埠不需重建映像）。
- **祕密缺漏（`GEMINI_API_KEY` 留空）**：**任何環境**（開發模式與 demo 容器皆同）都允許留空，全棧**照常啟動、不擋任何服務**，worker 啟動時只記一則 warn；遙測、背壓比值、監督與可觀測性都正常，僅 AI 診斷失敗——每筆診斷**立即**以 `provider_error` 失敗、**不重試**（不會白等 3 輪退避），畫面訊息會**指名金鑰**（「AI 服務金鑰無效或未授權——請確認 `apps/worker/.env` 的 `GEMINI_API_KEY`…」），而非通用失敗語。這是刻意設計，讓沒有 Gemini 帳號的評估者仍看得到系統跑起來。
- **設定錯誤即拒絕啟動（fail-fast）**：api 與 worker 啟動時以 Zod 驗證環境變數——數值變數**留空＝套用預設**，但設成 0、負數、小數或非數字即列出錯誤並以非零碼結束（例外：`AI_TEMPERATURE` 為 0–2 的實數，接受小數與 0，超出範圍才拒絕；`FAKE_AI_TOKEN_DELAY_MS`／`FAKE_AI_FIRST_TOKEN_DELAY_MS` 接受 0；worker 另驗 `AI_DEDUPE_LOCK_SECONDS × 1000 ≥ AI_TIMEOUT_MS + 5000`）。demo 容器因此會進入 `restart: on-failure:5` 並在 5 次後停止，`docker compose logs <服務名>` 可看到是哪個變數錯。（009 的 `LOG_LEVEL`／`METRICS_INTERVAL_MS`／`HEALTH_PROBE_TIMEOUT_MS` 維持「回退預設＋warn」語意，不在此列。）
- **`POST /diagnoses` 的回應碼**：`201` 已入列；`400` body 不符契約（只回 issue 路徑與代碼，不回顯原始輸入），或 body 不是合法 JSON（`{"statusCode":400,"message":"Invalid JSON body"}`，不回顯解析錯誤裡的本文片段、無 `error` 欄位）；`413` body 超過 16 kb（`{"statusCode":413,"message":"Payload too large"}`；正常請求不到 300 bytes）；`404` `machineId` 格式合法但不在名冊（`mixer-01`、`press-02`、`pack-03`、`oven-04`、`sorter-05`；body message「此機台不在名冊中」，前端顯示同句），不入列；`415` Content-Type 不是 `application/json`；`409` 同一 `jobId` 已用於另一台機台、或該 `jobId` 已入列過而綁定已失效（請以新 `jobId` 重發）、或 `socketId` 對應的 WebSocket 連線不在線或未授權（body `{"statusCode":409,"error":"Conflict","message":"WebSocket 連線不存在或未授權，請重新連線後再發起診斷"}`；前端顯示後端 message 原句，無 message 時顯示「連線已中斷或未授權，請等待重連後再試」）；檢查順序為名冊 `404` → 連線在線／授權 `409` → `jobId` 冪等；`503` 入列逾時（5 秒）或 Redis 不可用；經一鍵 demo 的 nginx 入口時另有 `429`——nginx 對 `/diagnoses` 以來源 IP 限流 10 r/m、burst 5，超限直接回 429、不到 api。同 `jobId` 重送時：job 仍在進行中回同一結果、**不改綁**到新連線（改綁只經 `GET /diagnoses/:jobId`）；job 已 completed（012-lite 起含 failed）、綁定仍在 10 秒寬限內保留時回 `409`「jobId 已使用過，請以新的 jobId 重新發起診斷」。手動測試時 `socketId` 必須是**目前在線**連線的 `clientId`（從 `/ws` 的 `system/connected` 取得；設了 `WS_AUTH_SECRET` 時該連線還須先以正確 token 完成 `machine/subscribe`），否則回 `409`、不入列。回應標頭不帶 `X-Powered-By`；壞 JSON、過大 body 等 4xx 只記 warn（依狀態碼與類型節流，日誌不帶請求本文）。
- **`GET /diagnoses/:jobId?socketId=<uuid>[&previousSocketId=<uuid>]` 的回應碼**（012-lite）：`200` 四種——`completed`（`result` 已通過 `DiagnosisResultSchema`、`cached`；原連線仍在線也照常回）、`failed`（`error` 為失敗原因原文）、`waiting`／`active`（`progress?`／`attempt?`／`execution?`、`rebound: true`，之後的事件送到本連線），皆帶 `jobId`；`400` jobId／socketId／previousSocketId 不是 UUID（只回 issue 路徑與代碼、不回顯輸入；params 與 query 各最多 5 則）；`404` BullMQ 與 MongoDB 都查無合法結果（`removeOnComplete`——1 小時或超過 1000 筆、先到者——清掉之後的快取命中結果即屬此類；failed 的 job 24 小時後同樣回 404）；`409` 兩種，以 body 的 `code` 區分——`socket_unauthorized`（`socketId` 不在線或未授權，message 與 POST 相同）與 `job_bound_elsewhere`（進行中且綁定在另一條在線連線、也不等於 `previousSocketId`，「此診斷仍綁定在另一條連線」）；`503` Redis 或 MongoDB 不可用、BullMQ 查詢超過 5 秒或 MongoDB 查詢超過 3 秒（合計上限 8 秒，「診斷狀態暫時無法查詢，請稍後再試」），其他罕見的不一致狀態（終態綁定但佇列仍進行中、job 資料缺 `machineId`）也回 503，請稍後重試；經一鍵 demo 的 nginx 入口時另有 `429`（`diag_read` 60 r/m、burst 10，nginx 錯誤頁非 JSON）。`409` 的 `code` 只出現在 GET；POST 的 409 body 不變。
- 環境設定於**執行時**由 compose `env_file` 注入，祕密不烘入 image。demo 的 api／seed 讀 **`apps/api/.env.demo`**（與 host 軌道 A 的 `apps/api/.env` 刻意分開，避免 dev 的 `WS_AUTH_SECRET`／`API_PORT` 滲入 demo）；worker 讀 `apps/worker/.env`。拓樸關鍵值 `API_PORT`（釘 3000，與 nginx 反代目標對齊）、`REDIS_HOST`／`MONGO_URL`（容器網路位址）由 compose `environment` 覆蓋釘死、不受 env 檔漂移；worker 另釘 `WORKER_INSTANCE_ID=""`（一律用 hostname，多副本共用 `apps/worker/.env` 也不會撞 id）與 `LOG_PRETTY=false`（映像不含 pino-pretty）；host 直跑照舊用 `.env` 的 `127.0.0.1`，兩模式互不干擾。
- **致命錯誤語意（let it crash）**：行程遇非預期致命錯誤（api／worker 的 `uncaughtException`／`unhandledRejection`）會**同步**寫出一則明確標示「致命」的訊息後**立即 `exit(1)`**，由監督者以乾淨行程重啟。開發模式下沒有監督者——行程停在等待檔案變更，需修改檔案或手動重啟；這是文件化的已知差異，不是 bug。

---

## 環境變數

env **分散在各 app**（app 行程執行期不讀根目錄 `.env`；**例外**是 `REDIS_PASSWORD` 與 `WEB_BIND`——`docker compose` 會從 host shell 或根目錄 `.env` 插值讀取，分別用來啟用 Redis 認證與決定 demo 入口的綁定位址，見「[注意事項](#注意事項)」）：`apps/api/.env` 由 `apps/api/src/main.ts` 明確載入本層檔、`apps/worker/.env` 由 worker 以 `dotenv/config`（cwd）載入本層檔、`apps/web/.env` 由 Vite 以 `apps/web/` 為 env 根目錄載入（**僅** `VITE_METRICS_PANEL` 這一個開關，前端仍不持有任何祕密）。各處以其 `.env.example` 為準：

| 變數 | 所在 app | 預設 | 說明 |
| --- | --- | --- | --- |
| `API_PORT` | api | `3000` | API / Gateway 埠（web 埠 5173 由 vite 決定） |
| `REDIS_HOST` / `REDIS_PORT` | api · worker | `127.0.0.1` / `6379` | BullMQ / cache / Pub/Sub（連線分離） |
| `REDIS_PASSWORD` | api · worker · **root `.env`（compose）** | *(空)* | Redis `requirepass`；留空＝未啟用。在 repo 根 `.env` 設值即由 compose 以 `--requirepass` 啟用 Redis 認證（健康探針同步帶密碼）；啟用後 **api（`apps/api/.env` 或 `.env.demo`）與 worker（`apps/worker/.env`）必須填同一個值**，三處一致 |
| `WEB_BIND` | **root `.env`（compose）** | `127.0.0.1` | 一鍵 demo 入口 8080 的 host 綁定位址（compose 插值，與 `REDIS_PASSWORD` 同樣讀 host shell 或 repo 根 `.env`）；要讓同網段其他機器連進來示範時設 `0.0.0.0`。demo 無認證，示範完請移除 |
| `REDIS_COMMAND_TIMEOUT_MS` | worker | `5000` | cache／pub 一般指令逾時；Redis 斷線時命令在此時間內 reject，job 才走錯誤與重試路徑 |
| `MONGO_URL` / `MONGO_DB` | api · worker | `mongodb://127.0.0.1:27017/flow-gatekeeper` / `flow-gatekeeper` | 歷史層與診斷持久化；**資料庫名以 `MONGO_DB` 為準**（`MONGO_URL` 路徑中的 db 名不被採用） |
| `WS_AUTH_SECRET` | api | *(空)* | 即時通道訂閱授權；有設時 `ai/*`／`job/status`／`system/metrics` 只送通過 `machine/subscribe` token 的連線、`POST /diagnoses` 的 `socketId` 也須是已授權連線；**本機 live 驗收留空** → 連上即授權、前端免 token 訂閱 |
| `WS_ALLOWED_ORIGINS` | api | *(空)* | WS upgrade 的 Origin 白名單（逗號分隔，**不要寫預設 port**）；留空＝不檢查；無 Origin 的非瀏覽器 client 一律放行，不在清單內的瀏覽器 upgrade 回 403 |
| `WS_SEND_HIGH_WATER_BYTES` | api | `1048576` | 單一連線送出緩衝高水位（範圍 65536–268435456）；`bufferedAmount` 超過即略過該筆高頻流推送（遙測批次與 `ai/token`；`ai/done`／`ai/error`／`job/status` 等終態與控制訊息照送，漏掉的 token 由 `ai/done` 補齊），應用層 `pong` 照回；連續 3 個心跳 tick 超標則 terminate 該連線 |
| `MAX_WS_CONNECTIONS` | api | `500` | 同時 WS 連線數上限（範圍 1–100000）；達上限時 upgrade 回 HTTP 503。有設 `WS_AUTH_SECRET` 時另有未授權連線子上限 = `max(1, min(MAX_WS_CONNECTIONS − 1, max(10, floor(20% × MAX_WS_CONNECTIONS))))`，達到亦回 503（限制未授權者可佔的總名額、且不能單獨佔滿全域上限；持 token 的新連線池滿時同樣 503） |
| `WS_AUTH_GRACE_MS` | api | `10000` | 有設 `WS_AUTH_SECRET` 時，連線須在此期限內通過 `machine/subscribe` token，否則以 `1008` 關閉；範圍 1000–60000，超出即拒絕啟動。實際關閉時間 ≤ grace + 授權 sweep 間隔（`min(WS_HEARTBEAT_MS, WS_AUTH_GRACE_MS)`）。未設 `WS_AUTH_SECRET` 時不作用 |
| `WS_HEARTBEAT_MS` | api | `15000` | 伺服器端心跳探活間隔；下限 1000、上限 2147483647，超出即拒絕啟動 |
| `MOCK_TELEMETRY_INTERVAL_MS` | api | `50` | 遙測產生節拍（拉到 5ms 可把吞吐放大 ~10×；單次量測示例：26 秒收近 1.9 萬筆而僅批次渲染約 1,600 次，實際數字隨機器與幀率而異）；下限 5、上限 2147483647，超出即拒絕啟動 |
| `TELEMETRY_TTL_SECONDS` | api | `604800`（demo 範本 `.env.demo.example` 為 `86400`） | 時序遙測保存期（dev 7 天；demo 1 天，避免長跑撐大 `mongo-data` volume）；collection 已存在時以 `collMod` 更新，改值重啟即生效 |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | **worker** | *(空)* / `gemini-3.5-flash-lite` | LLM provider（包在 `AiProvider` 後）；**只有 worker 需要**。任何環境皆可留空——每筆診斷立即以 `provider_error` 失敗、不重試。模型請寫完整名稱：thinking 設定依名稱判定，`gemini-flash-lite-latest` 這類不帶版本號的 `*-latest` 別名判不出系列（不送 thinking 設定、不檢查輸出上限），啟動時 warn |
| `AI_RPM` | worker | `8` | 每分鐘**實際 LLM 呼叫**上限（取鎖且 cache 未命中才計數的 Redis 固定窗 `ai-rpm:<分鐘>`；超過即延後到下一窗、不消耗重試次數） |
| `WORKER_CONCURRENCY` | worker | `2` | 同時處理的 job 數（BullMQ concurrency） |
| `WORKER_INSTANCE_ID` | worker | *(空＝hostname)* | 組成 `worker:heartbeat:<id>`／`metrics:worker:<id>`；只允許英數字與 `. _ -`（≤ 128），不合法即拒絕啟動。demo 容器由 compose 釘為空字串（一律 hostname），本值只對 host 直跑生效；同機直跑多個 worker 時才手動設不同值 |
| `AI_CACHE_TTL_SECONDS` | worker | `600` | 診斷快取有效期 |
| `AI_DEDUPE_LOCK_SECONDS` | worker | `45` | 同簽章去重鎖有效期；必須 `× 1000 ≥ AI_TIMEOUT_MS + 5000`（5 秒餘裕涵蓋結果寫入與收尾），否則 worker 拒絕啟動 |
| `AI_TIMEOUT_MS` | worker | `30000` | 單次 AI streaming 逾時；以 `AbortSignal` 真正中止底層串流。**MUST 小於前端 45 秒無進展 watchdog** 並預留等待鎖／首 token 前的時間，否則後端仍在跑時前端已判定逾時（見「已知限制」的重派靜默）；worker 關閉總時限由它推導（`AI_TIMEOUT_MS`＋10 秒，預設 40 秒，逾時記 warn 後 `exit(0)`）；調高時 `docker-compose.yml` worker 的 `stop_grace_period`（預設 45s）MUST 同步調為 `AI_TIMEOUT_MS`＋15 秒（否則收尾中的 job 被 SIGKILL、只能靠 stalled 重派），`AI_DEDUPE_LOCK_SECONDS` 也須一併調整 |
| `AI_MAX_OUTPUT_TOKENS` | worker | `4096` | Gemini `maxOutputTokens`；正整數、≤ 65536。thinking token 也計入此上限；輸出被截斷視為**不可重試**的 `schema_invalid`（重試同一 prompt 只會再被截斷）。預設模型以 `thinkingLevel: MEDIUM` 思考（真實診斷 prompt 實測 0～約 1150 個 thinking token，由模型動態決定），3.x `flash`／`flash-lite` 低於 4096、不能關 thinking 的模型（`gemini-2.5-pro`、3.x pro）低於 8192 時 worker 啟動會 warn；本值與 `AI_TEMPERATURE` 都不進快取簽章 |
| `AI_TEMPERATURE` | worker | `0.2` | Gemini 取樣溫度，範圍 0–2。Google 建議 Gemini 3 系列用 1.0（低於 1.0 可能 looping）；以預設模型實測 0.2／1.0 皆無截斷、0.2 結果較一致，故維持 0.2——log 出現 `max_tokens` 截斷時可先改 1.0 |
| `AI_PROVIDER` | worker | `gemini` | AI provider 選擇：`gemini`（正式唯一 provider）／`fake`（**測試替身**：不呼叫 LLM、不需金鑰，輸出固定假診斷並逐段串流；仍經 `DiagnosisResultSchema` 驗證、照常進 cache 與 Pub/Sub）。**`fake` 僅供跨 process e2e 與演練**——`NODE_ENV=production` 下仍允許但啟動時記一則 warn；非法值（如 `openai`）拒絕啟動 |
| `FAKE_AI_TOKENS` | worker | `20` | fake provider 把診斷 JSON 切成幾段送出（1–1000）；`AI_PROVIDER=gemini` 時不作用 |
| `FAKE_AI_TOKEN_DELAY_MS` | worker | `500` | fake provider 相鄰兩段的延遲（0–60000 ms，可為 0）；`FAKE_AI_FIRST_TOKEN_DELAY_MS + (FAKE_AI_TOKENS − 1) × FAKE_AI_TOKEN_DELAY_MS ≥ AI_TIMEOUT_MS` 時啟動 warn（每筆都會逾時）。`AI_PROVIDER=gemini` 時不作用 |
| `FAKE_AI_FIRST_TOKEN_DELAY_MS` | worker | `0` | fake provider 第一段 token 之前的延遲（0–60000 ms，可為 0），模擬 LLM 首 token 延遲；e2e compose 設 `2000`。`AI_PROVIDER=gemini` 時不作用 |
| `WORKER_CHAOS` | worker | *(空＝關閉)* | 故障注入型態，`uncaught`／`rejection`；非法值 warn 後視為關閉。**僅供演練**（見「崩潰迴圈防護」） |
| `WORKER_CHAOS_AT` | worker | `startup` | 注入時點：`startup`（bootstrap 後約 2 秒，演練崩潰迴圈）／`job`（下一筆 job 處理中） |
| `WORKER_CHAOS_ALLOW_IN_PRODUCTION` | worker | `false` | `NODE_ENV=production`（容器映像內建）時 chaos 預設拒絕武裝，設 `true` 才放行；非法值 warn 後視為 `false`。容器內演練時與上兩個變數同時設，演練後三者都清空 |
| `LOG_LEVEL` | api · worker | `info` | 結構化日誌等級（`trace`/`debug`/`info`/`warn`/`error`/`fatal`）；**無法辨識的值回退 `info` 並記一則警告**，不中止行程 |
| `LOG_PRETTY` | api · worker | 由 `NODE_ENV` 推導 | 人類可讀輸出；dev 預設開、`NODE_ENV=production` 預設關（逐行 JSON）。設 `true`/`false` 可顯式覆寫——但**容器內無效**：`pino-pretty` 不隨映像部署，故 compose 於 worker 釘死 `LOG_PRETTY=false`，api 的 `.env.demo` 亦不帶此變數 |
| `METRICS_INTERVAL_MS` | api · worker | `60000` | 指標摘要結算間隔；須為 **5000–2147483647 的整數**，否則一律**回退預設 60000** 並記一則警告（不 clamp 到邊界） |
| `METRICS_LOG_LEVEL` | api · worker | `info` | 指標摘要專屬等級，**獨立於 `LOG_LEVEL`**——`LOG_LEVEL=warn` 時摘要仍會輸出 |
| `HEALTH_PROBE_TIMEOUT_MS` | api | `2000` | `GET /healthz` 對**每個**依賴探測的獨立逾時；逾時即判該依賴 `down`（不拋錯）。留空、非數值或非正數一律**回退預設 2000** 並記一則警告（否則逾時為 0／NaN 會讓依賴恆判 `down`、端點恆 503） |
| `VITE_METRICS_PANEL` | **web** | dev `true` / production build `false` | dev 指標面板開關（唯讀、預設收合）。⚠️ **MUST 放 `apps/web/.env`（非 repo 根 `.env`）**——`apps/web/vite.config.ts` 未設 `envDir`，Vite 的 env 根目錄是 `apps/web/`，放根目錄讀不到 |

> **`/healthz`**：`GET http://localhost:3000/healthz` 免認證、不快取，二態回應——全部依賴連通回
> **200 `healthy`**，Redis 或 Mongo 任一失聯回 **503 `unhealthy`** 且 body 逐依賴列出 `status`／
> `latencyMs`／`error`。容器 healthcheck 即由它判定就緒。

> **數值變數的驗證**：`API_PORT`／`REDIS_PORT`／`WS_HEARTBEAT_MS`／`WS_SEND_HIGH_WATER_BYTES`／`MAX_WS_CONNECTIONS`／`WS_AUTH_GRACE_MS`／`MOCK_TELEMETRY_INTERVAL_MS`／`TELEMETRY_TTL_SECONDS`（api）與 worker 的 `AI_*`／`FAKE_AI_*`／`WORKER_CONCURRENCY`／`REDIS_COMMAND_TIMEOUT_MS` 留空＝預設、非法即拒絕啟動（fail-fast）——整數變數拒絕 0、負數與小數，唯 `AI_TEMPERATURE` 接受 0–2 的小數、`FAKE_AI_TOKEN_DELAY_MS`／`FAKE_AI_FIRST_TOKEN_DELAY_MS` 接受 0；`AI_PROVIDER` 只接受 `gemini`／`fake`；表中註明「回退預設」的 009 變數則維持 warn 不中止。

> **祕密衛生**（憲章硬規則 #7）：只提交各處的 `.env.example`；`.env`、API key、token **絕不**進版控（`.gitignore` 已忽略所有 `.env`、放行 `.env.example`）。`GEMINI_API_KEY` 只存在於 `apps/worker/.env`。

---

## 測試與品質門檻

- **契約 lint**：`pnpm contract:lint`（Spectral 對 `asyncapi.yaml`）。
- **型別檢查**：全棧 strict TypeScript，`pnpm typecheck`。
- **單元測試**：Vitest，**核心決定性邏輯優先**（純函式／reducer，不依賴計時器與真連線），例如：
  - _診斷流程_：`copilotReducer` 狀態轉移、`isStaleJobEvent` 過期片段判定、`job-steps` 里程碑→步驟推進、快取簽章決定性、AI 結果解析。
  - _即時層_：訂閱過濾、`errorlog` 狀態轉換去重、`ws-message` 分派、指數退避 `backoff`、`stale` 判定。
  - _006 前端保真_：`fleet-health` 聚合不變量（四類之和＝total）、`events` 去重＋50 筆上限、`machine-groups` 分組與 fallback、`machine-search` 過濾比對、`telemetry-format` 單位、進度條純函式不變量。
  - _2026-09 審查修復補強_：asyncapi↔Zod 漂移測試、客戶端控制訊息／`POST /diagnoses` 契約、`useHighFrequencyWs`（14 支，含溢位合併、退避歸零、pump 例外不中斷）、worker `processor`（去重 double-check、限流延後、重試與 `attempt` 語意）、env fail-fast、telemetry 有上限 buffer／單一 in-flight。
  - _review02 Batch D 斷言面補齊_（第二輪審查 TQ-4～TQ-9）：`processor` 事件序列與重試分支、`job-status-relay`、`HistoryService` 計數協調、pino logger 包裝、web 元件測試（`CopilotDrawer`、`MachineNodeCard`、`MetricsPanel`、metrics store）、fake provider 與 `AI_PROVIDER` env 驗證。
- **覆蓋率門檻**：`pnpm test:coverage`（= `vitest run --coverage`）以 root `vitest.config.ts` 的 `test.projects` 一次跑五個套件（shared、contracts、worker、api、web；`tests/e2e` 不納入），以 `@vitest/coverage-v8` 產出合併報告（預設 `coverage/`，text-summary＋lcov＋json-summary）。門檻定位是「不退步」而非追數字，取「隔離實測 −3、取整數往下」：全域 **lines 89％／branches 85％**，另以 glob 對十三個核心檔設逐檔下限（worker `processor.ts`；api `monitoring.gateway.ts`、`job-status-relay.service.ts`、`ai-stream-relay.service.ts`、`jobs.service.ts`、`pino-logger.service.ts`、`job-routing-registry.ts`、`diagnosis-lookup.service.ts`、`job-status-payload.ts`；web `copilot-reducer.ts`、`copilot.store.ts`、`useHighFrequencyWs.ts`；shared `logging/index.ts`；後三個 api 檔為 012-lite 合併門第 1 輪加入），數值與實測見 `vitest.config.ts` 註解。2026-10-18（第三輪審查 Batch E 合併門第 2 輪修正後）隔離實測 lines 92.33％／branches 88.40％（137 個測試檔 1988 支），數字隨測試增減浮動、以 CI 輸出為準。門檻沿革：第二輪審查 Batch D 首設 60／50（2026-09-28 實測 81.52％／76.56％），第三輪審查 TQ-20 指出低於實測 21～27 pt、擋不住污染數字，改為現值。**勿並行跑兩個 coverage 或 mutation**（coverage 與 Stryker 並行也算）——輸出目錄是共用可變狀態，並行時 `.vue` 檔會被靜默排除、數字失真（第三輪審查 TQ-15）；需要並行時以 `COVERAGE_DIR=<目錄>` 把各自的 coverage 輸出分開——vitest 每次執行前會**整個清空** `reportsDirectory`，`COVERAGE_DIR` 必須指向專屬目錄（例如不能設成 `reports`，否則會清掉 mutation 報告），mutation 端用 `MUTATION_REPORT_DIR`（見下方變異測試）。`main.ts` 入口刻意納入分母，bootstrap 本體由 e2e 覆蓋。**本機 Node 與 CI 不同時要留意**：CI 依 `.nvmrc` 跑 Node 26（2026-12-26 起；之前是 Node 22）；本機若是 Node ≥ 25（實驗性 `localStorage`）且未帶 `--localstorage-file`，happy-dom 的 `localStorage` 會被 Node 遮蔽、寫入無效，依賴儲存的測試在本機全綠、上 CI 才因測試間洩漏而紅——新增寫入 storage 的測試要在 `afterEach` 清掉對應 key 或以 Map stub，需要對照 Node 22 行為時可用 `npx -y node@22 ../../node_modules/vitest/vitest.mjs run <檔案>`（cwd 在 `apps/web`）。
- **整合測試（真 Redis／Mongo）**：`pnpm --filter @flow-gatekeeper/worker test:integration`、`pnpm --filter @flow-gatekeeper/api test:integration`（各自的 `vitest.integration.config.ts`，只收 `src/integration/**/*.int.test.ts`，不進 `pnpm test`／覆蓋率）。**前置**：repo 根 `docker compose up -d`；連不上即明確失敗、不靜默 skip。隔離：Redis 用 db 15（`INTEGRATION_REDIS_DB` 可改）＋每輪隨機 key 前綴、Mongo 每輪隨機資料庫，測後清理，不碰 db 0 與正式資料庫。涵蓋：worker——Lua compare-and-del 鎖、兩副本並發去重（LLM 只呼叫一次）、鎖 TTL 到期換手、限流窗 `INCR`＋首次 `EXPIRE` 原子性、cache／lock TTL、畸形 cache 即 DEL、`diagnoses` 索引建立與 Mongo 錯誤碼 85／86／11000 的退回路徑；api——time-series TTL 以 `collMod` 更新、errorlogs TTL 漂移修正、`HistoryService` 的 `writeOnce`／flush 計數協調。
- **跨 process e2e**：`pnpm test:e2e`（= `pnpm --filter @flow-gatekeeper/e2e test:e2e`，套件在 `tests/e2e`）。以獨立 compose 專案 `flow-gatekeeper-e2e`（`docker-compose.yml`＋`docker-compose.e2e.yml`）起全棧，只對外開 `127.0.0.1:18080`、worker 用 `AI_PROVIDER=fake`，以原生 `ws` client 走 nginx 入口驗場景（1.1.0 起四個：訂閱 → `POST /diagnoses` → `job/status`／`ai/token`／`ai/done` 事件序列、cache 命中、`409`（不在線 socketId）／`404`（名冊外機台）、worker `SIGKILL` 後 stalled 重派；012-lite 起另有串流中與首 token 前各 `SIGKILL` 一次並斷言最長無事件 < 45 秒、Pub/Sub 每 50 ms 斷線仍以 `completed` 收尾、api 重啟後 GET 續接、Redis 停頓 50 秒後 trigger／LLM 各一次、GET 回應形狀，全套實測約 4.6 分鐘（278 s，012-lite 第 3 輪））；跑完 `down -v`（映像保留）。不需 `GEMINI_API_KEY`、不讀開發者自己的 `.env`，可與 demo／dev infra 並存。**前置**：Docker Engine 25+、**Compose 2.24.4+**（override 用到 `!reset`／`!override`；一鍵 demo 本身仍只需 2.20.2+）。細節見 [`tests/e2e/README.md`](tests/e2e/README.md)。
- **變異測試**：`pnpm test:mutation`（= `stryker run`，設定 `stryker.config.mjs`）只變異五個接線層核心檔（worker `processor.ts`、api `monitoring.gateway.ts`／`job-status-relay.service.ts`、web `useHighFrequencyWs.ts`／`copilot-reducer.ts`），`break` 門檻 70（看總分）；報告輸出 `reports/mutation/`（可用環境變數 `MUTATION_REPORT_DIR` 覆寫——兩個 Stryker 並行時會互相覆寫報告檔，需要並行時各自指定目錄；sandbox 則每次在 `.stryker-tmp/` 下以 mkdtemp 獨立建立、收尾只刪自己那份，不會互相干擾）。每日由 `.github/workflows/nightly-mutation.yml` 執行（GitHub 的 schedule 只從預設分支 `main` 觸發，故 workflow 在 `main` 排程、實際 checkout `develop`；本檔須隨 release 進 `main` 才會開始排程），亦可手動觸發。首跑總分約 72；2026-09-28 單檔重測 `processor` 73.86、`monitoring.gateway` 68.47（後者仍低於 70，主因為關閉路徑缺斷言，列為追蹤項目）。
- **一鍵全檢**：`pnpm check` = 契約 lint → typecheck → lint → test（乾淨 clone 免先 build packages）；`pnpm check:coverage` 同序但以 `test:coverage` 取代 `test`。CI（`.github/workflows/ci.yml`）在**任何分支 push** 時自動執行、也可在 Actions 頁手動觸發（不設 `pull_request`；只改 `docs/**` 或 `*.md` 的 push 不跑，但測試會讀的 `README.md`、`CHANGELOG.md` 與實作指南例外），`check` job 依序跑契約 lint → typecheck → lint → `test:coverage`（含覆蓋率門檻，並上傳 lcov artifact）→ `pnpm build`，另有並行的 `audit` job 跑 `pnpm audit --prod --audit-level=high`（不裝依賴，pnpm audit 只讀 lockfile，lockfile 能否安裝由 `check` job 驗證；只看 prod 依賴、high 以上才擋；既有 prod 依賴出新公告時也會紅燈；先升級或加 override，確定誤報（例如公告已撤銷但 registry 未更新）時用 `pnpm.auditConfig.ignoreGhsas` 並附理由與移除條件），Node 版本讀 `.nvmrc`；workflow 設最小權限 `permissions: contents: read`、同分支 `concurrency` 取消舊 run，`check` job `timeout-minutes: 20`、`audit` job 10。變異測試另走 nightly workflow，整合測試與 e2e 目前只在本機跑。
- 每條 feature 的 spec 都帶**量化 Success Criteria（SC）**與**可重播 demo**，讓每個賣點都能被獨立驗收。

---

## 版本與變更紀錄

| 項目 | 現況 |
| --- | --- |
| **產品版本** | **2.1.0**（2026-10-18；git tag `2.1.0`，指向 `develop` 併入 `main` 的 merge commit；前一版 2.0.0 為 2026-10-17）。六份 `package.json` 的 `version` 與 tag 一致。產品 tag **不帶 `v` 前綴**——第一版 tag 原名 `v1.0.0`，已於 2026-09-28 更名為 `1.0.0`（同一 commit `3e94ac2`），GitHub Release 與 demo 影片連結當時一併改指 `1.0.0`（2.0.0 起影片重錄、連結改指 `2.0.0`，見「端到端操作 Demo」版本註記） |
| **契約版本** | `asyncapi.yaml` `info.version` **1.4.0**，獨立於產品版本演進；每版加嚴／新增欄位／新增消費端義務都記在 `CHANGELOG.md`「asyncapi 契約版本」小節 |
| **變更紀錄** | [`CHANGELOG.md`](CHANGELOG.md)（Keep a Changelog 格式；升級前先讀「不相容變更」與「相容性注意」）；維護分支的現況摘要見指南 §15.6 |
| **Release** | `main` 只接收發布：`develop` 以 `--no-ff` 併入 `main` → annotated tag → GitHub Release（流程見 `CLAUDE.md`「`main` 的 release 流程」）；日常開發與 feature merge 一律在 `develop` |

---

## 開發方法論：Spec-Driven Development

本專案全程以 [GitHub Spec Kit](https://github.com/github/spec-kit) 開發，工程原則以 `.specify/memory/constitution.md`（專案憲章）為單一來源。每條 feature 從 `develop` 開 branch，走完整流程：

```
specify → clarify → plan → checklist → tasks → analyze → implement → 驗收 → merge(--no-ff) 回 develop
```

- `/speckit-implement` 期間以 tasks.md 的 **phase 為遞交單位**逐 phase commit，commit 標題標記 phase，讓 git 歷史能還原開發順序。
- merge 回 `develop` 一律 `--no-ff`，保留每個 feature 的收尾點。
- Conventional Commits 前綴 + **中文描述**。

`docs/Flow-Gatekeeper-SDD-完整實作指南.md` 為期望產出的 reference；正式流程仍走 Spec Kit。

---

## 關鍵架構決策（ADR）

- **[ADR-001：即時通道採用原生 WebSocket，而非 Socket.IO](docs/adr-001-native-websocket.md)** — 為什麼刻意放棄 Socket.IO 的自動重連／心跳／rooms／Redis adapter，換取 wire format 的完全掌控，好讓「rAF 背壓由誰負責」說得清楚、效能可歸因。內含 demo 時可直接講的 60–90 秒取捨說明。
- **[ADR-002：生產化範圍邊界——監督者選型、整棧容器化路線與運維層取捨](docs/adr-002-productionization-scope.md)** — 為什麼監督者選容器化（Docker restart policy）而非 pm2／systemd；為什麼生產化拆成 007（worker 監督）→ 008（整棧容器化）→ 009（可觀測性基線）三個漸進 feature 而非一次做完；哪些生產差距（Gateway 水平擴展、Pub/Sub at-most-once、認證升級、有損寫入）刻意只文件化不實作，以及為什麼 Kubernetes／Kafka／OIDC／Redis HA 等路線被明確拒絕。同樣內含 60–90 秒的 demo 取捨說明。

---

## 已宣告的取捨

**有損是可以的，未宣告的有損才是問題。** 以下兩項寫入語意是**刻意**的工程取捨，出處為
**[ADR-002 §6.4](docs/adr-002-productionization-scope.md)**；程式碼註解、本節與該 ADR
三處指向同一份事實，不各自表述。

| 取捨 | 現況行為 | 為何接受 |
| --- | --- | --- |
| **telemetry 持久化為有上限 buffer（有損）** | Gateway 每 tick 只把點同步放進記憶體 buffer（上限 5000 點），`HistoryService` 每秒批次 `insertMany` 一次、**同時只允許一個 in-flight**。Mongo 故障時 buffer 滿即**丟最舊**（計入 `droppedPoints`），寫入失敗的那批不重試（計入 `failedPoints`），錯誤 log 30 秒節流一次並附累計數。正常關閉走 stopProducer → flush（上限 5 秒）→ `app.close()`，因此**只有崩潰（至多約 1 秒＋進行中一批）與關閉 flush 逾時會丟資料**。（009 當時為 `void persistBatch(...)` fire-and-forget，已於 2026-09 審查修復變更。） | 推送 cadence 仍不被資料庫延遲牽制（背壓賣點的前提），且故障時記憶體與 promise 數量都有上限；demo 情境下「最後數秒遙測」的價值遠低於即時性 |
| **errorlog 去重狀態存於行程內記憶體** | 去重靠行程內 `lastState` Map、不持久化，因此 **api 重啟後仍處於異常狀態的機台會重複寫入首筆 errorlog**；多實例部署下每個實例各持一份 Map，判斷會錯。errorlog 本身走獨立佇列（上限 1000）：網路／選址類失敗放回佇列重試，server 明確拒絕的毒批次直接丟棄並計數（`droppedErrorLogs`），不會每秒重送同一批 | errorlog 是給人看的異常軌跡，重啟邊界多一筆重複不影響判讀；單實例假設見 ADR-002 §6 |

**升級路徑**（若未來需要「不可丟失」語意）：**寫入前先進佇列**（BullMQ 或 Redis Stream）
**再批次落庫**——推送路徑仍不被資料庫延遲牽制，但寫入具備重試與重啟續傳能力。此路徑
明確**不在目前範圍**內；目前的有上限 buffer＋丟棄計數已涵蓋 demo 需要的「有界且可觀察」。

---

## 已知限制

- **重連以 jobId 續接（GET＋rebind），原連線仍在線時不改綁**（012-lite）：Gateway 每次連線派新 `clientId`；web 重連並授權成功後對進行中的任務逐台 `GET /diagnoses/:jobId`，已完成就直接顯示結果，進行中就改綁到新連線。原連線仍在線、又不是同一分頁的上一條連線（`previousSocketId`）時不改綁，面板顯示「這個診斷正由另一個視窗接收，請在該視窗查看或重試」——兩個分頁不互搶結果。綁定在 api 行程內（`JobRoutingRegistry`），只在單一 api 實例成立。`POST /diagnoses` 以同一 `jobId` 重送仍**不會改綁**。（2.1.0 以前：重連即綁定失效、只能「中斷 + 重試」。）
- **重新整理頁面後不續接進行中的診斷**：web 不把進行中的 jobId 存進瀏覽器儲存，按 F5 或關分頁再開後面板回到未診斷狀態；後端照常跑完並寫快取，同機台同狀態再按一次「診斷」會命中快取（`AI_CACHE_TTL_SECONDS` 預設 10 分鐘內）或等待同簽章的去重鎖，不多打 LLM。
- **快取命中的結果 1 小時後無法以 GET 取回**：快取命中的 job 不寫 `diagnoses`，BullMQ `returnvalue` 隨 `removeOnComplete`（1 小時或超過 1000 筆、先到者）清除，之後 GET 回 404（「連線中斷期間的診斷結果已無法取回，請重試」）；LLM 路徑的結果之後仍可由 MongoDB 取回。重連續接的時間尺度是秒到分鐘，不受影響。（2.1.0 以前：完全沒有讀取端點。）
- **jobId 與 `previousSocketId` 會進 nginx access log**：GET 把 jobId 放在路徑、`socketId`／`previousSocketId` 放在 query，能讀 access log 的人可讀已完成的診斷結果，並可在原連線仍在線時改綁進行中的任務。沒有使用者身分時「jobId 即存取憑證」無從更細；demo 結果為 mock 遙測的診斷、不含機密。log 的保存與存取屬部署面（見 [ADR-003](docs/adr-003-completion-semantics.md) D8、[ADR-002 §6.3](docs/adr-002-productionization-scope.md)）。
- **WS 斷線期間，進行中的診斷停在「進行中」**（012-lite，ADR-003 代理裁決第 63 條）：斷線時以舊連線查詢一定失敗，所以 45 秒 watchdog 與 2 秒退路在斷線期間凍結，任務一直顯示進行中（頂部橫幅顯示斷線，可中止診斷），重連並授權成功後才續接並重設 watchdog。api 冷啟動很慢時（超過約 19 秒），web 的重連退避（1／2／4／8／16 秒加 30% 抖動）可能要再多等一輪才連上，期間任務同樣停在進行中。
- **Gateway 單實例**（worker 已可多實例：heartbeat／metrics key 帶實例識別、api 掃描合併）：Gateway 訂閱表與 `jobId` 路由都在行程內記憶體，目前不跨多 server 水平擴展；要擴展時訂閱表需外置 Redis、`psubscribe ai-stream:*` 需改精準 channel subscribe（見 [ADR-002 §6.1](docs/adr-002-productionization-scope.md)、ADR-001 §6）。
- **worker 崩潰後設計上界約 35 秒無事件，超過 45 秒才標「結果未知」**（012-lite）：worker 被 `SIGKILL` 後，BullMQ lock 15 秒、stalled 檢查每 5 秒、keepalive 10 秒，畫面最長約 35 秒沒有事件（新 worker 冷啟動 ≤ 15 秒時成立；e2e 實測值見 [`tests/e2e/README.md`](tests/e2e/README.md) 場景 3），重派時面板顯示「後端處理程序中斷，任務已重新排入佇列（第 N 次執行）」。45 秒 watchdog 觸發時先查一次結果，查不到才顯示「超過 45 秒沒有收到進度，結果未知，請重試」。複合故障（Pub/Sub 斷線**且** worker 在串流中被殺）最長約 55 秒，會先觸發「結果未知」，重派完成後仍可重試或取回。（2.1.0 以前：lock 30 秒＋stalled 30 秒，e2e 實測約 92 秒無事件。）
- **AI token 串流為 at-most-once，重連後直接顯示結果、不續播**：Redis Pub/Sub 是 fire-and-forget，Gateway 重啟或前端斷線期間的 token 會永久丟失；012-lite 起最終結果由 `job/status: completed` 或 `GET /diagnoses/:jobId` 送達，重連後整塊直接出現、不走逐字動畫，經歷過重連的任務「原始串流」標題標「原始串流（不完整）」。Redis Streams 回放已拒絕（[ADR-003](docs/adr-003-completion-semantics.md)；ADR-002 §6.2）。
- **REST 診斷入口開發階段免授權**：`POST /diagnoses` 無身分驗證；rate limit 只在一鍵 demo 的 nginx 入口（每來源 IP 10 r/m、burst 5，超限回 `429`；Docker Desktop 下實為全體共用一桶，見「注意事項」），開發模式直連 api 時沒有（已有 Zod 輸入驗證、只收 `application/json` 以強制跨站請求先過 CORS preflight、jobId 冪等）；即時通道訂閱仍走 `WS_AUTH_SECRET`（本身也只是靜態共享字串，非正式 JWT/OIDC），另有可選的 Origin 白名單。正式環境的 REST 認證與握手階段驗證升級不在範圍，見 [ADR-002 §6.3](docs/adr-002-productionization-scope.md)。
- **telemetry 丟棄計數**：已以 `system/metrics` 的 optional `persist: { dropped, failed }`（api 啟動以來累計）廣播；逐類明細（`droppedPoints`／`failedPoints`／`droppedErrorLogs`）仍只出現在（30 秒節流的）api error log。
- **示範機台固定為 5 台**：`mixer-01`、`press-02`、`pack-03`、`oven-04`、`sorter-05`；遙測由 mock producer 以決定性規律產生（含週期性 warning/critical 尖峰），以滿足可重播驗收。
- **第三輪審查（2026-09-28，審 `4c43d18`）的現況**：quick-fix（報告 §6 Batch E，維護分支 `fix/20261018-review03-quickfix`）已修——P1（api 端 BullMQ producer `Queue` 未掛 `error` listener，Redis 認證失敗時密碼經 `console.error` 明文進 stderr）、`ai/done` 與 `completed` 的順序與送達（worker await 終態事件、relay 對 `completed` 保留綁定 10 秒、web 2 秒未送達收尾並可救回遲到結果）、Pub/Sub 訂閱中斷無日誌、`pong` 不受背壓與入站無速率上限、Redis 不可達時 `app.close()` 卡到被 SIGKILL，細節見 `CHANGELOG.md` `[2.1.0]`。**已修（012-lite，`012-stream-resilience`，契約 1.4.0；細節見 `CHANGELOG.md` `[Unreleased]` 與 [ADR-003](docs/adr-003-completion-semantics.md)）**——以下為 2.1.0 帶著發布的項目：Redis 停頓超過 lock 期限時同一診斷跑兩次（AR-4，改為 jobId 冪等：同一結果、一筆 trigger、一次 hit／miss）；worker 被強制終止後約 92 秒無事件（AR-S7，改為設計上界約 35 秒）；MongoDB 寫入失敗時每次重試都重打 LLM（WK-4 補強，改以 `ai-result` 暫存＋`persist_failed`）；同簽章請求失敗時不去重（WK-13，改以 `ai-fail` 負向標記）；Pub/Sub 斷線時結果送不到畫面（AR-5 根治，改以 `returnvalue`＋`GET /diagnoses/:jobId`）；失敗終態沒有 relay 寬限（`failed` 改套 10 秒寬限）。**仍未修**（其中 WEB-17 餘項、45 秒 watchdog 的牆上時鐘、持 token 的新連線拿 503 為合併門交叉審查新增的 backlog，見 ADR-002 §6.5.1）：web 串流 `jobs` 逐 token 寫 reactive、partial-json 每則 token 重新解析（WEB-17 餘項，使用者裁決 12 接受、留在 backlog）；45 秒 watchdog 仍用牆上時鐘（系統時鐘往前跳 ≥ 45 秒時可能誤判逾時）；持 token 的新連線在未授權池滿時仍拿 503（要在攻擊下仍可連入，需在 upgrade 階段驗 token）。完整清單、實測證據與修法見第三輪審查報告 `docs/20260927-research-review03.md`（1.1.0 之後併入 `develop`）與 ADR-002 §6.5.1。
- **可觀測性僅止於基線**：只有結構化日誌 + `/healthz` + 指標入 log／廣播，沒有 Prometheus/Grafana 儀表板、沒有 tracing、沒有告警規則——這些刻意不做，理由見 [ADR-002 §7](docs/adr-002-productionization-scope.md)。

---

<div align="center">
<sub>flow-gatekeeper · Spec-Driven Development · 工程紀律優先、每個賣點都可驗收</sub>
</div>
