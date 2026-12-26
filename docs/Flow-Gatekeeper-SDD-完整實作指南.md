# flow-gatekeeper SDD 完整實作指南
### 以 GitHub Spec Kit 手把手打造高併發即時觀測與 AI 診斷系統

> 一個致敬 **Argo CD** 的工業級 Side Project，集中呈現 **BullMQ 分散式佇列削峰**、**中高階 WebSocket 效能優化**、**AI 雙通道串流（streaming）** 三項核心技能。
> 目標是讓你可以從零開始安裝 Spec Kit、初始化 repo、建立 `.env`、逐 feature branch 開發，最後完成一個致敬 Argo CD 但不複製品牌資產的 side project。

---

## 0. 你會完成什麼

flow-gatekeeper 是一個即時流程監控與 AI 診斷面板：

1. 前端以 Vue 3 顯示機台/流程拓樸圖。
2. WebSocket 持續接收 10-50ms 級 telemetry。
3. 前端用 `requestAnimationFrame` 對高頻訊息做 gatekeeper batching，避免 reactive state 被逐筆訊息沖垮。
4. 後端 NestJS Gateway 負責 WebSocket、訂閱、心跳、job status 轉發。
5. BullMQ 將 AI 診斷任務排入 Redis queue。
6. Worker 獨立 process 消化 job、讀 MongoDB context、查 Redis cache、呼叫 LLM。
7. AI token streaming 透過 Redis Pub/Sub 回到 Gateway，再推給前端 Copilot drawer。
8. MongoDB 保存 telemetry、error logs、maintenance records、diagnoses。
9. Claude Design 產出視覺參考與 design tokens，前端按規格落地。

### 0.1 履歷亮點

| 模組 | 展示技能 | 可以怎麼講 |
| --- | --- | --- |
| `useHighFrequencyWs` | rAF batching、WebSocket reconnect、heartbeat、UI 背壓 | 我不是每筆 WebSocket 都寫 reactive state，而是每幀批次提交，所以高頻資料也能維持穩定渲染。 |
| NestJS Gateway | 原生 ws、client subscription、QueueEvents relay | Gateway 只負責即時通訊與協調，不把耗時 AI 任務塞在 request/event path。 |
| BullMQ Worker | queue、LLM 限流（現為取鎖後 Redis 固定窗，見 §8.5 註記）、attempts、backoff、graceful shutdown | AI API 有 RPM 限制，所以我用 queue 削峰，worker 獨立 process 消化工作。 |
| Redis Pub/Sub | worker/gateway 跨進程 streaming | Worker 沒有 WebSocket connection，因此 token 先 publish 到 Redis，再由 Gateway 轉發。 |
| Redis cache-aside | prompt signature、TTL、dedupe lock | 重複診斷可直接命中 cache，不消耗 LLM RPM。 |
| MongoDB | time-series、document、TTL、schema validation | telemetry 與診斷結果資料型態不同，所以採分層儲存。 |
| Spec Kit / SDD | constitution、spec、clarify、plan、tasks、implement | 我用規格驅動而不是 vibe coding，每個 feature 有清楚驗收條件。 |
| Claude Design | 設計 token、截圖、實作交接 | 設計不是只看截圖，而是固化成 token 與 component states 給 coding agent 使用。 |

---

## 1. 架構決策先講清楚

### 1.1 不要把 Spec Kit 當成貼 prompt 的工具

Spec Kit 的價值是把規格、計畫、任務、驗收與實作串成流程。每個 feature 都應該：

```text
建立 branch
  -> /speckit-specify
  -> /speckit-clarify
  -> /speckit-plan
  -> /speckit-checklist
  -> /speckit-tasks
  -> /speckit-analyze
  -> /speckit-implement
  -> 手動/自動驗收
  -> commit / merge
```

本指南把專案切成多個 feature：core 為 001–005，再穿插 CI 與 Claude Design 階段；其後依實作經驗擴充 006（前端保真補完）與生產化三部曲 007–009（見 §13–§15 與 ADR-002）。

> **如何使用本指南的程式碼區塊**
> 文件內的 `asyncapi.yaml`、`contracts`、service、hook 等完整 code，定位是 **「期望產出 / reference 附錄」**，不是要你手貼進 repo 後就跳過 Spec Kit。
> 正式流程仍走 `/speckit-specify -> clarify -> plan -> tasks -> implement`，讓 agent 生成實作，再拿本指南的 reference 對齊（檔名、契約、行為、驗收條件）。
> 如果你又手貼完整 code、又跑 `/speckit-implement`，兩邊會互相覆蓋，也正好變成你想避免的半 vibe coding。把這些區塊當「驗收的標準答案」即可。

### 1.2 Streaming 與 job status 是兩條流

不要把 AI token 與 BullMQ job lifecycle 混成同一件事：

| 流 | 來源 | 目的 | 傳輸 |
| --- | --- | --- | --- |
| job status | BullMQ `QueueEvents` / Worker | 顯示 active/completed/failed/progress | Gateway -> WebSocket |
| AI token | Worker streaming callback | 顯示逐 token 診斷文字 | Worker -> Redis Pub/Sub -> Gateway -> WebSocket |

這個設計解決一個常見卡點：Worker 是獨立 process，沒有前端 WebSocket connection。

### 1.3 LLM 供應商要隔離

本指南用 Gemini Flash 當範例，但實作要把 provider 包在 `AiProvider` interface。之後要換 Claude API，只需要替換 worker 裡 provider adapter，其餘 BullMQ、cache、Pub/Sub、WebSocket 都不用改。

### 1.4 Argo CD 是致敬，不是複製

可以借用：

- 拓樸圖思維
- sync/status 語言
- resource node cards
- right drawer / operation panel
- healthy/warning/critical 的狀態辨識

不要使用：

- Argo CD 官方 logo
- 官方商標素材
- 直接照抄 UI layout 或品牌配色

### 1.5 即時通道一律用原生 WebSocket，不要用 Socket.IO

前端 `useHighFrequencyWs` 用的是瀏覽器原生 `new WebSocket(url)`。後端 Gateway 必須也用**原生 ws**（`ws` 套件，掛在 NestJS 的 HTTP server 上），**不要用 Socket.IO**——Socket.IO 有自己的握手與封包格式，原生 `WebSocket` client 連不上去，整條 telemetry/streaming 都會在整合階段壞掉。

協定約定（前後端共用）：

- 訊息一律是 JSON。控制訊息是帶 `type` 的物件（`ping`/`pong`、`machine/subscribe`、`system/connected`）。
- telemetry 推送是 **一個 `TelemetryPoint` 陣列**（前端 hook 直接展開進 buffer）。
- 不要依賴 Socket.IO 的 named event 或 room；client 識別、訂閱表、jobId 對應都由 Gateway 自己用 `Map` 管理。

> 這個取捨的完整理由（Socket.IO 幫你藏了什麼、為何刻意自管、何時該改回去、講稿）見 `docs/adr-001-native-websocket.md`。

---

## 2. 系統架構

```text
┌──────────────────────────────────────────────────────────────────────┐
│ Vue 3 Web                                                             │
│                                                                      │
│  Monitoring domain                    AI Copilot domain              │
│  ┌───────────────────────┐            ┌──────────────────────────┐   │
│  │ useHighFrequencyWs    │            │ CopilotDrawer             │   │
│  │ buffer + rAF batching │            │ job progress + tokens     │   │
│  └───────────┬───────────┘            └──────────────┬───────────┘   │
└──────────────│────────────────────────────────────────│───────────────┘
               │ WebSocket: telemetry                   │ WebSocket: job/ai
               ▼                                        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ NestJS API / Gateway                                                  │
│                                                                      │
│  MonitoringGateway                                                    │
│  - subscribe/unsubscribe machine ids                                  │
│  - heartbeat / reconnect support                                      │
│  - relay QueueEvents                                                  │
│  - psubscribe ai-stream:* and forward tokens                          │
│                                                                      │
│  JobsController / JobsService                                         │
│  - create diagnosis job                                               │
│  - query job status                                                   │
└──────────────┬───────────────────────────────┬───────────────────────┘
               │ enqueue job                    │ write/read
               ▼                                ▼
┌──────────────────────────────┐      ┌────────────────────────────────┐
│ Redis                         │      │ MongoDB                         │
│ - BullMQ queue                │      │ - telemetry time-series         │
│ - Pub/Sub ai-stream:<jobId>   │      │ - errorlogs                     │
│ - ai-cache:<signature>        │      │ - maintenanceRecords            │
│ - ai-lock:<signature>         │      │ - diagnoses                     │
└──────────────┬───────────────┘      └───────────────▲────────────────┘
               │ consume                              │ context/result
               ▼                                      │
┌──────────────────────────────────────────────────────┴───────────────┐
│ Worker process                                                        │
│ - BullMQ processor                                                    │
│ - Redis cache-aside                                                   │
│ - MongoDB context builder                                             │
│ - LLM provider streaming                                              │
│ - publish token/done/error to Redis Pub/Sub                           │
└──────────────────────────────────────────────────────────────────────┘
```

> **現況註記（2026-09-27 審查修復後）**：上圖為起草時的藍圖。`JobsController` 目前只有 `POST /diagnoses`（Zod 驗證＋冪等），圖中「query job status」**未實作**——job 狀態一律經 WS `job/status` 推送，也沒有任何結果讀取端點（`GET /diagnoses/:jobId` 列為 roadmap 012）。Redis 實際職責多於圖中四項：另有 LLM 限流窗 `ai-rpm:*`、worker heartbeat `worker:heartbeat:<instanceId>`、worker 指標快照 `metrics:worker:<instanceId>`。現況資料流見 README「系統架構與資料流」。
> **已變更（012-lite，2026-10-21）**：已有 `GET /diagnoses/:jobId?socketId=[&previousSocketId=]`（`JobsController` 的 `@Get(":jobId")`，邏輯在 `DiagnosisLookupService`）：讀 BullMQ `returnvalue` → MongoDB `diagnoses` → 404，並在重連時改綁進行中的 job；job 狀態仍經 WS `job/status` 推送（`completed` 起帶 `result`）。Redis 另新增 `ai-result:<jobId>`、`ai-fail:<sig>`、`ai-metric:<jobId>`。設計見 ADR-003，現況摘要見 §15.7.6。上段保留為 2026-09-27 的敘述。

### 2.1 推薦 monorepo 結構

```text
flow-gatekeeper/
  .github/workflows/ci.yml
  .specify/
  memory/constitution.md
  specs/
  asyncapi.yaml
  docker-compose.yml
  pnpm-workspace.yaml
  package.json
  .gitignore
  .env.example          # 總覽說明（非載入檔），實際範本在 apps/*/.env.example
  .nvmrc                # Node 版本單一來源（22）
  .spectral.yaml
  apps/
    api/
      src/
        modules/
          config/
          websocket/        # monitoring.gateway、ai-stream-relay、job-status-relay
          jobs/
          history/
          telemetry/
          health/           # GET /healthz（009）
          metrics/          # system/metrics 週期結算（009）
        lib/                # env-schema、telemetry-buffer、ws-origin、mongo-ttl 等純邏輯
        logging/            # pino logger、fatal（let it crash）
        scripts/seed.ts
        healthcheck.ts      # 容器 healthcheck 進入點（探 /healthz）
        main.ts
    worker/
      src/
        ai/                 # provider（AiProvider 介面）、gemini-provider、prompt（PROMPT_VERSION）
        cache/              # signature、redis-store（鎖／限流窗／cache）
        context/
        lib/                # env-schema、heartbeat、liveness、metrics-collector、parse-result、zod-json-schema 等
        processor.ts        # 診斷 job processor（依賴注入、可單測；起草時的 processors/ 目錄未採用）
        diagnosis-repository.ts  # diagnoses／diagnosisTriggers 寫入與索引
        redis.ts            # blocking／command 兩類連線
        healthcheck.ts      # 容器 healthcheck 進入點（讀 heartbeat）
        main.ts
    web/
      src/
        domains/
          monitoring/
          ai-copilot/
        shared/
        styles/theme.css    # 雙主題色值的唯一位置（013 起）
      scripts/screenshots.cjs  # Playwright 截圖劇本（013 起，含 layout shift 量測）
      PRODUCT.md            # 視覺真實來源：產品定位與介面約束（013 起）
      DESIGN.md             # 視覺真實來源：雙主題 token 與元件（013 起）
      design/
        design-spec.md      # 2026-10（013）已退役，保留全文作歷史；原 refs/ 參考圖已移除
  packages/
    contracts/
      src/
        events.ts
        schemas.ts
        jobs.ts
        ws-client.ts        # ClientControlMessageSchema（客戶端→伺服器）
        ai-stream.ts        # AiStreamEventSchema（含 attempt）
        job-status.ts
        metrics.ts          # WorkerMetricsSchema
        http.ts             # CreateDiagnosisBodySchema／ResponseSchema
        index.ts
    shared/
      src/
        index.ts            # 根匯出（遙測門檻等，web 也會匯入）
        logging/            # 只經子路徑 @flow-gatekeeper/shared/logging 匯入
```

> 上面目錄樹已依 2026-09-27 現況更新（起草時列的 `apps/worker/src/processors/` 從未建立，processor 實作為單一檔 `processor.ts`）。

### 2.2 Process 責任邊界

- `apps/api`：HTTP、WebSocket、queue producer、QueueEvents relay、Redis Pub/Sub subscriber。
- `apps/worker`：BullMQ processor、LLM 呼叫、MongoDB context、cache-aside。
- `apps/web`：監控台、WebSocket client、Pinia stores、Copilot UI。
- `packages/contracts`：所有 event/payload/result schema。
- `packages/shared`：跨 runtime 的純工具與 domain types（根匯出，web 也會匯入，例如遙測門檻）；另有 **`@flow-gatekeeper/shared/logging` 子路徑**提供 api／worker 共用的 pino 等級與間隔解析——logging MUST 只經子路徑匯入、不得從根 re-export，否則 pino 會被拉進瀏覽器 bundle。
- 兩個 packages 的 `exports` 都有 `development` condition 指向 `src`：乾淨 clone 不需先 build 即可 typecheck／test，worker（`tsx --conditions=development`）與 web（Vite）的 dev 也直接吃 src；production build 與 api 的 `nest start --watch` 則解析 `dist`。

---

## 3. Part 0：環境前置作業

### 3.1 需要安裝的工具

| 工具 | 建議版本 | 用途 | 確認指令 |
| --- | --- | --- | --- |
| Git | 最新穩定版 | branch、commit、Spec Kit feature flow | `git -v` |
| Node.js | 26（以 repo 根 `.nvmrc`（26.15.1）為準，CI 同讀此檔；root `engines` 要求 `>=26`；Dockerfile 釘 `node:26.15.1-alpine`，2026-12-26 由 22 線升級，見 §15.6「Node 26 與相依資安修補」） | web/api/worker runtime | `node -v` |
| pnpm | 10（以 root `package.json` 的 `packageManager` 為準，現釘 `pnpm@10.34.10`；`corepack enable` 自動取得） | monorepo workspace | `pnpm -v` |
| Docker Desktop | 最新穩定版 | Redis + MongoDB | `docker -v` |
| uv | 最新穩定版 | 安裝 Spec Kit CLI | `uv --version` |
| Claude Code | 最新可用版 | Spec Kit coding agent | `claude --version` |
| mongosh | 可選 | 手動驗證 MongoDB | `mongosh --version` |
| redis-cli | 可選 | 手動驗證 Redis | `redis-cli --version` |

### 3.2 安裝 uv

macOS / Linux：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version
```

Windows PowerShell：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
uv --version
```

如果 Windows 安裝後找不到 `uv`，重開 terminal，或確認 uv 安裝路徑已加到 PATH。

### 3.3 安裝 Node.js 與 pnpm

```bash
node -v
corepack enable   # 依 root package.json 的 packageManager 取得對應 pnpm；或 npm i -g pnpm
pnpm -v
```

使用 Node 26（版本單一來源為 repo 根的 `.nvmrc`，CI 以 `node-version-file: .nvmrc` 讀取、Dockerfile 用 `node:26.15.1-alpine`（tag＋digest 雙釘）；root `engines.node` 要求 `>=26`）。若你用 nvm/nvs/fnm，先切好版本再初始化專案。PATH 上沒有 `pnpm` 時，可一律改用 `corepack pnpm <指令>`（Node 25 起須先 `npm install -g corepack`）。

> 由來：起草時建議 Node 24 LTS、CI 範例寫 Node 20，三處不一致；2026-09-27 審查修復統一為 22 並以 `.nvmrc` 為單一來源（已落地）。

### 3.4 Docker Desktop 檢查

```bash
docker -v
docker compose version
```

Windows 請確認 Docker Desktop 已啟動，且 WSL2 backend 可用。

### 3.5 Gemini API key

到 Google AI Studio 建立 API key。先不急著填，Feature 003 才會真的用到。  
免費層額度與模型可用性會變動，`AI_RPM=8` 是保守預設，實作時以你專案 console 顯示為準。

---

## 4. Part 1：安裝 GitHub Spec Kit 並初始化專案

> 官方安裝方式以 `github/spec-kit` repo 為準。建議用 release tag 鎖版本；如果你只是要快速開始，也可直接安裝 main branch。

### 4.1 安裝 Specify CLI

建議方式：鎖定 release tag。

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@vX.Y.Z
```

快速方式：使用 repo 最新版本。

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

一次性執行、不永久安裝：

```bash
uvx --from git+https://github.com/github/spec-kit.git specify init flow-gatekeeper --integration claude
```

確認：

```bash
specify --help
specify version
specify check
```

### 4.2 初始化專案

如果你要建立新 repo：

```bash
specify init flow-gatekeeper --integration claude
cd flow-gatekeeper
git init
git add -A
git commit -m "chore: initialize spec kit workspace"
```

如果你已在空資料夾內：

```bash
specify init . --integration claude
git init
git add -A
git commit -m "chore: initialize spec kit workspace"
```

Windows 如果需要 PowerShell script：

```bash
specify init flow-gatekeeper --integration claude --script ps
```

### 4.3 認識 slash command

Spec Kit 初始化後，Claude Code 應能使用：

```text
/speckit-constitution
/speckit-specify
/speckit-clarify
/speckit-plan
/speckit-checklist
/speckit-tasks
/speckit-analyze
/speckit-implement
/speckit-converge
```

每個正式 feature 都建議走完整流程。小型補丁可省略部分步驟，但本 side project 是要展示 SDD 能力，所以請保留完整紀錄。

### 4.4 feature branch 命名

分支命名（**示意，不要照抄連續執行**）：

```text
001-foundation-contracts
002-realtime-gateway-history
003-bullmq-ai-streaming
004-frontend-ws-gatekeeper
005-copilot-ui-design
```

每條 feature branch 都要**從 `develop` 開**，做完 merge 回 `develop` 再開下一條：

```bash
git checkout main
git checkout -b 001-foundation-contracts
# ...完成 / merge 後...
git checkout main
git checkout -b 002-realtime-gateway-history
```

不要像 `git checkout -b 001 ... && git checkout -b 002 ...` 連續執行——那會把 002 疊在 001 上、003 疊在 002 上，變成堆疊分支。Spec Kit 會依分支與 spec 資料夾協作；不要在同一個 branch 混多個大 feature。

> **提醒（現行規範，以 `CLAUDE.md` 為準）**：上面與各 feature 章節末的範例指令寫 `git checkout main`／`git merge <branch>`，是起草時的寫法；現行做法是**從 `develop` 開 branch**，驗收後以 `git merge --no-ff <feature-branch>` 併回 `develop`，merge commit 訊息照使用者層級 CLAUDE.md「分支、合併與 tag」（2026-10-18 起：標題 `merge: <分支名稱>：<一句話>`、內文條列）。歷史上 006、007 與數個 fix/docs 分支的 merge commit 仍是 git 預設的 `Merge branch '…'`，2026-10-18 以前的其餘是單行的 `merge(<feature>): 併入 <feature-branch>`——**不改寫既有 git 歷史**，只要求之後的 merge 遵守格式。

---

## 5. Part 2：建立專案憲法

在 Claude Code 執行：

```text
/speckit-constitution
```

貼上：

```text
flow-gatekeeper 是一個致敬 Argo CD 的即時流程監控與 AI 診斷 side project。工程原則如下：

1. Contract-first：WebSocket event、BullMQ payload、AI streaming event 必須先定義於 AsyncAPI 或 Zod schema，再被 API、worker、web 共用。
2. High-frequency UI safety：任何高頻事件不得直接逐筆寫入 Vue reactive state，必須先 buffer，再用 requestAnimationFrame 或節流策略批次提交。
3. Worker isolation：耗時工作、AI API、retry/backoff、rate limit 都在 worker process；API process 不做 long-running task。
4. Dual-channel streaming：job lifecycle 走 BullMQ QueueEvents；AI token streaming 走 Redis Pub/Sub，再由 Gateway 推送 WebSocket。
5. Cache before API：可重複診斷的 AI prompt 必須先查 Redis cache；cache hit 直接回傳 cached result。
6. MongoDB as history：telemetry、error logs、diagnoses、maintenance records 必須可追溯，不能只存在 Redis。
7. Strict TypeScript：web、api、worker、contracts 都使用 strict TS，避免 any 擴散。
8. Secrets hygiene：repo 只提交 .env.example；不得提交 .env、API key、token。
9. Demo first：每個 feature 要保留可重播的 demo 或 seed/mock producer，方便 demo 展示。
10. Design handoff：Claude Design 的結果必須固化成 refs 截圖與 design-spec tokens，coding agent 不得憑空發明視覺。

技術棧：
- Vue 3 + Vite + TypeScript + Pinia + Tailwind
- NestJS + @nestjs/websockets + @nestjs/bullmq
- BullMQ + Redis
- MongoDB
- Gemini Flash 或可替換 LLM provider
- pnpm monorepo
```

> **已變更（2026-10，feature 013）**：上面 prompt 第 10 條「Design handoff：固化成 refs 截圖與 design-spec tokens」是起草時的原文。
> 013 起 design-spec 已退役、`refs/` 已移除，憲章第 II 條「視覺」改指向 `apps/web/PRODUCT.md` 與 `apps/web/DESIGN.md`；現況見憲章與 §15.6「013 UI 全面改版」。

驗收：

```bash
Get-ChildItem memory
Get-Content -Encoding UTF8 memory/constitution.md
git add -A
git commit -m "docs: add flow-gatekeeper engineering constitution"
```

---


## 6. Feature 001：Monorepo、Contracts、Infra、Env

Branch：

```bash
git checkout -b 001-foundation-contracts
```

### 6.1 `/speckit-specify` prompt

```text
建立 flow-gatekeeper 的 monorepo 基礎、即時通訊契約、環境設定與本機 infra。

範圍：
- pnpm workspace。
- apps/web：Vue 3 + Vite + TypeScript + Pinia + Tailwind。
- apps/api：NestJS API + WebSocket Gateway 骨架。
- apps/worker：BullMQ worker 獨立 process 骨架。
- packages/contracts：共用 event/payload/result schema。
- docker-compose.yml：Redis 7 + MongoDB 7。
- .gitignore 與 .env.example。
- asyncapi.yaml：定義 machine/data、machine/subscribe、job/status、ai/token、ai/done、ai/error。
- CI：lint、typecheck、Spectral contract lint。

成功條件：
- docker compose up -d 後 Redis 與 MongoDB 可連線。
- web/api/worker/contracts 都能 pnpm install 與 typecheck。
- .env 不會被 git 追蹤。
- contracts 可被 API、worker、web import。
```

### 6.2 `/speckit-plan` 技術要點

請讓 agent 明確採用：

```text
- package manager：pnpm workspace。
- contracts：**用 Zod 定義 schema 當單一真實來源，TypeScript type 由 `z.infer` 推導**（contract-first，避免型別與執行期驗證各寫一份）；AsyncAPI 作為通訊文件；後續可加 codegen。
- API：NestJS。
- WebSocket：**原生 `ws`（掛在 NestJS HTTP server，path `/ws`），不要用 Socket.IO**（見 1.5）。
- worker：獨立 Node process，使用 BullMQ Worker；LLM provider 包在 `AiProvider` interface 後面（見 1.3）。
- Redis：BullMQ、Pub/Sub、cache 共用 Redis instance，但 connection 要分開。
- MongoDB：Feature 002 建立 collections；Feature 001 只放 docker-compose 與 env。
- CI：GitHub Actions 執行 pnpm install、lint、typecheck、spectral lint asyncapi.yaml。
```

### 6.3 建立 `.gitignore`

```gitignore
# secrets
.env
.env.*
!.env.example

# dependencies
node_modules/
.pnpm-store/

# build outputs
dist/
build/
coverage/

# local logs
*.log
npm-debug.log*
pnpm-debug.log*

# editor / OS
.DS_Store
Thumbs.db
.idea/
.vscode/
```

### 6.4 建立 `.env.example`

```dotenv
# ---- API / Web ----
API_PORT=3000
WEB_PORT=5173
NODE_ENV=development

# ---- Redis: BullMQ / cache / PubSub ----
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=

# ---- MongoDB ----
MONGO_URL=mongodb://127.0.0.1:27017/flow-gatekeeper
MONGO_DB=flow-gatekeeper

# ---- WebSocket ----
WS_AUTH_SECRET=replace_me_dev_only
WS_HEARTBEAT_MS=15000

# ---- Telemetry mock ----
MOCK_TELEMETRY_INTERVAL_MS=50

# ---- AI provider ----
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.5-flash
AI_RPM=8
AI_CACHE_TTL_SECONDS=600
AI_DEDUPE_LOCK_SECONDS=45

# ---- Data lifecycle ----
TELEMETRY_TTL_SECONDS=604800
ERRORLOG_TTL_SECONDS=2592000
```

建立本機 `.env`：

```bash
cp .env.example apps/api/.env
cp .env.example apps/worker/.env
```

Windows PowerShell：

```powershell
Copy-Item .env.example apps/api/.env
Copy-Item .env.example apps/worker/.env
```

確認 `.env` 沒被追蹤：

```bash
git status --short
```

> **已變更，現況**：env 已改為「每個 app 各一份」——根目錄 `.env.example` 現在只是**總覽說明、不要複製**（沒有任何 process 讀根 `.env`），實際範本是 `apps/api/.env.example`（另有 demo 用 `apps/api/.env.demo.example`）、`apps/worker/.env.example`、`apps/web/.env.example`，建立方式為 `Copy-Item apps/api/.env.example apps/api/.env` 等（見 §18、README「快速開始」）。上面範例的 `ERRORLOG_TTL_SECONDS` 從未實作（errorlogs TTL 固定 30 天）；後續新增的變數（`WS_ALLOWED_ORIGINS`、`WORKER_CONCURRENCY`、`REDIS_COMMAND_TIMEOUT_MS`、009 的 `LOG_*`／`METRICS_*`／`HEALTH_PROBE_TIMEOUT_MS` 等）以各 app 的 `.env.example` 為準。資料庫名以 `MONGO_DB` 為準（`MONGO_URL` 路徑中的 db 名不被採用；api 的 `seed.ts` 以 `dotenv/config` 依 cwd 載入 `.env`，與 `main.ts` 明確指定路徑的做法不同，經 `pnpm --filter api seed` 執行時 cwd 即 `apps/api`，結果一致）。

### 6.5 `docker-compose.yml`

```yaml
services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data

  mongo:
    image: mongo:7
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

volumes:
  redis-data: {}
  mongo-data: {}
```

啟動與驗證：

```bash
docker compose up -d
docker compose ps
redis-cli -h 127.0.0.1 -p 6379 ping
mongosh "mongodb://127.0.0.1:27017/flow-gatekeeper" --eval "db.runCommand({ ping: 1 })"
```

如果沒有 `redis-cli` 或 `mongosh`，可先用 `docker compose ps` 確認 container healthy，後面由 app 連線驗證。

> **已變更，現況**：`ports` 已改為只綁 localhost（`"127.0.0.1:6379:6379"`、`"127.0.0.1:27017:27017"`），同網段其他主機連不到；compose 另有 008 的 `demo` profile（seed／api／worker／web）。現況以 repo 的 `docker-compose.yml` 為準。

### 6.6 `pnpm-workspace.yaml`

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

### 6.7 root `package.json`

```json
{
  "name": "flow-gatekeeper",
  "private": true,
  "type": "module",
  "scripts": {
    "lint": "pnpm -r lint",
    "typecheck": "pnpm -r typecheck",
    "test": "pnpm -r test",
    "build": "pnpm -r build",
    "contract:lint": "spectral lint asyncapi.yaml",
    "check": "pnpm contract:lint && pnpm typecheck && pnpm lint && pnpm test"
  },
  "devDependencies": {
    "@stoplight/spectral-cli": "^6.15.0",
    "typescript": "^5.6.0"
  },
  "packageManager": "pnpm@9.0.0"
}
```

> **現況註記**：現為 `pnpm@10.34.10`（升級分支 2026-09-27 升 10.34.5，`fix/20261226-deps-security` 再升 10.34.10；root `package.json` 以 `packageManager` 含 sha512 釘版），上方 reference 保留起草時原貌。

### 6.8 `asyncapi.yaml`

> **現況註記**：下面是 001 起草時的 reference。現行 `asyncapi.yaml` 為 `info.version: 1.4.0`（各版變更見 repo 根 `CHANGELOG.md`）、共 **12 個 channel**（`machine/subscribe`、`machine/subscribed`、`machine/data`、`job/status`、`ai/token`、`ai/done`、`ai/error`、`ping`、`pong`、`system/connected`、`system/unauthorized`、`system/metrics`），`ai/*` 帶 `attempt`、`machine/subscribe` 帶長度上限；並由 `packages/contracts/src/asyncapi-drift.test.ts` 自動比對與 Zod 是否漂移。

```yaml
asyncapi: 2.6.0
info:
  title: flow-gatekeeper Realtime Events
  version: 0.1.0
  description: WebSocket events for telemetry, diagnosis jobs, and AI streaming.

servers:
  local:
    url: ws://localhost:3000/ws
    protocol: ws

channels:
  machine/subscribe:
    publish:
      summary: Client subscribes to machine telemetry.
      message:
        $ref: "#/components/messages/MachineSubscribe"

  machine/data:
    subscribe:
      summary: Server pushes high-frequency machine telemetry.
      message:
        $ref: "#/components/messages/MachineData"

  job/status:
    subscribe:
      summary: Server pushes diagnosis job status.
      message:
        $ref: "#/components/messages/JobStatus"

  ai/token:
    subscribe:
      summary: Server pushes streamed AI token chunks.
      message:
        $ref: "#/components/messages/AiToken"

  ai/done:
    subscribe:
      summary: Server pushes final AI diagnosis.
      message:
        $ref: "#/components/messages/AiDone"

  ai/error:
    subscribe:
      summary: Server pushes AI provider or worker errors.
      message:
        $ref: "#/components/messages/AiError"

components:
  messages:
    MachineSubscribe:
      payload:
        type: object
        required: [type, token, machineIds]
        properties:
          type:
            const: machine/subscribe
          token:
            type: string
          machineIds:
            type: array
            items:
              type: string

    MachineData:
      payload:
        $ref: "#/components/schemas/TelemetryPoint"

    JobStatus:
      payload:
        type: object
        required: [type, jobId, machineId, status]
        properties:
          type:
            const: job/status
          jobId:
            type: string
          machineId:
            type: string
          status:
            enum: [waiting, active, completed, failed]
          progress:
            type: number
            minimum: 0
            maximum: 100
          result:
            $ref: "#/components/schemas/DiagnosisResult"
          error:
            type: string

    AiToken:
      payload:
        type: object
        required: [type, jobId, seq, text]
        properties:
          type:
            const: ai/token
          jobId:
            type: string
          seq:
            type: integer
          text:
            type: string

    AiDone:
      payload:
        type: object
        required: [type, jobId, cached, result]
        properties:
          type:
            const: ai/done
          jobId:
            type: string
          cached:
            type: boolean
          result:
            $ref: "#/components/schemas/DiagnosisResult"

    AiError:
      payload:
        type: object
        required: [type, jobId, code, message]
        properties:
          type:
            const: ai/error
          jobId:
            type: string
          code:
            type: string
          message:
            type: string

  schemas:
    TelemetryPoint:
      type: object
      required: [type, machineId, timestamp, telemetry, state]
      properties:
        type:
          const: machine/data
        machineId:
          type: string
        timestamp:
          type: string
          format: date-time
        telemetry:
          type: object
          required: [temperature, vibration, throughput, errorRate]
          properties:
            temperature:
              type: number
            vibration:
              type: number
            throughput:
              type: number
            errorRate:
              type: number
        state:
          enum: [healthy, warning, critical]

    DiagnosisResult:
      type: object
      required: [summary, severity, likelyCauses, suggestedActions, evidence]
      properties:
        summary:
          type: string
        severity:
          enum: [ok, warning, critical]
        likelyCauses:
          type: array
          items:
            type: string
        suggestedActions:
          type: array
          items:
            type: object
            required: [label, priority]
            properties:
              label:
                type: string
              priority:
                enum: [low, medium, high]
              command:
                type: string
        evidence:
          type: array
          items:
            type: object
            required: [source, excerpt]
            properties:
              source:
                enum: [telemetry, errorlog, maintenance]
              id:
                type: string
              excerpt:
                type: string
```

### 6.9 `packages/contracts`

`packages/contracts/package.json`：

```json
{
  "name": "@flow-gatekeeper/contracts",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "lint": "eslint src --ext .ts"
  },
  "dependencies": {
    "zod": "^3.24.0"
  },
  "devDependencies": {
    "typescript": "^5.6.0"
  }
}
```

`packages/contracts/src/events.ts`：

```ts
import type { DiagnosisResult } from './schemas.js';

export type { DiagnosisResult };

export type MachineState = 'healthy' | 'warning' | 'critical';

export type TelemetryPoint = {
  type: 'machine/data';
  machineId: string;
  timestamp: string;
  telemetry: {
    temperature: number;
    vibration: number;
    throughput: number;
    errorRate: number;
  };
  state: MachineState;
};

export type MachineSubscribe = {
  type: 'machine/subscribe';
  token: string;
  machineIds: string[];
};

export type JobStatus = {
  type: 'job/status';
  jobId: string;
  machineId: string;
  status: 'waiting' | 'active' | 'completed' | 'failed';
  progress?: number;
  result?: DiagnosisResult;
  error?: string;
};

export type AiToken = {
  type: 'ai/token';
  jobId: string;
  seq: number;
  text: string;
};

export type AiDone = {
  type: 'ai/done';
  jobId: string;
  cached: boolean;
  result: DiagnosisResult;
};

export type AiError = {
  type: 'ai/error';
  jobId: string;
  code: string;
  message: string;
};

export type AiStreamEvent = AiToken | AiDone | AiError;
```

> `DiagnosisResult` 不在這裡手寫 type，而是在 `schemas.ts` 用 Zod 定義、再 `z.infer` 推導，這樣執行期驗證與型別共用同一份來源（constitution 第 1 條 contract-first）。

`packages/contracts/src/schemas.ts`：

```ts
import { z } from 'zod';

export const DiagnosisResultSchema = z.object({
  summary: z.string(),
  severity: z.enum(['ok', 'warning', 'critical']),
  likelyCauses: z.array(z.string()),
  suggestedActions: z.array(
    z.object({
      label: z.string(),
      priority: z.enum(['low', 'medium', 'high']),
      command: z.string().optional(),
    }),
  ),
  evidence: z.array(
    z.object({
      source: z.enum(['telemetry', 'errorlog', 'maintenance']),
      id: z.string().optional(),
      excerpt: z.string(),
    }),
  ),
});

export type DiagnosisResult = z.infer<typeof DiagnosisResultSchema>;
```

> worker 拿到 LLM 回傳後，必須用 `DiagnosisResultSchema.parse()` 驗證再寫庫/回傳；parse 失敗就走 `ai/error`，不要把未驗證的物件當結果（見 8.10）。同樣模式可套用到 telemetry/event payload。
>
> **現況註記（2026-09-27）**：contracts 已擴充為 Zod 化的完整契約——`ws-client.ts` 的 `ClientControlMessageSchema`（`machineIds` ≤ 50、每個 ≤ 64、token ≤ 512）、`http.ts` 的 `CreateDiagnosisBodySchema`／`CreateDiagnosisResponseSchema`、`ai-stream.ts` 的 `AiStreamEventSchema`（含 `attempt`）、`job-status.ts` 的 `JobStatusSchema`、`metrics.ts` 的 `WorkerMetricsSchema`，以及 `machine/data` 裸陣列的 `isTelemetryPoint` 守衛。`package.json` 的 `exports` 另加 `development` condition 指向 `src`（見 §2.2）。
>
> **現況註記（2026-09 技術棧升級）**：Zod 已由 3 升至 **4**（上方 `package.json` 的 `"zod": "^3.24.0"` 為起草時的 reference，現為 `^4.6.5`），`zod-to-json-schema` 已移除、改用內建 `z.toJSONSchema()`。伺服器→客戶端控制訊息（`SystemConnected`／`MachineSubscribed`／`Pong`／`SystemUnauthorized`／`SystemMetrics`）與 `TelemetryPoint` 也改以 Zod 定義、型別由 `z.infer` 推導，`asyncapi-drift.test.ts` 因此能逐一比對全部 12 則 message 的結構（`format` 不再略過；`snapshotAt`／`collectedAt`／`timestamp` 以 `z.iso.datetime({ offset: true })` 對齊 asyncapi 的 `date-time`——RFC 3339 須含秒、接受 `Z` 或 `±hh:mm` 時區；Zod 預設只收 `Z`，比文件嚴，故明確開 offset）。`machine/data` 的 runtime 入口仍是手寫 `isTelemetryPoint`（高頻路徑不逐筆 `safeParse`），`TelemetryPointSchema` 只供漂移測試與低頻用途。worker 餵 Gemini `responseJsonSchema` 的 schema 亦改由 `z.toJSONSchema()` 產生（見 `apps/worker/src/lib/zod-json-schema.ts`）。

`packages/contracts/src/index.ts`：

```ts
export * from './schemas.js';
export * from './events.js';
```

### 6.10 Spectral 與 CI

`.spectral.yaml`：

```yaml
extends:
  - spectral:asyncapi
```

`.github/workflows/ci.yml`：

```yaml
name: ci

on:
  push:
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: pnpm/action-setup@v4   # 版本讀 root package.json 的 packageManager
      - uses: actions/setup-node@v5
        with:
          node-version-file: .nvmrc   # Node 版本單一來源（22）；須滿足 engines >=22.12，Dockerfile 另釘 22.23.4
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm contract:lint
      - run: pnpm typecheck
      - run: pnpm lint
      - run: pnpm test
      - run: pnpm build   # 走一次 production 建置路徑（packages build → apps 依 dist 編譯）

  audit:   # 2026-10-23 加入：與 check 並行，只看 prod、high 以上才擋
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v5
        with:
          node-version-file: .nvmrc
      # 不裝依賴、不設 cache：pnpm audit 只讀 lockfile；lockfile 能否安裝由並行的 check job 驗證
      - run: pnpm audit --prod --audit-level=high
```

> 現況：本 repo 的 workflow 由**所有分支的 push** 自動觸發，另保留 `workflow_dispatch`、不設 `pull_request`；只改文件（`docs/**`、`**/*.md`）的 push 不跑，但測試會讀的 `README.md`、`CHANGELOG.md` 與本指南仍會觸發。實際內容見 `.github/workflows/ci.yml`。
> **已變更（2026-10-21）**：2026-06-30 起曾只保留 `workflow_dispatch`（私有 repo 期間暫停自動觸發，見 ADR-002 §7）；第三輪審查 DOC-18 後恢復 push 觸發，理由與推翻紀錄見 §15.6「CI 恢復自動觸發與 flaky 測試」。

> 標榜 SDD 卻沒測試會站不住腳。每個 feature 至少補幾個 **純函式單元測試**當驗收佐證，例如：
>
> - `buildDiagnosisSignature` 的決定性（同輸入同輸出、欄位順序不影響、含 `promptVersion`/`model`）。
> - telemetry batching：`receivedMessages` 與 `renderedBatches` 的關係（rAF 批次成立）。
> - `DiagnosisResultSchema` 對壞 JSON 會丟錯。
>
> 用 Vitest 即可；package 若暫無測試，`test` script 先設成 `vitest run --passWithNoTests`，避免 CI 因空測試失敗。
>
> **已變更**：五個套件都已有測試，現況 `test` script 一律為 `vitest run`（已移除 `--passWithNoTests`，空測試會讓 CI 失敗），見 §15.6。

### 6.11 Feature 001 驗收

```bash
pnpm install
pnpm contract:lint
pnpm typecheck
docker compose up -d
docker compose ps
git status --short
```

通過條件：

- `asyncapi.yaml` 可被 Spectral lint。
- `.env` 不出現在 `git status`。
- Redis/MongoDB container 正常。
- `@flow-gatekeeper/contracts` 可 build/typecheck。

commit：

```bash
git add -A
git commit -m "feat(001): foundation contracts infra and env"
git checkout main
git merge 001-foundation-contracts
```

---

## 7. Feature 002：Realtime Gateway、Telemetry Mock、MongoDB History

Branch：

```bash
git checkout main
git checkout -b 002-realtime-gateway-history
```

### 7.1 `/speckit-specify` prompt

```text
建立 flow-gatekeeper 的 NestJS realtime gateway 與 MongoDB history layer。

範圍：
- WebSocket Gateway 支援 client connect/disconnect、ping/pong heartbeat、machine subscribe/unsubscribe。
- Mock telemetry producer 每 10-50ms 產生 machine telemetry。
- Gateway 只把 telemetry 推給訂閱該 machineId 的 client。
- MongoDB 建立 telemetry time-series collection，TTL 7 天。
- 建立 errorlogs、maintenanceRecords collections 與 seed script。
- 當 telemetry 達到 warning/critical threshold 時寫入 errorlogs。

成功條件：
- 多個 client 訂閱不同 machineIds，只收到自己訂閱的資料。
- telemetry 會寫入 MongoDB time-series collection。
- critical/warning event 會產生 errorlogs。
- heartbeat 與 disconnect cleanup 正常。
```

### 7.2 MongoDB collection 設計

| Collection | 用途 | 索引/TTL |
| --- | --- | --- |
| `telemetry` | 高頻時序資料 | time-series，`timeField: timestamp`，`metaField: metadata`，TTL `TELEMETRY_TTL_SECONDS` |
| `errorlogs` | warning/critical 事件 | index `{ machineId: 1, timestamp: -1 }`；TTL 30 天（2026-09 補上） |
| `maintenanceRecords` | 維修紀錄 | index `{ machineId: 1, performedAt: -1 }` |

`apps/api/src/modules/history/history.service.ts` 範例：

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { MongoClient, Db } from 'mongodb';
import type { MachineState, TelemetryPoint } from '@flow-gatekeeper/contracts';

@Injectable()
export class HistoryService implements OnModuleInit {
  private client!: MongoClient;
  private db!: Db;

  // 記住每台機台「上一個 state」，errorlog 只在狀態轉換時寫，避免高頻洪水。
  private lastState = new Map<string, MachineState>();

  async onModuleInit() {
    this.client = new MongoClient(process.env.MONGO_URL!);
    await this.client.connect();
    this.db = this.client.db(process.env.MONGO_DB ?? 'flow-gatekeeper');
    await this.ensureCollections();
  }

  private async ensureCollections() {
    const names = (await this.db.listCollections().toArray()).map((c) => c.name);

    if (!names.includes('telemetry')) {
      await this.db.createCollection('telemetry', {
        timeseries: {
          timeField: 'timestamp',
          metaField: 'metadata',
          granularity: 'seconds',
        },
        expireAfterSeconds: Number(process.env.TELEMETRY_TTL_SECONDS ?? 604800),
      });
    }

    await this.db.collection('errorlogs').createIndex({ machineId: 1, timestamp: -1 });
    await this.db.collection('maintenanceRecords').createIndex({ machineId: 1, performedAt: -1 });
  }

  /**
   * 一個 tick 的所有機台一起寫，降低 DB round-trip。
   * 注意：呼叫端用 fire-and-forget（void），不要 await 卡住即時推送的 cadence。
   */
  async persistBatch(points: TelemetryPoint[]) {
    if (points.length === 0) return;

    const now = new Date();

    // 1) telemetry：一次 insertMany，而不是逐筆 insertOne。
    const telemetryDocs = points.map((point) => ({
      ...point,
      timestamp: new Date(point.timestamp),
      metadata: { machineId: point.machineId },
    }));

    // 2) errorlogs：只挑「轉換成 warning/critical」的機台。
    const errorDocs: Array<Record<string, unknown>> = [];
    for (const point of points) {
      const prev = this.lastState.get(point.machineId);
      if (point.state !== prev && point.state !== 'healthy') {
        errorDocs.push({
          machineId: point.machineId,
          state: point.state,
          message: `${point.machineId} ${prev ?? 'unknown'} -> ${point.state}`,
          telemetry: point.telemetry,
          timestamp: now,
        });
      }
      this.lastState.set(point.machineId, point.state);
    }

    await this.db.collection('telemetry').insertMany(telemetryDocs, { ordered: false });
    if (errorDocs.length > 0) {
      await this.db.collection('errorlogs').insertMany(errorDocs, { ordered: false });
    }
  }
}
```

> **已變更**：現為有上限 buffer＋每秒批次＋單一 in-flight，`persistBatch` 已不存在；errorlogs TTL 30 天。見 §15.6、ADR-002 §6.4。

### 7.3 Mock telemetry producer

`apps/api/src/modules/telemetry/mock-telemetry.service.ts`：

```ts
import { Injectable } from '@nestjs/common';
import type { TelemetryPoint } from '@flow-gatekeeper/contracts';

const MACHINE_IDS = ['mixer-01', 'press-02', 'pack-03', 'oven-04', 'sorter-05'];

@Injectable()
export class MockTelemetryService {
  private tick = 0;

  nextBatch(): TelemetryPoint[] {
    this.tick += 1;

    return MACHINE_IDS.map((machineId, index) => {
      const noise = Math.sin((this.tick + index * 7) / 12);
      const criticalSpike = this.tick % 240 > 210 && index === 1;
      const warningSpike = this.tick % 180 > 150 && index === 3;

      const temperature = 62 + noise * 8 + (criticalSpike ? 38 : warningSpike ? 18 : 0);
      const vibration = 0.2 + Math.abs(noise) * 0.5 + (criticalSpike ? 1.8 : warningSpike ? 0.8 : 0);
      const throughput = 120 - (criticalSpike ? 45 : warningSpike ? 18 : 0) + noise * 6;
      const errorRate = criticalSpike ? 0.16 : warningSpike ? 0.06 : Math.max(0, noise * 0.01);

      const state =
        temperature > 95 || vibration > 1.7 || errorRate > 0.12
          ? 'critical'
          : temperature > 78 || vibration > 0.9 || errorRate > 0.04
            ? 'warning'
            : 'healthy';

      return {
        type: 'machine/data',
        machineId,
        timestamp: new Date().toISOString(),
        telemetry: {
          temperature: Number(temperature.toFixed(1)),
          vibration: Number(vibration.toFixed(2)),
          throughput: Number(throughput.toFixed(0)),
          errorRate: Number(errorRate.toFixed(3)),
        },
        state,
      };
    });
  }
}
```

### 7.4 WebSocket Gateway 行為

核心需求：

- 用**原生 `ws`** server（掛在 NestJS HTTP server，path `/ws`），不要用 Socket.IO（見 1.5）。
- 自己用 `randomUUID()` 產生 `clientId`，維護 `clientId -> subscribed machineIds`。
- 收到 `{ type: 'machine/subscribe', token, machineIds }`：先驗 token（dev 用 `WS_AUTH_SECRET`），再更新訂閱。
- telemetry producer 每 N ms 產生 batch。
- 對每個 client 只送其訂閱的 machineIds，**送出格式是 `TelemetryPoint` 陣列**。
- `ping` 回 `pong`。
- 持久化用 fire-and-forget，不要 await 卡住推送 cadence。
- disconnect 時清掉 subscription 與 client。
- 對外提供 `send(clientId, payload)`，給 AI relay（8.11）轉發 token/job status 用。

簡化骨架（原生 ws，依 `type` 自行分派，不用 `@SubscribeMessage` 的 event 信封）：

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { WebSocketServer, WebSocket } from 'ws';
import type { Server as HttpServer } from 'node:http';
import { randomUUID } from 'node:crypto';
import { MockTelemetryService } from '../telemetry/mock-telemetry.service.js';
import { HistoryService } from '../history/history.service.js';

type ClientId = string;

@Injectable()
export class MonitoringGateway implements OnModuleInit {
  private wss?: WebSocketServer;
  private clients = new Map<ClientId, WebSocket>();
  private subscriptions = new Map<ClientId, Set<string>>();
  private producerTimer?: NodeJS.Timeout;

  constructor(
    private readonly telemetry: MockTelemetryService,
    private readonly history: HistoryService,
  ) {}

  onModuleInit() {
    const intervalMs = Number(process.env.MOCK_TELEMETRY_INTERVAL_MS ?? 50);
    this.producerTimer = setInterval(() => this.publishTelemetry(), intervalMs);
  }

  /** 由 main.ts 在 app.listen() 後呼叫，與 HTTP 共用同一個 port（ws://localhost:3000/ws）。 */
  attach(server: HttpServer) {
    this.wss = new WebSocketServer({ server, path: '/ws' });
    this.wss.on('connection', (socket) => this.handleConnection(socket));
  }

  private handleConnection(socket: WebSocket) {
    const clientId = randomUUID();
    this.clients.set(clientId, socket);
    this.subscriptions.set(clientId, new Set());
    this.send(clientId, { type: 'system/connected', clientId });

    socket.on('message', (raw) => this.handleMessage(clientId, raw.toString()));
    socket.on('close', () => {
      this.clients.delete(clientId);
      this.subscriptions.delete(clientId);
    });
  }

  private handleMessage(clientId: ClientId, raw: string) {
    let msg: { type?: string; token?: string; machineIds?: string[] };
    try {
      msg = JSON.parse(raw);
    } catch {
      return;
    }

    switch (msg.type) {
      case 'ping':
        this.send(clientId, { type: 'pong', ts: Date.now() });
        break;
      case 'machine/subscribe': {
        const secret = process.env.WS_AUTH_SECRET;
        if (secret && msg.token !== secret) {
          this.send(clientId, { type: 'system/unauthorized' });
          return;
        }
        this.subscriptions.set(clientId, new Set(msg.machineIds ?? []));
        this.send(clientId, { type: 'machine/subscribed', machineIds: msg.machineIds ?? [] });
        break;
      }
    }
  }

  /** 給 AI relay / job status relay 用：把任意 payload 推給單一 client。 */
  send(clientId: ClientId, payload: unknown) {
    const socket = this.clients.get(clientId);
    if (socket?.readyState === WebSocket.OPEN) {
      socket.send(JSON.stringify(payload));
    }
  }

  private publishTelemetry() {
    const points = this.telemetry.nextBatch();

    // 即時推送：只送訂閱者，格式是 TelemetryPoint[]。
    for (const [clientId, machineIds] of this.subscriptions) {
      const selected = points.filter((point) => machineIds.has(point.machineId));
      if (selected.length > 0) {
        this.send(clientId, selected);
      }
    }

    // 持久化與推送解耦：fire-and-forget，批次寫庫（見 7.2 persistBatch）。
    void this.history.persistBatch(points);
  }
}
```

`apps/api/src/main.ts` 要在 `listen` 後把 HTTP server 交給 gateway：

```ts
const app = await NestFactory.create(AppModule);
await app.listen(Number(process.env.API_PORT ?? 3000));
app.get(MonitoringGateway).attach(app.getHttpServer());
```

> **已變更**：現為有上限 buffer＋每秒批次＋單一 in-flight，`persistBatch` 已不存在；errorlogs TTL 30 天。見 §15.6、ADR-002 §6.4。
>
> **現況註記（Gateway 韌性，上方 `MonitoringGateway` 為起草時的 reference）**：
> - **授權**：有設 `WS_AUTH_SECRET` 時，`ai/*`、`job/status`、`system/metrics` 只送通過 `machine/subscribe` token 的連線；未設時連上即授權。錯誤 token 仍回 `system/unauthorized`。
> - **違規關閉**：同一連線畸形訊息（無法解析、schema 不符）或錯誤 token 累計 10 次，以 close code `1008` 關閉（**已變更**：2026-10-18 起超過每連線入站速率也計違規，見 §15.6「第三輪審查 quick-fix」）；有設 `WS_AUTH_SECRET` 時，連線在 `WS_AUTH_GRACE_MS`（預設 10000）內未通過 token 也以 `1008` 關閉（由獨立的授權 sweep 檢查，間隔 `min(WS_HEARTBEAT_MS, WS_AUTH_GRACE_MS)`，實際關閉時間 ≤ grace + 該間隔）。
> - **心跳**：伺服器端探活改為帶 nonce 的協定層 ping，pong 必須原樣帶回才算存活；未經請求或 nonce 不符的 pong 不算（瀏覽器與 `ws` 自動回應）。應用層 `ping`→`pong` 訊息仍保留供前端量 RTT（**已變更**：2026-10-18 起 web 連上即送第一次 ping；Gateway 關閉協定層 `autoPong`，client 送來的協定層 ping frame 不回應，應用層 pong 在送出緩衝超過高水位時照回，見 §15.6「第三輪審查 quick-fix」）。
> - **慢 client 與連線上限**：`bufferedAmount` 超過 `WS_SEND_HIGH_WATER_BYTES`（預設 1 MiB）即略過高頻流推送（遙測批次與 `ai/token`；`ai/done`／`ai/error`／`job/status` 等終態與控制訊息照送，漏掉的 token 由 `ai/done` 補齊），連續 3 個心跳 tick 超標則 terminate；連線數達 `MAX_WS_CONNECTIONS`（預設 500）時 upgrade 回 HTTP 503；有設 `WS_AUTH_SECRET` 時，未授權連線另有子上限 `max(10, floor(20% × MAX_WS_CONNECTIONS))`，達到亦回 503（限制未授權者可佔的總名額，持 token 的新連線池滿時同樣 503；**已變更**：2026-10-18 起子上限為 `max(1, min(MAX − 1, max(10, floor(20% × MAX))))`，見 §15.6「第三輪審查 quick-fix」）。
> - **relay 日誌**：Redis／QueueEvents 錯誤日誌改為轉態節流——轉態（正常↔故障）時各記一則，故障期間每 30 秒至多一則，斷線期間不刷屏。
> - 見 §15.6「第二輪審查修復」。

### 7.5 Seed maintenance records

`apps/api/src/scripts/seed.ts`：

```ts
import { MongoClient } from 'mongodb';

const client = new MongoClient(process.env.MONGO_URL ?? 'mongodb://127.0.0.1:27017/flow-gatekeeper');

await client.connect();
const db = client.db(process.env.MONGO_DB ?? 'flow-gatekeeper');

await db.collection('maintenanceRecords').deleteMany({});
await db.collection('maintenanceRecords').insertMany([
  {
    machineId: 'press-02',
    performedAt: new Date(Date.now() - 1000 * 60 * 60 * 4),
    summary: 'Replaced vibration damper. Operator noted mild overheating after restart.',
  },
  {
    machineId: 'oven-04',
    performedAt: new Date(Date.now() - 1000 * 60 * 60 * 18),
    summary: 'Temperature sensor calibration completed.',
  },
]);

await client.close();
```

`apps/api/package.json` 要有對應 script（後面 `pnpm --filter api seed` 才跑得起來）：

```json
{
  "scripts": {
    "start:dev": "nest start --watch",
    "seed": "tsx src/scripts/seed.ts"
  }
}
```

### 7.6 Feature 002 驗收

```bash
docker compose up -d
pnpm --filter api start:dev
pnpm --filter api seed
```

因為 Gateway 採**原生 ws**，可直接用 `wscat` 連線驗證：

```bash
wscat -c ws://localhost:3000/ws
# 連上後送：
> {"type":"machine/subscribe","token":"replace_me_dev_only","machineIds":["press-02"]}
```

應陸續收到 `system/connected`、`machine/subscribed`，以及 `TelemetryPoint` 陣列。完整整合驗收在 Feature 004 用前端做。

通過條件：

- 多 client 訂閱不同 machineIds 不串資料。
- MongoDB `telemetry` 有資料。
- `errorlogs` 有 warning/critical 事件。
- client disconnect 後 `subscriptions` map 被清理。

commit：

```bash
git add -A
git commit -m "feat(002): realtime gateway telemetry mock and mongo history"
git checkout main
git merge 002-realtime-gateway-history
```

---

## 8. Feature 003：BullMQ Worker、AI Streaming、Redis Cache

Branch：

```bash
git checkout main
git checkout -b 003-bullmq-ai-streaming
```

### 8.1 `/speckit-specify` prompt

```text
建立 flow-gatekeeper 的 BullMQ 診斷任務、獨立 worker process、AI streaming、Redis cache-aside、MongoDB diagnosis persistence。

範圍：
- API 提供 POST /diagnoses 建立 diagnosis job。
- BullMQ queue 使用 Redis，設定 limiter、attempts、exponential backoff。
- Worker 獨立 process 消化 job。
- Worker 先用 prompt signature 查 Redis ai-cache。
- Cache miss 才呼叫 LLM provider streaming。
- Worker 每個 token publish 到 Redis Pub/Sub channel ai-stream:<jobId>。
- Gateway 訂閱 ai-stream:*，把 token/done/error 轉發給對應 client。
- Worker 讀 MongoDB 最近 telemetry/errorlogs/maintenanceRecords 組 prompt。
- Final diagnosis 寫入 MongoDB diagnoses collection。

成功條件：
- 連續觸發 20 個 diagnosis request 不超過 AI_RPM。
- Cache hit 回傳 cached:true 且不呼叫 LLM。
- Worker 掛掉時 API/Gateway 不崩潰。
- 前端可看到 token streaming 與 job status。
```

### 8.2 先做 Gemini smoke test

在接 queue 前先確認 API key 與模型可用。

`apps/worker/src/ai/smoke-gemini.ts`：

```ts
import 'dotenv/config';
import { GoogleGenerativeAI } from '@google/generative-ai';

const key = process.env.GEMINI_API_KEY;
if (!key) throw new Error('GEMINI_API_KEY is missing');

const modelName = process.env.GEMINI_MODEL ?? 'gemini-2.5-flash';
const genAI = new GoogleGenerativeAI(key);
const model = genAI.getGenerativeModel({ model: modelName });

const result = await model.generateContent('Reply with one short sentence: flow-gatekeeper ready.');
console.log(result.response.text());
```

執行：

```bash
pnpm --filter worker smoke:gemini
```

若失敗，先修 API key、模型名稱或帳號額度，不要急著接 BullMQ。

> **已變更，現況**：worker 已由 `@google/generative-ai` 遷移至 **`@google/genai`**（`GoogleGenAI` client、`generateContentStream`），`smoke-gemini.ts` 同步改寫；上面程式碼保留為起草時的 reference。現況見 §15.6。

### 8.3 Queue constants 與 payload

`packages/contracts/src/jobs.ts`：

```ts
export const DIAGNOSIS_QUEUE = 'diagnosis';

export type DiagnosisJobPayload = {
  jobId: string;
  machineId: string;
  requestedBy: string;
  requestedAt: string;
  windowMinutes: number;
  promptVersion: string;
};
```

> **已變更，現況**：`DiagnosisJobPayload` **已移除 `promptVersion`**——prompt 內容住在 worker，版本也改由 worker `ai/prompt.ts` 匯出的 `PROMPT_VERSION` 自行放進 cache signature（版本與內容同處，改 prompt 不會忘記升版）；`jobId` 可由前端帶入作 idempotency key。見 `packages/contracts/src/jobs.ts`。

`packages/contracts/src/index.ts`（在 6.9 既有的 schemas/events 之外，補上 jobs；三者都要保留，worker 才 import 得到 `DiagnosisResultSchema`）：

```ts
export * from './schemas.js';
export * from './events.js';
export * from './jobs.js';
```

### 8.4 API 建立 job

`apps/api/src/modules/jobs/jobs.service.ts`：

```ts
import { Injectable } from '@nestjs/common';
import { InjectQueue } from '@nestjs/bullmq';
import { Queue } from 'bullmq';
import { randomUUID } from 'node:crypto';
import { DIAGNOSIS_QUEUE, type DiagnosisJobPayload } from '@flow-gatekeeper/contracts';
import { AiStreamRelayService } from '../websocket/ai-stream-relay.service.js';

@Injectable()
export class JobsService {
  constructor(
    @InjectQueue(DIAGNOSIS_QUEUE) private readonly queue: Queue<DiagnosisJobPayload>,
    private readonly relay: AiStreamRelayService,
  ) {}

  async createDiagnosis(machineId: string, requestedBy: string, socketId: string) {
    const jobId = randomUUID();

    // 關鍵：把 jobId 綁到觸發的 WS client，relay 才知道 token/job status 要推給誰。
    // socketId 是前端從 system/connected 收到的 clientId。
    this.relay.bindJobToClient(jobId, socketId);

    const payload: DiagnosisJobPayload = {
      jobId,
      machineId,
      requestedBy,
      requestedAt: new Date().toISOString(),
      windowMinutes: 5,
      promptVersion: 'diagnosis-v1',
    };

    await this.queue.add('diagnose-machine', payload, {
      jobId,
      removeOnComplete: { age: 3600, count: 1000 },
      removeOnFail: { age: 86400, count: 5000 },
      attempts: 3,
      backoff: { type: 'exponential', delay: 5000 },
    });

    return { jobId, machineId, status: 'waiting' as const };
  }
}
```

> **綁定的邊界要講清楚**：`jobId -> clientId` 是記憶體 Map，client 一旦重連，`clientId` 會換新，舊綁定就失效。正式做法是讓前端「重連後用 jobId 重新訂閱」，或把對應關係寫進 Redis（key `ai-job-client:<jobId>`，短 TTL）。Side project demo 用記憶體 Map 可接受，但 README/驗收要註明這個限制。

`apps/api/src/modules/jobs/jobs.controller.ts`：

```ts
import { Body, Controller, Post } from '@nestjs/common';
import { JobsService } from './jobs.service.js';

@Controller('diagnoses')
export class JobsController {
  constructor(private readonly jobs: JobsService) {}

  @Post()
  create(@Body() body: { machineId: string; requestedBy?: string; socketId: string }) {
    return this.jobs.createDiagnosis(
      body.machineId,
      body.requestedBy ?? 'demo-user',
      body.socketId,
    );
  }
}
```

> 前端按下 Diagnose 時，POST body 要帶上目前的 `socketId`（即連線時收到的 `clientId`）。沒有 `socketId` 就無法把 streaming 推回正確的 client。

> **已變更，現況：Zod 驗證＋冪等**（上面 service／controller 為起草時的形狀，保留作 reference）。controller 先要求 `Content-Type: application/json`（否則 `415`），再以 contracts 的 `CreateDiagnosisBodySchema` `safeParse`（`machineId` `^[a-z0-9-]{1,32}$`、`socketId` 必須是 uuid、`requestedBy` ≤ 64、可選 `jobId` uuid；不符回 `400`，只回 issue 路徑與代碼）。service 先比對機台名冊（`@flow-gatekeeper/contracts` 的 `MACHINE_IDS`，`packages/contracts/src/machines.ts`，api Gateway／mock telemetry 與 web 共用單一來源），格式合法但不在名冊的 `machineId` 在綁定與入列之前即回 `404`（名冊檢查先於冪等檢查），避免亂數 id 每次 cache miss 都真的打 LLM。service 以前端產生的 `jobId` 作 idempotency key：綁定在任何 await 之前建立；job 仍在進行中時同 jobId 重送回同一結果但**不改綁**（job 已 completed、綁定在 10 s 寬限內保留時回 `409`「jobId 已使用過」，2026-10-18 第三輪審查 AR-5）；同 jobId 不同機台、或 job 已入列而綁定已失效回 `409`；入列設 5 秒逾時，逾時或 Redis 不可用回 `503`。成功為 Nest `@Post()` 預設的 `201`。進 controller 之前的 body 解析由全域 `HttpExceptionFilter` 收尾（2026-10-18 第三輪審查 API-7／API-17）：body 不是合法 JSON 回 `400 {statusCode, message: "Invalid JSON body"}`、超過 16 kb 回 `413 {statusCode, message: "Payload too large"}`，固定英文、不回顯本文，見 `apps/api/src/http/http-exception.filter.ts`。見 `apps/api/src/modules/jobs/jobs.controller.ts`、`jobs.service.ts` 與 §15.6。
>
> **現況（第二輪審查修復）**：驗證通過後依序檢查——`machineId` 不在名冊（`mixer-01`、`press-02`、`pack-03`、`oven-04`、`sorter-05`）回 `404`；`socketId` 對應的 WS 連線不在線或未授權回 `409`（`{statusCode:409,error:"Conflict",message:"WebSocket 連線不存在或未授權，請重新連線後再發起診斷"}`）；最後才走 `jobId` 冪等（既有 `409` 條件不變）。一鍵 demo 經 nginx 另有 `429` 限流。見 §15.6。

### 8.5 BullMQ limiter

> **已變更，現況：不再使用 BullMQ limiter。** 它計的是 job 啟動數而非 LLM 呼叫數——cache 命中、等待他人結果的 job 與每次重試都吃額度。現改為 worker **取得去重鎖且再查 cache 仍未命中後**，對 Redis 固定窗 `ai-rpm:<分鐘序號>` `INCR`（TTL 兩個窗長）；超過 `AI_RPM` 即 `job.moveToDelayed()` 延後到下一窗起點（加 0–2 秒抖動）並丟 `DelayedError`，不消耗 attempts、不打擾前端；延後期間 api 的 job-status relay 把 QueueEvents `delayed` 以 `job/status: waiting` 轉發並每 15 秒補送（到期逾 5 秒寬限即停），避免前端 45 秒 watchdog 把仍在排隊的 job 判成逾時。`concurrency` 改由 `WORKER_CONCURRENCY` 設定。下面程式碼保留為起草時的 reference。

`apps/api/src/modules/jobs/jobs.module.ts` 與 worker 都要使用相同 queue name。Limiter 建議放 worker 建立處：

```ts
import { Worker } from 'bullmq';
import { DIAGNOSIS_QUEUE } from '@flow-gatekeeper/contracts';

const connection = {
  host: process.env.REDIS_HOST ?? '127.0.0.1',
  port: Number(process.env.REDIS_PORT ?? 6379),
};

const worker = new Worker(
  DIAGNOSIS_QUEUE,
  async (job) => {
    // process job
  },
  {
    connection,
    concurrency: 2,
    limiter: {
      max: Number(process.env.AI_RPM ?? 8),
      duration: 60_000,
    },
  },
);
```

### 8.6 Redis connection 分工

不要把 BullMQ connection、publisher、subscriber 混用：

```ts
import IORedis from 'ioredis';

export function createRedisConnection() {
  return new IORedis({
    host: process.env.REDIS_HOST ?? '127.0.0.1',
    port: Number(process.env.REDIS_PORT ?? 6379),
    maxRetriesPerRequest: null,
  });
}

export const queueConnection = createRedisConnection();
export const pubConnection = createRedisConnection();
export const subConnection = createRedisConnection();
export const cacheConnection = createRedisConnection();
```

> **已變更，現況：連線分兩類。** `maxRetriesPerRequest: null` 只留給 blocking 連線（BullMQ Worker、QueueEvents、Pub/Sub subscriber）；一般 command 連線（worker 的 cache／pub、api 的 producer／health／metrics）改為有限重試＋`commandTimeout`（worker `REDIS_COMMAND_TIMEOUT_MS`，預設 5000），Redis 斷線時命令會 reject，processor 才走得到錯誤／重試路徑、`POST /diagnoses` 才能回 `503` 而不是永久掛住。兩端都讀 `REDIS_PASSWORD`。見 `apps/worker/src/redis.ts`。

### 8.7 Cache signature

簽章不要含秒級 timestamp，否則永遠 miss。也不要太粗，否則不同問題撞同一份診斷。

```ts
import { createHash } from 'node:crypto';

export function buildDiagnosisSignature(input: {
  machineId: string;
  state: string;
  topErrorCodes: string[];
  promptVersion: string;
  model: string;
}) {
  const stable = JSON.stringify({
    machineId: input.machineId,
    state: input.state,
    topErrorCodes: [...input.topErrorCodes].sort(),
    promptVersion: input.promptVersion,
    model: input.model,
  });

  return createHash('sha256').update(stable).digest('hex').slice(0, 24);
}
```

> **已變更，現況**：簽章另含 **`providerId`**（`AiProvider.id`）——不同供應商可能用同名模型字串，換供應商不應共用快取；`promptVersion` 取自 worker 的 `PROMPT_VERSION`、`model` 取自 `AiProvider.model`。見 `apps/worker/src/cache/signature.ts`。

### 8.8 Context builder

`apps/worker/src/context/context-builder.ts`：

```ts
import { MongoClient } from 'mongodb';

export async function buildDiagnosisContext(input: {
  mongo: MongoClient;
  machineId: string;
  windowMinutes: number;
}) {
  const db = input.mongo.db(process.env.MONGO_DB ?? 'flow-gatekeeper');
  const since = new Date(Date.now() - input.windowMinutes * 60_000);

  const telemetryAgg = await db.collection('telemetry').aggregate([
    { $match: { 'metadata.machineId': input.machineId, timestamp: { $gte: since } } },
    {
      $group: {
        _id: '$metadata.machineId',
        avgTemp: { $avg: '$telemetry.temperature' },
        maxTemp: { $max: '$telemetry.temperature' },
        avgVibration: { $avg: '$telemetry.vibration' },
        maxVibration: { $max: '$telemetry.vibration' },
        avgErrorRate: { $avg: '$telemetry.errorRate' },
        maxErrorRate: { $max: '$telemetry.errorRate' },
        count: { $sum: 1 },
      },
    },
  ]).toArray();

  const errorlogs = await db.collection('errorlogs')
    .find({ machineId: input.machineId, timestamp: { $gte: since } })
    .sort({ timestamp: -1 })
    .limit(5)
    .toArray();

  const maintenance = await db.collection('maintenanceRecords')
    .find({ machineId: input.machineId })
    .sort({ performedAt: -1 })
    .limit(3)
    .toArray();

  const latest = await db.collection('telemetry')
    .find({ 'metadata.machineId': input.machineId })
    .sort({ timestamp: -1 })
    .limit(1)
    .toArray();

  // 給 cache signature 用：當前狀態 + 近期錯誤類型，cache 才會反映嚴重度。
  const latestState = String(latest[0]?.state ?? 'unknown');
  const topErrorCodes = errorlogs.map((e) => String(e.state ?? 'unknown'));

  return {
    telemetrySummary: telemetryAgg[0] ?? null,
    errorlogs,
    maintenance,
    latestState,
    topErrorCodes,
  };
}
```

### 8.9 Prompt builder

```ts
export function buildPrompt(input: {
  machineId: string;
  context: {
    telemetrySummary: unknown;
    errorlogs: unknown[];
    maintenance: unknown[];
  };
}) {
  return `
You are an industrial operations assistant for flow-gatekeeper.

Machine: ${input.machineId}

Most important recent errors:
${JSON.stringify(input.context.errorlogs, null, 2)}

Telemetry aggregate:
${JSON.stringify(input.context.telemetrySummary, null, 2)}

Recent maintenance records:
${JSON.stringify(input.context.maintenance, null, 2)}

Return a concise diagnosis as JSON with this shape:
{
  "summary": "string",
  "severity": "ok | warning | critical",
  "likelyCauses": ["string"],
  "suggestedActions": [
    { "label": "string", "priority": "low | medium | high", "command": "optional string" }
  ],
  "evidence": [
    { "source": "telemetry | errorlog | maintenance", "id": "optional string", "excerpt": "string" }
  ]
}
`.trim();
}
```

> **已變更，現況**：prompt 內手寫的 JSON 結構描述已不再是唯一約束——worker 由 `DiagnosisResultSchema` 產生 JSON Schema（`lib/zod-json-schema.ts`），經 `responseJsonSchema` 交給 adapter 走 Gemini 原生 structured output；`parseResult` 退為最後防線。`ai/prompt.ts` 另匯出 `PROMPT_VERSION`（目前 `diagnosis-v2`——改為內嵌 JSON Schema 時由 `diagnosis-v1` 升版，舊 cache 隨之失效）。

### 8.9.1 AI provider 隔離（換 LLM 不動主邏輯）

決策 1.3 說 provider 要包在 interface 後面。worker 主邏輯只依賴這個 interface，換 Claude API 只要再寫一個 adapter。

`apps/worker/src/ai/provider.ts`：

```ts
export interface AiProvider {
  /**
   * 串流回傳診斷文字；每段 token 觸發 onToken，最後回傳完整文字。
   * 不在這裡解析 JSON，解析與 schema 驗證留在 worker。
   */
  streamDiagnosis(prompt: string, onToken: (text: string) => Promise<void> | void): Promise<string>;
}
```

`apps/worker/src/ai/gemini-provider.ts`：

```ts
import { GoogleGenerativeAI } from '@google/generative-ai';
import type { AiProvider } from './provider.js';

export class GeminiProvider implements AiProvider {
  private readonly model;

  constructor(apiKey: string, modelName: string) {
    this.model = new GoogleGenerativeAI(apiKey).getGenerativeModel({ model: modelName });
  }

  async streamDiagnosis(prompt: string, onToken: (text: string) => Promise<void> | void) {
    const stream = await this.model.generateContentStream(prompt);
    let full = '';
    for await (const chunk of stream.stream) {
      const text = chunk.text();
      if (!text) continue;
      full += text;
      await onToken(text);
    }
    return full;
  }
}
```

> 未來要換 Claude，就新增 `claude-provider.ts implements AiProvider`，worker 只改一行 `const ai = new GeminiProvider(...)`。

> **已變更，現況：介面形狀擴充、SDK 遷移至 `@google/genai`**（上面兩段為起草時的形狀）。`AiProvider` 現為 `{ readonly id; readonly model; streamDiagnosis({ prompt, signal, responseJsonSchema?, onToken }) → { text, finishReason, usage? } }`：`signal` 由核心以 `AbortSignal.timeout(AI_TIMEOUT_MS)` 建立、adapter MUST 交給 SDK 讓逾時真的中止 HTTP 串流；`finishReason` 正規化為 `stop｜max_tokens｜safety｜other`；錯誤一律丟 `AiProviderError{ retryable, code }`，`retryable=false`（金鑰缺失／無效、權限不足、請求格式錯）由核心轉 BullMQ `UnrecoverableError`。`GeminiProvider` 缺金鑰時直接丟不可重試的 `provider_error`；`gemini-2.5-flash` 系列送 `thinkingBudget: 0`；3.x 以後的 `flash`／`flash-lite` 送 `thinkingLevel: MEDIUM`（它們不接受 `thinkingBudget: 0`）；`gemini-2.5-pro`、3.x pro 等其他變體不送（見 §15.6「Gemini 3.5 flash-lite 升級」）。換 Claude 時需對應 system／user 分開、`max_tokens` 必填、`stop_reason` → `finishReason`、錯誤分類（`overloaded`／`rate_limit` 可重試）。見 `apps/worker/src/ai/provider.ts`、`gemini-provider.ts`。

### 8.10 Worker processor

> **已變更，現況**（下面整段 `main.ts` 為起草時的 reference，保留不改）：processor 已抽成 `apps/worker/src/processor.ts`（依賴注入、可單測），`main.ts` 只負責組裝。與下方草稿的差異：
>
> - **去重真正生效**：鎖值用 `randomUUID()`、釋放用 Lua compare-and-del（只刪自己的鎖）；等待者搶到鎖後**再查一次 cache**；啟動時驗證 `AI_DEDUPE_LOCK_SECONDS × 1000 ≥ AI_TIMEOUT_MS + 5000`（5 秒餘裕），鎖不會比 LLM 呼叫先過期。
> - **LLM 限流**移到取鎖後的 Redis 固定窗（見 §8.5 現況）。
> - **逾時**：`AbortSignal.timeout(AI_TIMEOUT_MS)` 交給 provider，真正中止底層串流；逾時後的殭屍串流不再送 token。
> - **重試語意**：非最終嘗試的失敗只記 log 後 throw（交 BullMQ 退避），**不** publish `ai/error`；最終嘗試或不可重試錯誤才送。所有 `ai/*` 事件帶 `attempt`，前端換輪清空串流文字；stalled 重派時 `attempt` 不變、`seq` 從 0 重播，前端以同輪 `seq` 0 判定重播並清空（**已變更**：2026-10-18 起改以同輪 `seq <= lastSeq` 判定，見 §15.6「第三輪審查 quick-fix」）。
> - **寫入順序**：先 insert `diagnoses`（`jobId` unique index，建立衝突時退回非 unique 並記 error；重啟時若只剩退回留下的同鍵非 unique 索引擋路，會先探測重複資料是否已清——已清才移除並重建 unique，未清則保留既有索引只記 error；多副本同時啟動互相踩到 drop／重建時視為目的已達成，不會退回）再寫 cache，最後寫 `diagnosisTriggers`（TTL 30 天）；cache 讀回一律 `safeParse`，不合 schema 即刪除並視為 miss。
> - **關閉**：收到 SIGTERM 先立旗標，dedupe 等待中的 job 立即交回佇列，`worker.close()` 只需等真正在打 LLM 的 job（`stop_grace_period` 45s 維持；**已變更**：2026-10-18 起另有行程內總時限 `AI_TIMEOUT_MS`＋10 s；第二次訊號立即退出，但第一次訊號後 1 秒內的同名訊號視為重送、忽略，見 §15.6「第三輪審查 quick-fix」）。heartbeat 依處理槽進度判斷卡死。
> - **env fail-fast**：以 Zod 驗證（`apps/worker/src/lib/env-schema.ts`），留空套預設、非法即 exit 1；`GEMINI_API_KEY` 任何環境皆可留空。

`apps/worker/src/main.ts`（起草時的 reference）：

```ts
import 'dotenv/config';
import { Worker } from 'bullmq';
import { MongoClient } from 'mongodb';
import {
  DIAGNOSIS_QUEUE,
  DiagnosisResultSchema,
  type DiagnosisJobPayload,
  type DiagnosisResult,
} from '@flow-gatekeeper/contracts';
import { createRedisConnection } from './redis.js';
import { buildDiagnosisContext } from './context/context-builder.js';
import { buildDiagnosisSignature } from './cache/signature.js';
import { buildPrompt } from './ai/prompt.js';
import { GeminiProvider } from './ai/gemini-provider.js';
import type { AiProvider } from './ai/provider.js';

const queueConnection = createRedisConnection();
const pub = createRedisConnection();
const cache = createRedisConnection();
const mongo = new MongoClient(process.env.MONGO_URL!);
await mongo.connect();

const modelName = process.env.GEMINI_MODEL ?? 'gemini-2.5-flash';
// 換 LLM 只改這一行；其餘邏輯只依賴 AiProvider interface（見 1.3 / 8.9.1）。
const ai: AiProvider = new GeminiProvider(process.env.GEMINI_API_KEY!, modelName);

const CACHE_TTL = Number(process.env.AI_CACHE_TTL_SECONDS ?? 600);
const LOCK_TTL = Number(process.env.AI_DEDUPE_LOCK_SECONDS ?? 45);

async function publish(jobId: string, event: unknown) {
  await pub.publish(`ai-stream:${jobId}`, JSON.stringify(event));
}

async function saveDiagnosis(machineId: string, jobId: string, result: DiagnosisResult, cached: boolean) {
  const db = mongo.db(process.env.MONGO_DB ?? 'flow-gatekeeper');
  await db.collection('diagnoses').insertOne({ machineId, jobId, cached, result, createdAt: new Date() });
}

/** 從串流文字抽 JSON 並用 Zod 驗證；驗證失敗就丟錯（由 failed handler 轉成 ai/error）。 */
function parseResult(text: string): DiagnosisResult {
  const start = text.indexOf('{');
  const end = text.lastIndexOf('}');
  if (start === -1 || end === -1 || end <= start) {
    throw new Error('AI response does not contain JSON object');
  }
  return DiagnosisResultSchema.parse(JSON.parse(text.slice(start, end + 1)));
}

const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

const worker = new Worker<DiagnosisJobPayload>(
  DIAGNOSIS_QUEUE,
  async (job) => {
    const payload = job.data;
    await job.updateProgress(5);

    const context = await buildDiagnosisContext({
      mongo,
      machineId: payload.machineId,
      windowMinutes: payload.windowMinutes,
    });

    // signature 含「當前 state」，cache 才會反映嚴重度，不會把舊 critical 診斷命中現在 healthy 的機台。
    const signature = buildDiagnosisSignature({
      machineId: payload.machineId,
      state: context.latestState,
      topErrorCodes: context.topErrorCodes,
      promptVersion: payload.promptVersion,
      model: modelName,
    });

    const cacheKey = `ai-cache:${signature}`;
    const lockKey = `ai-lock:${signature}`;

    const replyCached = async () => {
      const hit = await cache.get(cacheKey);
      if (!hit) return false;
      const result = JSON.parse(hit) as DiagnosisResult;
      await publish(payload.jobId, { type: 'ai/done', jobId: payload.jobId, cached: true, result });
      await job.updateProgress(100);
      return true;
    };

    // 1) cache hit 直接回。
    if (await replyCached()) return;

    // 2) dedupe lock：同 signature 同時間只有一個 worker 真的打 LLM。
    const locked = await cache.set(lockKey, '1', 'EX', LOCK_TTL, 'NX');
    if (!locked) {
      // 別人正在算：短暫等待後改吃 cache，避免重複消耗 RPM。
      for (let i = 0; i < 10; i++) {
        await sleep(500);
        if (await replyCached()) return;
      }
      // 仍沒有結果就放行自己算（lock 可能已過期）。
    }

    try {
      const prompt = buildPrompt({ machineId: payload.machineId, context });
      let seq = 0;
      await job.updateProgress(20);

      const fullText = await ai.streamDiagnosis(prompt, async (text) => {
        await publish(payload.jobId, { type: 'ai/token', jobId: payload.jobId, seq: seq++, text });
      });

      const result = parseResult(fullText);
      await cache.set(cacheKey, JSON.stringify(result), 'EX', CACHE_TTL);
      await saveDiagnosis(payload.machineId, payload.jobId, result, false);
      await publish(payload.jobId, { type: 'ai/done', jobId: payload.jobId, cached: false, result });
      await job.updateProgress(100);
      return result;
    } finally {
      await cache.del(lockKey);
    }
  },
  {
    connection: queueConnection,
    concurrency: 2,
    limiter: {
      max: Number(process.env.AI_RPM ?? 8),
      duration: 60_000,
    },
  },
);

worker.on('failed', async (job, err) => {
  if (!job) return;
  await publish(job.data.jobId, {
    type: 'ai/error',
    jobId: job.data.jobId,
    code: 'worker_failed',
    message: err.message,
  });
});

process.on('SIGTERM', async () => {
  await worker.close();
  await mongo.close();
  process.exit(0);
});
```

### 8.11 Gateway 轉發 AI Pub/Sub 與 QueueEvents

`apps/api/src/modules/websocket/ai-stream-relay.service.ts`：

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import IORedis from 'ioredis';
import { MonitoringGateway } from './monitoring.gateway.js';

@Injectable()
export class AiStreamRelayService implements OnModuleInit {
  private sub!: IORedis;
  private jobRooms = new Map<string, string>(); // jobId -> clientId

  constructor(private readonly gateway: MonitoringGateway) {}

  bindJobToClient(jobId: string, clientId: string) {
    this.jobRooms.set(jobId, clientId);
  }

  async onModuleInit() {
    // subscriber connection 專用，不要拿去跑一般 command。
    this.sub = new IORedis({
      host: process.env.REDIS_HOST ?? '127.0.0.1',
      port: Number(process.env.REDIS_PORT ?? 6379),
    });

    await this.sub.psubscribe('ai-stream:*');
    this.sub.on('pmessage', (_pattern, channel, payload) => {
      const jobId = channel.replace('ai-stream:', '');
      const clientId = this.jobRooms.get(jobId);
      if (!clientId) return;

      const event = JSON.parse(payload) as { type?: string };
      this.gateway.send(clientId, event);

      // 終態後清掉綁定，避免 Map 無限成長。
      if (event.type === 'ai/done' || event.type === 'ai/error') {
        this.jobRooms.delete(jobId);
      }
    });
  }
}
```

QueueEvents relay 可在 API process 內訂閱 `active/completed/failed/progress`，組成 `job/status` 後一樣用 `gateway.send(clientId, payload)` 推給綁定的 client（clientId 一樣從 `jobRooms` 查）。

> **已變更，現況**：relay 對 Pub/Sub 訊息以 `AiStreamEventSchema` 驗證後才轉發；綁定額外記 `machineId`（供冪等比對）。**最終失敗的 `ai/error(worker_failed)` 改由 api 的 `JobStatusRelayService` 送出作安全網**（先送 `ai/error`、再送 `job/status:failed`、最後刪綁定）——worker 在最終嘗試已先送帶具體 code 的 `ai/error`，這一則確保 worker 崩潰等情況下前端也收得到終態。Gateway 另有輸入加固（`safeParse`、`maxPayload` 16 KiB、error listener、Origin 白名單、`machineIds` 與名冊取交集）。`completed` 則先送 `job/status: completed`、綁定保留 10 s 才刪，讓走 Pub/Sub、稍晚抵達的 `ai/done` 仍送得到原連線（2026-10-18 第三輪審查 AR-5，見 §15.6「第三輪審查 quick-fix」）。見 `apps/api/src/modules/websocket/`。

### 8.12 Feature 003 驗收

```bash
docker compose up -d
pnpm --filter api start:dev
pnpm --filter worker start:dev
```

另開 terminal：

`socketId` 正常來自連線中的前端（`system/connected` 給的 `clientId`，為 uuid）。純後端 smoke test 可填任一**格式合法的 uuid**（例如 `00000000-0000-4000-8000-000000000000`）——沒有對應連線時串流無人接收，但 job 照跑、寫 Mongo、進 cache。（起草時寫「可先填任意字串」；現在 `socketId` 必須是 uuid，否則回 `400`。）

```bash
curl -X POST http://localhost:3000/diagnoses \
  -H "Content-Type: application/json" \
  -d '{"machineId":"press-02","requestedBy":"demo","socketId":"00000000-0000-4000-8000-000000000000"}'
```

PowerShell：

```powershell
Invoke-RestMethod `
  -Method Post `
  -Uri http://localhost:3000/diagnoses `
  -ContentType "application/json" `
  -Body '{"machineId":"press-02","requestedBy":"demo","socketId":"00000000-0000-4000-8000-000000000000"}'
```

通過條件：

- API 回傳 `201` 與 `jobId`（body 不符契約為 `400`、非 JSON 為 `415`、Redis 不可用為 `503`）。
- Worker log 顯示 job active。
- Redis Pub/Sub 有 `ai-stream:<jobId>` event。
- Gateway 能把 token 轉給 client。
- 同一 signature 第二次呼叫回 `cached: true`。
- MongoDB `diagnoses` 有結果。
- 停掉 worker 時，API/Gateway 不崩潰。

commit：

```bash
git add -A
git commit -m "feat(003): bullmq worker ai streaming cache and context"
git checkout main
git merge 003-bullmq-ai-streaming
```

---

## 9. 設計階段：Claude Design 交接

> ⛔ **整章已退役（2026-10，feature 013），以下保留作歷史。** 本章描述的 design-spec＋refs 交接是 004–012 期間的視覺真實來源；
> 013 起 `apps/web/design/design-spec.md` 檔頭標註退役並保留全文、`apps/web/design/refs/`（含 `_sources/`）已自 repo 移除，
> 現況視覺真實來源為 `apps/web/PRODUCT.md` 與 `apps/web/DESIGN.md`，色值只存在 `apps/web/src/styles/theme.css`，
> 摘要見 §15.6「013 UI 全面改版」。本章所有「現況」「canonical」「驗收硬需求」字樣都指 013 之前。

> 這個階段在 Feature 004/005 前做，因為前端元件要共用同一套視覺 token。

**本階段不是 Spec Kit feature，而是一次性的「設計固化 + 前端視覺地基」交接。** 產出雖然不多，
但都是 Feature 004/005 元件的共同前提：`apps/web/design/`（design-spec + refs 截圖）與可用的
Tailwind token 設定。做完這一階段，後續 feature 才有「唯一視覺真實來源」可依。

**與 constitution / CLAUDE.md 的關係**：當時 CLAUDE.md 明訂視覺真實來源是
`apps/web/design/design-spec.md` 與 `apps/web/design/refs/*.png`——不是 `docs/design-spec.md`（013 起已改為 PRODUCT.md／DESIGN.md）。
起草時本專案的完整規格放在 `docs/design-spec.md`（v0.3），本階段的第一件事就是把它落地到
`apps/web/design/`，之後 **以 `apps/web/design/design-spec.md` 為單一 canonical 檔**，避免兩處
內容分岔。（見下方 9.1 的「single source」註記；**已落地**，canonical 最終版為 v0.6，013 起整份退役，見本章頂端橫幅。）

> ⚠️ **不要重寫這一段的規格細節。** `docs/design-spec.md` 已經有完整的 token、Tailwind
> `theme.extend`（§5）、component states（§7）、interaction states（§8）、file mapping（§9）、
> screenshot 驗收（§11）與驗收清單（§12）。本章只負責「交接流程與落地步驟」，token/尺寸/狀態
> 的細節一律回去讀 design-spec，衝突時以 design-spec 為準。

### 9.1 建立設計資料夾並落地 design-spec

> ⛔ **本步驟已於 Feature 004 前完成，勿再執行**：`apps/web/design/design-spec.md` 曾是 canonical（最終 v0.6，013 起已退役，
> 版本紀錄見該檔），`docs/design-spec.md` 是 v0.3 歷史起點且已加移轉橫幅；再執行下方的 `Copy-Item`／`cp`
> 會用舊檔**覆蓋** canonical，把之後所有 token 回寫（v0.4–v0.6）一併抹掉。以下指令區塊僅保留作歷史 reference。

環境為 Windows / PowerShell，**以 PowerShell 為主**（歷史 reference，勿再執行）：

```powershell
New-Item -ItemType Directory -Force apps/web/design/refs

# 把完整規格落地為前端 canonical 檔（首次交接時執行一次；已執行過，現在再跑會覆蓋 canonical）
Copy-Item docs/design-spec.md apps/web/design/design-spec.md
```

POSIX（Bash 工具）等價：

```bash
mkdir -p apps/web/design/refs
cp docs/design-spec.md apps/web/design/design-spec.md
```

**Single source 註記**：落地後，前端一切以 `apps/web/design/design-spec.md` 為準。若日後
Claude Design 更新規格，建議只維護這一份（可把 `docs/design-spec.md` 留成歷史起點，或在其
開頭加一行「已移轉至 `apps/web/design/design-spec.md`，本檔不再更新」指標），避免兩份分岔造成
coding agent 讀到過期 token。

### 9.2 為什麼要截圖 + token

Claude Code 讀的是 repo 檔案，不會自動看到你另一個視窗的 Claude Design 畫布，也讀不到雲端
畫布連結。**視覺若不固化進 repo，coding agent 只能憑空猜**——這正是硬規則要禁止的。  
所以必須把設計固化成下列五項 artifact，全部進 repo：

1. `apps/web/design/refs/layout.png`
2. `apps/web/design/refs/node-states.png`
3. `apps/web/design/refs/copilot-drawer.png`
4. `apps/web/design/design-spec.md`（token 與 component state 的文字真實來源）
5. Tailwind `theme.extend`（把 design-spec §5 的 token 變成程式可用的具名 class）

前 4 項是「設計」，第 5 項是「讓設計可被元件引用」。少了第 5 項，元件就會開始散落 hex，違反
硬規則。落地步驟見 9.4、9.5。

### 9.3 Claude Design 三個 prompt

請依序做，不要一次要求整個產品。這三個 prompt 與 design-spec §2.2–2.4 的三段 prompt 對齊
（layout → node states → copilot drawer）；若 design-spec 有更新，以 design-spec 版本為準。
每做完一層就輸出對應截圖並更新 design-spec 對應段落，再做下一層。

**Prompt 1：Layout**

```text
Design a dark operational dashboard for a side project called flow-gatekeeper, inspired by the topology/status language of Argo CD but not copying its brand assets.

The first screen must be the actual monitoring console, not a marketing page.
Create a dense but readable layout with:
- left sidebar for machine groups
- top bar with connection status, search, mock frequency control, and diagnose action
- central topology or node grid
- right AI Copilot drawer
- optional bottom event strip

Use a restrained engineering visual style. Avoid purple gradients, decorative blobs, and rounded oversized cards. Provide design tokens for colors, typography, spacing, border radius, shadows, and component states.
Output one desktop reference image and list the exact tokens.
```

**Prompt 2：Node states**

```text
Using the same flow-gatekeeper design tokens, design the MachineNodeCard component states:
- healthy
- warning
- critical
- selected
- stale
- hover

Each card must show machine id, current state, temperature, vibration, throughput, error rate, and a diagnose icon button.
Critical state should be urgent but not visually noisy. Provide exact color tokens, border styles, status light behavior, and animation guidance.
```

**Prompt 3：Copilot drawer**

```text
Using the same flow-gatekeeper design tokens, design the AI Copilot drawer.

It must support:
- idle state
- active BullMQ job with progress
- streaming AI tokens
- completed diagnosis with severity, likely causes, evidence, and suggested actions
- failed state with retry

The drawer should feel like an engineering tool: compact, readable, and suitable for repeated use. Provide exact spacing, typography, colors, component states, and mobile bottom-sheet behavior.
```

### 9.4 把截圖放進 repo

Claude Design 的畫布在雲端，coding agent 看不到，所以要手動把每一層匯出成 PNG 放進
`apps/web/design/refs/`：

1. 在 Claude Design 對每個畫布 **Export / Download** 成 PNG（desktop 尺寸，建議 ≥1440 寬）。
2. 存檔時 **檔名必須完全對上** design-spec 的引用（大小寫、連字號都要一致）：
   - `layout.png`
   - `node-states.png`
   - `copilot-drawer.png`
3. 放到 `apps/web/design/refs/`，本機開圖確認不是空檔 / 破圖。
4. 這些是二進位資產，直接 commit 進 repo（見 9.7）；不要放進 `.gitignore`，也不要塞進
   `apps/web/public/`（refs 是設計交接資產，不是 runtime 靜態檔）。

> 檔名對不上就等於沒交接：design-spec §6/§7 用 `refs/layout.png` 之類的相對路徑引用，
> coding agent 依這些路徑找圖，命名不一致會讓引用失效。

### 9.5 Tailwind token 落地（前端視覺地基）

這一步把 design-spec §5 的 token 變成元件可引用的具名 class，是 Feature 004 元件能「只用
token、不散落 hex」的前提。`tailwindcss` / `postcss` / `autoprefixer` 相依已在
`apps/web/package.json`，只差設定檔與 CSS 進入點（目前 `apps/web` 尚無 `tailwind.config.ts`、
`postcss.config.js` 或 CSS 進入點）。

**1) `apps/web/tailwind.config.ts`** — `content` 掃描 Vue/TS 來源，`theme.extend` **直接貼上
design-spec §5 的區塊**（colors / borderRadius / boxShadow / fontFamily / keyframes / animation）。
不要在這裡自行改色票；要改色去改 design-spec，再同步過來。

```ts
import type { Config } from 'tailwindcss';

export default {
  content: ['./index.html', './src/**/*.{vue,ts}'],
  theme: {
    extend: {
      // ⬇⬇ 原封不動貼上 apps/web/design/design-spec.md §5 的 theme.extend 內容
      // colors / borderRadius / boxShadow / fontFamily / keyframes / animation
    },
  },
  plugins: [],
} satisfies Config;
```

**2) `apps/web/postcss.config.js`**：

```js
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
```

**3) CSS 進入點** `apps/web/src/styles/tailwind.css`：

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

**4) 在 entry 匯入** `apps/web/src/main.ts` 頂部加：

```ts
import './styles/tailwind.css';
```

**5) 驗證**：`pnpm --filter web dev` 起得來、`pnpm --filter web build` 過，且用一個 token class
（如 `class="bg-canvas text-fg"`）試出正確色。**token 名稱必須與 design-spec §5 一字不差**
（`canvas`、`surface`、`fg-muted`、`accent`、`ok`/`warn`/`crit`、`rounded-card`、`shadow-drawer`、
`animate-critical-pulse` 等），元件才能照 design-spec 直接引用。

> **已變更（design-spec v0.5，2026-09-27）**：底色 token 由 `base` 改名 **`canvas`**（`bg-base` → `bg-canvas`）——`colors.base` 與 Tailwind 內建 `fontSize.base` 撞名，`text-base` 會同時輸出字級與顏色；`fg-subtle` 提亮為 `#7C8A98`（AA 對比）；新增 `fontSize` token `2xs`／`pill`／`md`／`lg`／`number`。當時以 `apps/web/design/design-spec.md` v0.5 §4–§5 為準（013 起已退役，現況 token 見 `apps/web/DESIGN.md` 與 `apps/web/src/styles/theme.css`）。

> 這個 Tailwind 設定要不要算進本階段、還是併入 Feature 004 的第一個 commit，取捨見 9.7。
> 無論放哪，token 名稱都以 design-spec §5 為單一來源。

### 9.6 沒有 Claude Design 存取時的 fallback

若當下拿不到 Claude Design（沒帳號 / 時間不夠），仍可讓 Feature 004 先動起來：

- design-spec §4 的 token 全都附了「**建議預設**」值，§5 也已給出可直接用的 `theme.extend`，
  足以 bootstrap 第一版視覺——先照 9.5 把 Tailwind 設定接起來即可開工。
- 但 `refs/*.png` 仍是 **驗收硬需求**（design-spec §12、下方 9.7）。fallback 只是「延後截圖」，
  不是「免截圖」：等有 Claude Design 後補齊三張圖，並回頭核對實作與截圖一致。
- 用 fallback 開工時，MUST 在該 feature 的實作摘要 / PR 描述標註「refs 待補」，避免驗收時
  才發現缺圖。

### 9.7 設計階段驗收與收尾

驗收清單以 **design-spec §12** 為 canonical（`refs` 三張圖存在、token 與 Tailwind 一致、
component states 齊全、第一屏是監控台、未用 Argo CD 官方素材等）。本階段另外補查 Tailwind 落地：

- canonical 為 `apps/web/design/design-spec.md`；`docs/design-spec.md` 只保留 v0.3 歷史（開頭有移轉橫幅），允許與 canonical 分岔（見 9.1）。
  （起草時此項為「已落地，且與 `docs/design-spec.md` 未分岔」；v0.4 起 token 只回寫 canonical，已變更。）
- `apps/web/design/refs/{layout,node-states,copilot-drawer}.png` 三張都存在且可開啟。
- `apps/web/tailwind.config.ts` 的 `theme.extend` 與 design-spec §5 逐項一致（無自行新增/改動色票）。
- `apps/web/postcss.config.js` 與 CSS 進入點就緒，`pnpm --filter web build` 通過。
- 前端 component 引用 token class，不散落 hex（此點在 Feature 004 元件落地時持續把關）。

**分支與 commit（本階段不是 `/speckit-implement`，回到「只在使用者要求時才 commit」的預設）**：

- 不在 `develop` 直接 commit。二選一：
  1. 開一條短命分支（如 `design/003-handoff`）承接本階段產出，完成後 `--no-ff` 併回 `develop`；或
  2. 直接把本階段產出併進 Feature 004 分支的最前面（design-spec 落地 + refs + Tailwind 設定當
     004 的第一批 commit）。**推薦此法**，因為 9.5 的 Tailwind 設定本就是 004 元件的直接前提。
- commit type 建議：design-spec 落地與 refs → `docs`；Tailwind/PostCSS 設定 → `build`。
  例如 `docs(design): 落地 design-spec 與 refs 截圖至 apps/web/design` 、
  `build(web): 接上 Tailwind theme.extend 與 PostCSS`。
- refs 是二進位資產，直接 commit；祕密防護（硬規則 7）不受影響——refs/token 不含祕密。

---

## 10. Feature 004：前端高頻 WebSocket Gatekeeper

Branch：

```bash
git checkout main
git checkout -b 004-frontend-ws-gatekeeper
```

### 10.1 `/speckit-specify` prompt

```text
在 apps/web 實作 monitoring domain 與高頻 WebSocket gatekeeper。

範圍：
- Vue 3 + Pinia 建立 monitoring store。
- useHighFrequencyWs hook：onmessage 只 push buffer，不直接寫 reactive state。
- requestAnimationFrame 每幀批次提交 telemetry。
- 支援 ping/pong heartbeat、指數退避重連、manual close。
- AppLayout、MachineNodeCard、StatusLight 使用 design-spec token。
- UI 可訂閱 machineIds，顯示最新 telemetry、state、lastUpdated。
- TopBar 放 BackpressureBadge，顯示 `receivedMessages`、`renderedBatches` 與比值（store getter `batchRatio`；現況已改為 `shared/lib/backpressure.ts` 的 `backpressureRatio` 單一實作，見 10.2 註記）。

成功條件：
- 10-50ms telemetry 下 UI 不明顯卡頓。
- Performance recording 中 reactive update 次數小於 message 次數。
- 斷線後自動重連。
- 卡片文字不溢出、不互相遮擋。
- BackpressureBadge 在畫面上即時顯示比值（高頻時應遠大於 1:1）。
```

### 10.2 Pinia store

```ts
import { defineStore } from 'pinia';
import type { TelemetryPoint } from '@flow-gatekeeper/contracts';

export const useMonitoringStore = defineStore('monitoring', {
  state: () => ({
    machines: new Map<string, TelemetryPoint>(),
    selectedMachineId: null as string | null,
    connectionStatus: 'disconnected' as 'connected' | 'reconnecting' | 'disconnected',
    receivedMessages: 0,
    renderedBatches: 0,
  }),
  getters: {
    // 背壓比值：收到 N 筆訊息只觸發 M 次渲染批次。給 TopBar 的 BackpressureBadge 用。
    batchRatio(state): number {
      return state.renderedBatches > 0
        ? Math.round(state.receivedMessages / state.renderedBatches)
        : 0;
    },
  },
  actions: {
    applyTelemetryBatch(batch: TelemetryPoint[]) {
      for (const point of batch) {
        this.machines.set(point.machineId, point);
      }
      this.receivedMessages += batch.length;
      this.renderedBatches += 1;
    },
    selectMachine(machineId: string) {
      this.selectedMachineId = machineId;
    },
  },
});
```

> **已變更，現況**：比值計算已移出 store，改由 `apps/web/src/shared/lib/backpressure.ts` 的 **`backpressureRatio(received, rendered)`** 單一實作（1.1.0 由 BackpressureBadge 直接呼叫；013 起由 `BackpressureStrip` 經 `rate-series.ts` 的 60 秒視窗計算，store 不再另留 `batchRatio` getter，避免兩處定義漂移；合併門第 1 輪（2026-10-17）起 `backpressureRatio()` 不取整，顯示端統一一位小數，累計 7÷5 顯示 1.4:1 而非 1:1）。`receivedMessages` 以**遙測資料點**計，且**含**溢位合併丟棄的 `droppedMessages` 與格式不符的剔除筆數（它回答「網路上收到多少」），因此比值隨節拍、機台數與幀率而異、不宣稱固定值。`machines` 改為 `shallowRef`。規格當時見 design-spec v0.5 §7.2.1（013 起已退役）。013 起 BackpressureBadge 由背壓 strip 取代，主顯示改為 60 秒視窗比值、`backpressureRatio` 的累計比值只留在 tooltip，見 §15.6「013 UI 全面改版」。

### 10.3 `useHighFrequencyWs`

```ts
import { onUnmounted, ref } from 'vue';

type Options<T> = {
  url: string;
  onBatch: (events: T[]) => void;
  onStatus?: (status: 'connected' | 'reconnecting' | 'disconnected') => void;
  onConnected?: (clientId: string) => void;
  heartbeatMs?: number;
  maxReconnectMs?: number;
  /** buffer 上限，避免分頁切到背景（rAF 暫停）時 buffer 無限成長吃記憶體。 */
  maxBufferSize?: number;
};

export function useHighFrequencyWs<T>(opts: Options<T>) {
  const buffer: T[] = [];
  const cap = opts.maxBufferSize ?? 2000;
  const clientId = ref<string | null>(null);

  let ws: WebSocket | null = null;
  let rafId = 0;
  let heartbeatTimer: number | undefined;
  let pongTimer: number | undefined;
  let reconnectTimer: number | undefined;
  let attempt = 0;
  let manualClose = false;

  const push = (item: T) => {
    buffer.push(item);
    // 超過上限就丟最舊的，保最新（telemetry 舊值無意義）。
    if (buffer.length > cap) buffer.splice(0, buffer.length - cap);
  };

  const pump = () => {
    // 注意：分頁在背景時 rAF 不觸發，buffer 由上述 cap 護住；切回前景會一次 flush。
    if (buffer.length > 0) {
      opts.onBatch(buffer.splice(0, buffer.length));
    }
    rafId = window.requestAnimationFrame(pump);
  };

  const startHeartbeat = () => {
    heartbeatTimer = window.setInterval(() => {
      if (ws?.readyState !== WebSocket.OPEN) return;
      ws.send(JSON.stringify({ type: 'ping' }));
      pongTimer = window.setTimeout(() => ws?.close(), 5000);
    }, opts.heartbeatMs ?? 15000);
  };

  const connect = () => {
    if (attempt > 0) opts.onStatus?.('reconnecting');
    ws = new WebSocket(opts.url);

    ws.onopen = () => {
      attempt = 0;
      opts.onStatus?.('connected');
      startHeartbeat();
    };

    ws.onmessage = (event) => {
      const parsed = JSON.parse(event.data);

      // 1) 陣列 = telemetry batch，逐筆進 buffer。
      if (Array.isArray(parsed)) {
        for (const item of parsed) push(item as T);
        return;
      }

      // 2) 控制訊息：依 type 分流，不要污染 telemetry buffer。
      switch ((parsed as { type?: string }).type) {
        case 'pong':
          window.clearTimeout(pongTimer);
          return;
        case 'system/connected':
          clientId.value = (parsed as { clientId: string }).clientId;
          opts.onConnected?.(clientId.value);
          return;
        case 'machine/subscribed':
        case 'system/unauthorized':
          return;
        default:
          // 其餘（ai/token、ai/done、job/status…）視為事件，交給 onBatch 處理。
          push(parsed as T);
      }
    };

    ws.onclose = () => {
      window.clearInterval(heartbeatTimer);
      window.clearTimeout(pongTimer);
      opts.onStatus?.('disconnected');
      if (!manualClose) reconnect();
    };

    ws.onerror = () => ws?.close();
  };

  const reconnect = () => {
    opts.onStatus?.('reconnecting');
    const base = Math.min(1000 * 2 ** attempt, opts.maxReconnectMs ?? 30000);
    attempt += 1;
    reconnectTimer = window.setTimeout(connect, base + Math.random() * base * 0.3);
  };

  connect();
  rafId = window.requestAnimationFrame(pump);

  onUnmounted(() => {
    manualClose = true;
    window.cancelAnimationFrame(rafId);
    window.clearInterval(heartbeatTimer);
    window.clearTimeout(pongTimer);
    window.clearTimeout(reconnectTimer);
    ws?.close();
  });

  return {
    clientId, // ref<string | null>：給 POST /diagnoses 的 socketId 用。
    send: (payload: unknown) => ws?.send(JSON.stringify(payload)),
    close: () => {
      manualClose = true;
      ws?.close();
    },
  };
}
```

> **已變更**（上面程式碼為起草時的 reference；以下規則當時記於 design-spec v0.5，該檔 013 起已退役，下列行為仍為現況）：
>
> - **溢位不再「丟最舊、保最新」**：buffer 超過上限時改為**合併**——每台保留「第一筆＋每個 state 轉換點＋最新一筆」，丟掉中間同態的重複值（`lib/telemetry-coalesce.ts`），合併後仍超限才從最舊的非最新點丟到低水位；丟棄筆數計入 `droppedMessages` 並納入背壓比值。理由：單純截斷會把背景分頁或 Pause 期間的 warning／critical 轉換整段丟掉，Event Stream 永遠看不到。
> - **入口守衛**：`machine/data` 裸陣列逐點以 `isTelemetryPoint` 驗證，不合格者剔除並計數；`ai/*` 事件以 `AiStreamEventSchema` 驗證後才交給 copilot。
> - **pump 以 try/finally 包住**：`onBatch` 丟例外也不會中斷 rAF 迴圈。
> - **重連**：退避次數在收到 `machine/subscribed` 才歸零（不是 `onopen`；原先在 `system/connected` 歸零，已變更——token 錯誤被 `1008` 關閉的連線也會收到 `system/connected`），瀏覽器 `online` 事件立即重連（舊連線仍回報 connected 時先補報 reconnecting）；Pause 且連線中時凍結 stale 時鐘。
> - 以上行為由 `useHighFrequencyWs.test.ts`（14 支）覆蓋。
> - **pong 逾時**（現況）：上方 `pongTimer` 逾時後 `ws.close()` 的寫法已改為「視為斷線、立即重連」——逾時（預設 5 秒）當下即顯示 Reconnecting 並排入退避重連，不等瀏覽器的 close 事件（半死連線上 close 可能很久才觸發）。
> - **`system/unauthorized`**（現況）：上方 `case 'system/unauthorized': return;` 的「忽略」已變更——前端記錄授權結果，TopBar 顯示「未授權」chip，下次 `machine/subscribed` 自動消失。
> - **Diagnose 可用性**（現況）：只在連線就緒時可按（已收到本次連線的 `system/connected` 且已完成 `machine/subscribed`、未斷線、未收到 `system/unauthorized`），重連期間停用並以 tooltip 說明；`POST /diagnoses` 回 `409` 時顯示後端 message 原句，無則顯示「連線已中斷或未授權，請等待重連後再試」。

### 10.4 Feature 004 驗收

- 開 DevTools Performance 錄製 30 秒，沒有明顯 long task。
- mock frequency 拉到 10ms，UI 仍可操作。
- `receivedMessages` 遠大於 `renderedBatches`，代表 batching 成立。
- TopBar 的 BackpressureBadge 直接在畫面上顯示這個比值（不用開 DevTools 就看得到）。
- 關掉 API 再打開，前端 reconnect。

commit：

```bash
git add -A
git commit -m "feat(004): frontend websocket gatekeeper and monitoring UI"
git checkout main
git merge 004-frontend-ws-gatekeeper
```

---

## 11. Feature 005：AI Copilot Drawer

Branch：

```bash
git checkout main
git checkout -b 005-copilot-ui-design
```

### 11.1 `/speckit-specify` prompt

```text
在 apps/web 實作 AI Copilot drawer。

範圍：
- 使用 design-spec token 與 refs/copilot-drawer.png 視覺。
- 顯示 selected machine 的 diagnosis job 狀態。
- job/status 事件更新 progress：waiting/active/completed/failed。
- ai/token 事件 append streaming text。
- ai/done 顯示 severity、summary、likely causes、evidence、suggestedActions。
- ai/error 顯示錯誤與 retry。
- 同一 machine active job 期間 disable duplicate submit。
- Cache hit 顯示 cached badge。

成功條件：
- 點 Diagnose 後 drawer 立刻進入 active。
- token 逐段顯示，不等 done。
- done 後 structured result 正確渲染。
- failed 可 retry。
- desktop/mobile 不溢出。
```

### 11.2 Copilot store state machine

```ts
type CopilotState =
  | { status: 'idle' }
  | { status: 'active'; jobId: string; machineId: string; progress: number; text: string }
  | { status: 'completed'; jobId: string; machineId: string; cached: boolean; text: string; result: DiagnosisResult }
  | { status: 'failed'; jobId?: string; machineId: string; message: string };
```

事件對應：

| Event | UI 更新 |
| --- | --- |
| `job/status waiting` | 建立 active state，progress 0 |
| `job/status active` | progress 10-80 |
| `ai/token` | append `text` |
| `ai/done` | completed，顯示 result |
| `ai/error` | failed |
| `job/status failed` | failed |

### 11.3 Feature 005 驗收

- 點 critical node 的 Diagnose，drawer active。
- progress bar 動作。
- token streaming 可見。
- final result 顯示 severity badge、evidence、suggested actions。
- 第二次同樣診斷顯示 cached。
- mobile bottom sheet 可用。

commit：

```bash
git add -A
git commit -m "feat(005): ai copilot drawer with streaming diagnosis"
git checkout main
git merge 005-copilot-ui-design
```

---

## 12. Feature 006：監控台前端保真補完（Monitoring Console Fidelity）

> **狀態：初步規劃**（尚未 `/speckit-specify`）。本節只記錄方向與待澄清問題，作為開 feature 前的
> 起草；正式流程仍走 `specify -> clarify -> plan -> checklist -> tasks -> analyze -> implement -> 驗收 -> merge`。
> 下面的 prompt 與 code 皆為草案，最終以 spec/tasks 為準。
>
> **範圍取捨（重要）**：本 feature 把三批原本可拆的工作**整合成一條**——(A) 機台卡片保真、
> (B) 兩個未收斂的摘要面板（Fleet Health、Event Stream）、(C) TopBar／主區／drawer 的前端保真。
> 整合的判準是它們**同屬一件事**：把 design-spec（`layout.png`／`node-states.png`／`copilot-drawer.png`）
> 已定義、但 004／005 漏做或沒對齊的**前端項目補齊，且都不動後端與契約**。內聚、可用同一套驗收，
> 不算「一條 branch 混多個大 feature」。真正需要後端／契約的項目一律排除（見 12.2「明確不做」）。

### 12.1 為什麼要有這個 feature（背景）

以 `apps/web/design/design-spec.md` 與 `refs/*.png` 為視覺唯一來源（006 當時；013 起兩者已退役，現況見 `apps/web/PRODUCT.md`、`apps/web/DESIGN.md`），逐張比對目前實作，發現三類落差：

- **卡片保真（對齊 `node-states.png`／§7.3）**：實機 `MachineNodeCard` 缺狀態文字徽章（只有狀態
  燈點）、warning 沒把數值染 amber 反而誤加 warn 邊框、遙測數值缺單位（°C／mm/s／u/min）、時間戳用
  絕對時間而非「Ns ago」。屬「已交付元件的保真缺陷」——規格早在，只是實作沒對齊。
- **兩個未收斂的摘要面板（`layout.png`）**：
  - **FLEET HEALTH**（sidebar 左下）：依機台 state 聚合 healthy／warning／critical 計數與比例條。
    §7 未定義成具名元件、§9 file mapping 未列 → 從未進任何 feature 的 FR。
  - **EVENT STREAM**（main 底部，§7.8 `EventStrip`）：最近門檻跨越／錯誤事件列。004 的
    `contracts/ui-surface.contract.md` 標成「屬 005」，但 [005 spec](../specs/005-ai-copilot-drawer/spec.md)
    只做 Copilot drawer，從沒接手 → 掉進 004／005 之間的縫。
- **TopBar／主區／drawer 的前端保真（`layout.png`／`copilot-drawer.png`）**：TopBar 缺 pause/resume
  串流鍵、connection chip 缺延遲 ms、search 只有外觀不作用；主區缺「Fleet monitor · N machines」標題列；
  sidebar 未做機台分組；drawer active 態缺 BullMQ 任務 meta 與處理步驟清單。皆為前端、只用現有資料。

關鍵區分：**design-spec（視覺唯一來源）沒有變**——這些一直都在。缺的是「feature spec 沒把 design-spec
完整收斂成 FR」（漏做），或「實作沒對齊既有規格」（保真缺陷）。因此開新 feature 補齊，而不是回頭改
已 merge 的 004／005。整合後仍以 **User Story 優先級 + phase-by-phase commit** 做漸進、可獨立驗收的交付
（見 12.6），所以「分階段」在本方案內是靠 US 切分達成，不必開三條分支。

> **一個取捨要知道**：卡片保真本質是 `fix`，整合進本 feature 後會**跟著整條一起 merge** 才進 `develop`，
> 而非馬上獨立落地。側專案不趕、可接受；若哪天需要卡片保真「立刻上」，再把該 US 抽成獨立 `fix` 分支即可。

### 12.2 範圍：要做什麼 vs 明確不做

**要做（前端-only、只消費現有 telemetry／診斷資料，不動契約與後端）**，建議 User Story 優先級：

| US | 內容 | 依據 | 主要相依 |
| --- | --- | --- | --- |
| US1 · P1 | **卡片保真**：狀態文字徽章、warning 數值染 amber（邊框回 subtle）、遙測單位、相對時間戳 | `node-states.png`／§7.3 | 純前端，最快見效 |
| US2 · P1 | **Fleet Health 面板**：機台 state 聚合計數＋比例條 | `layout.png` 左下 | store getter |
| US3 · P2 | **Event Stream 面板**：最近門檻跨越／錯誤事件列（§7.8 `EventStrip`） | `layout.png` 底部／§7.8 | 前端衍生事件（見 12.4） |
| US4 · P2 | **TopBar 保真**：pause/resume 串流鍵、connection chip 顯示延遲 ms、search 實際過濾機台 | `layout.png` 頂欄／§7.2 | ping/pong RTT、既有名冊 |
| US5 · P3 | **主區標題列**：「Fleet monitor · N machines」標題與機台數（**只做標題列，不做 Graph 視圖**） | `layout.png` 主區 | 前端 |
| US6 · P3 | **機台分組**：sidebar 依群組（Stamping／Fluids…）分區呈現 | `layout.png` sidebar／§6.1 | 需前端靜態「機台→群組」對照 |
| US7 · P3 | **Drawer active 保真**：顯示 BullMQ 任務 meta（attempt N/3、queue、concurrency）與處理步驟清單（對應 005 里程碑 0/20/40/60/80/100） | `copilot-drawer.png` | 消費既有 `job/status`／進度 |

**明確不做（需後端／契約，各自留作未來 feature，避免本 feature 膨脹）**：

- **Graph 拓樸圖檢視**（node grid 以外的節點連線視圖）與 Grid/Graph 切換的實作 → 獨立 feature。
- **Alerts 檢視、History 檢視**（sidebar 導覽點進去的整頁）→ 各自獨立 feature。
- **Copilot「Ask a follow-up」對話輸入列** → 需後端對話能力，獨立 feature。
- **Drawer idle 的「Recent jobs」清單** → 需任務歷史來源，獨立 feature。
- **Likely causes 信心分數（0.72…）** → 契約 `likelyCauses: string[]` 無此欄位，需改
  `DiagnosisResultSchema` 連動 worker/prompt，屬 contract-first 變更，另案處理。
- **Mock frequency（Poll 1s/5s/30s）真正作用** → 需後端調產生器節拍（004 FR-027 已延後），維持
  disabled 佔位。

### 12.3 Branch

```bash
git checkout develop
git checkout -b 006-monitoring-console-fidelity
```

### 12.4 `/speckit-specify` prompt（草案）

```text
在 apps/web 把 design-spec（layout.png / node-states.png / copilot-drawer.png）已定義、但 004/005 漏做或沒對齊的前端項目補齊。全部前端-only，只消費現有 telemetry 與診斷資料，不動 packages/contracts 與後端。

範圍（依 User Story）：
- US1 卡片保真：MachineNodeCard 補狀態文字徽章（HEALTHY/WARNING/CRITICAL）、warning 時把 temp/vibration/error 數值染 amber 而邊框維持 subtle、遙測數值補單位（°C/mm/s/u/min/%）、時間戳改相對「Ns ago」。對齊 node-states.png 與 §7.3，不改卡片尺寸、不造成 layout shift。
- US2 Fleet Health：sidebar 左下，依 monitoring store 機台 state 聚合 healthy/warning/critical 計數與比例條，即時更新。
- US3 Event Stream（§7.8 EventStrip）：main 底部，列出最近門檻跨越/錯誤事件（timestamp、machineId、severity、短訊息），保留最近固定筆數或時間窗，去重不灌爆。
- US4 TopBar：加 pause/resume 遙測串流按鈕；connection chip 顯示 ping/pong 延遲 ms；search 實際過濾機台清單/卡片。
- US5 主區標題列：顯示「Fleet monitor · N machines」標題與機台數（僅標題列，不含 Graph 視圖）。
- US6 機台分組：sidebar 依前端靜態「機台→群組」對照分區呈現。
- US7 Drawer active 保真：顯示 BullMQ 任務 meta（attempt、queue、concurrency）與處理步驟清單，步驟對應既有進度里程碑。

不在範圍：Graph 拓樸圖視圖、Alerts/History 整頁、Copilot follow-up 對話、Recent jobs 清單、likely-cause 信心分數、mock frequency 真正作用（皆需後端/契約，另案）。

共同成功條件：
- 全部使用 design-spec 具名 token，不散落 hex。
- 高頻 telemetry 下所有新元件都不逐筆重繪（沿用 004 的 rAF 批次，遵守 constitution 高頻事件規則）。
- 四個 viewport（1366×768/1440×900/390×844/768×1024）不溢出、不重疊、不造成 layout shift；手機版依 §6.2 退化。
- 不新增 packages/contracts 的 event/payload，不改後端。
```

### 12.5 待 `/speckit-clarify` 決定的關鍵問題

1. **EVENT STREAM 的事件來源**（US3，最重要，決定會不會破壞「不動契約」的護欄）：
   - （推薦）**前端衍生**：沿用 004 store 已收到的 telemetry，在 state 轉換為 warning／critical 時由
     前端產生事件列。不動 `packages/contracts`、不加後端負擔，守住本 feature「前端-only」界線。限制：
     重整頁面前的歷史事件不留存。
   - **後端契約**：新增 event／payload 由 Gateway 推送（002 `errorlogs` 已在狀態轉換寫庫可作來源）。
     可回放歷史，但要先改契約再改三端 → **會突破本 feature 護欄，應改為獨立 feature**。
   - → 本 feature 採前端衍生 MVP；歷史回放另案。
2. **Event Stream 保留策略**：顯示「最近 N 筆」還是「最近 M 分鐘」？上限多少（避免無限成長）？
3. **Fleet Health 分類**：是否把 stale 機台獨立一類（還是仍計入其最後已知 state）？total 是否含
   stale／未連線機台？（與 US1 卡片 stale 呈現一致。）
4. **事件去重**：同一台機台在 warning 內連續抖動，只在「狀態轉換」記一筆（對齊 002
   `HistoryService.lastState`），避免洪水。US1 徽章／US3 事件共用同一份「上一個 state」判斷。
5. **卡片時間戳（US1）**：相對「Ns ago」需要每秒 tick 重算——沿用 004 既有的 `store.tickNow()`
   每秒 tick，不另開計時器。是否保留 hover/點擊時顯示絕對時間的 tooltip？
6. **機台分組來源（US6）**：群組對照放前端靜態表（對齊 004 `machine-labels.ts` 的做法）即可，
   確認群組定義（Stamping／Fluids／Machining／Handling → 哪些 machineId）。
7. **Search 範圍（US4）**：只過濾卡片、或同時過濾 sidebar 機台清單？比對 machineId 還是顯示名稱？

### 12.6 初步技術方向

- **US1 卡片保真**：只改 `MachineNodeCard.vue` 的呈現層——狀態徽章用既有 `SeverityBadge`／自繪 pill；
  warning 數值染 amber 用 token class（不新增 hex）；單位為靜態字串；相對時間用小工具函式讀
  `store.now`。**不動卡片尺寸與 grid**，維持 FR-020 的無 layout shift。
- **US2 Fleet Health = store getter 聚合**，不新增資料流：

```ts
// monitoring.store.ts getters（示意，實際以 tasks 為準）
fleetHealth(state): { healthy: number; warning: number; critical: number } {
  const counts = { healthy: 0, warning: 0, critical: 0 };
  for (const point of state.machines.values()) counts[point.state] += 1;
  return counts;
}
```

- **US3 Event Stream = 前端衍生**：在 `applyTelemetryBatch` 批次提交時比對每台機台的前一個 state，
  只在「轉換成 warning／critical」時 push 一筆事件並裁切上限。與 002 `HistoryService.lastState` 同一
  思路，只是搬到前端；事件與 Fleet Health 都在批次後才更新，不逐筆觸發 reactive（沿用 004 rAF）。
- **US4 TopBar**：pause/resume 控制 `useHighFrequencyWs` 的批次提交開關（暫停時停止 flush，但仍
  收訊息進 buffer 或明示丟棄——於 clarify 決定）；延遲 ms 由 ping→pong 的 RTT 導出並存 store；
  search 以 computed filter 既有名冊。
- **US7 Drawer active meta/步驟**：meta（attempt/queue/concurrency）與步驟清單由既有 `job/status`
  進度里程碑（005 FR-018 的 0/20/40/60/80/100）對應成「已完成／進行中／待辦」呈現，不需新事件。
- 新元件落地（對齊 §9 file mapping 精神）：
  `apps/web/src/domains/monitoring/components/FleetHealth.vue`、`EventStrip.vue`；
  sidebar／main 版位由既有 `AppLayout` slot 掛入；卡片、TopBar、drawer 為就地擴充既有元件。

### 12.7 Feature 006 驗收（初步）

- **US1**：卡片三態徽章與狀態燈一致；warning 數值 amber、邊框 subtle；單位與相對時間正確；hover／
  selected／critical pulse 不造成 layout shift（對照 `node-states.png` 六態）。
- **US2**：Fleet Health 三色計數與卡片狀態一致，total 對得上訂閱機台數。
- **US3**：觸發 critical（mock producer press-02 尖峰）時 Event Stream 出現對應列，連續抖動不重複灌。
- **US4**：pause 後畫面停更、resume 後恢復；chip 顯示合理 ms；search 能即時過濾。
- **US5–US7**：標題列機台數正確；sidebar 分組正確；drawer active 顯示 meta 與步驟推進。
- **全域**：四 viewport 無溢出／重疊／layout shift；手機版依 §6.2 退化；高頻下 DevTools Performance
  無新的 long task；`git diff` 不含 `packages/contracts` 與 `apps/api`／`apps/worker` 變更（守住護欄）。

commit（依 `/speckit-implement` 的 phase-by-phase 規則，標記 phase；同一 phase 拆多個 commit 時
type 可不同——US1 的卡片對齊屬 `fix`，其餘能力增量屬 `feat`）：

```bash
# 例（feature 編號用 006）：
git commit -m "fix(006): [Phase 3: US1] 對齊 node-states 修正機台卡片狀態呈現"
git commit -m "feat(006): [Phase 4: US2] 加入 Fleet Health 聚合面板"
git commit -m "feat(006): [Phase 5: US3] 加入 Event Stream 事件列"
# 驗收通過後 --no-ff 併回 develop（MUST NOT fast-forward）
git checkout develop
git merge --no-ff 006-monitoring-console-fidelity
```

---

## 13. Feature 007：worker 生產化與 process 監督（Worker Process Supervision）

> **狀態：已落地**——本 feature 已走完正式 SDD（`specs/007-worker-process-supervision/`），
> 崩潰語意已翻轉為「記致命 → `exit(1)` → 監督者重啟」。本節保留為**起草時的方向藍圖與歷史脈絡**；
> 現況以 spec/plan/contracts 與 README「執行模式」章節為準，下面的 prompt 與設定草案僅供回顧。
>
> **後續變更（2026-09-27 審查修復）**：api 也補齊 let it crash（同步 JSON fatal log 後 `exit(1)`）；AI 管線改以
> `AbortSignal` 統一逾時、SDK 遷移至 `@google/genai`（13.1 提到的 `result.response` rejection 處理隨舊 SDK 一併
> 退場）、限流改為取鎖後 Redis 固定窗、`GEMINI_API_KEY` 任何環境皆可留空（缺席即不可重試的 `provider_error`）、
> 所有 `ai/*` 帶 `attempt`；worker 關閉時 dedupe 等待中的 job 交回佇列，heartbeat 依處理槽進度判斷卡死；heartbeat key 改為
> 每實例一把 `worker:heartbeat:<instanceId>`、healthcheck 只看自身；worker 容器加資源上限與 log 輪替、改等 redis／mongo
> `service_healthy`，`stop_grace_period` 45s 的計算依據改寫為「AI 逾時 30s＋寫入 ≤10s＋緩衝」。現況摘要見 §15.6。
>
> **選型已定案**：監督者採**容器化路線**（Docker + compose restart policy），pm2/systemd 出局；
> 本 feature 是生產化三部曲（007 → 008 → 009）的第一步。完整決策理由與範圍邊界見
> `docs/adr-002-productionization-scope.md`（下稱 ADR-002），本節不重複論證、只落地。
>
> **前置**：Feature 006 已併回 `develop`；待 `develop` 上所有未合併分支都檢視、收尾並合併後，
> 再從 `develop` 依本節另開一條 branch。

### 13.1 由來：從 `fix/worker-stream-resilience` 拆出的「另一半」

`fix/worker-stream-resilience` 這條 hotfix 修的是**單一壞串流不該拖垮整個 worker**，落地了三件與監督者
無關、單獨做只會更好的事：

- **崩潰根因深修**：`GeminiProvider.streamDiagnosis` 接住 SDK 背景 `result.response` 的 rejection
  （串流解析失敗時它也會 reject），避免變成 `unhandledRejection`（見 `apps/worker/src/ai/gemini-provider.ts`）。
- **fire-and-forget 源頭收斂**：`publish()` 自帶 `.catch` 記 log，單筆 token 發布失敗不汙染全域守門
  （見 `apps/worker/src/main.ts`）。
- **全域守門一致性**：`unhandledRejection`／`uncaughtException` 兩個 handler 的非 Error 值防護對齊。

但那條 branch **刻意沒動**兩個 process handler 的「log + 續跑」策略。原因是：**當時本專案沒有任何 process
監督者**——`api`／`worker`／`web` 都在 host 上各開一個 PowerShell 視窗用 `tsx watch` 跑（見
`scripts/dev-up.ps1`），`docker-compose.yml` 只起 Redis + Mongo 兩個 infra，沒有 Dockerfile、沒有 restart
策略。

在「沒有監督者」的當時現況下，若把 `uncaughtException` 改成 `process.exit(1)`，效果是「worker 死了就死了、
後續 job 全部卡在佇列無人消化」——**比當時的「log + 續跑」更糟**。也就是說：**`exit(1)` 與「監督者重啟」
是同一件事的兩半，只做一半會退步**。因此把「`exit(1)` + 監督者」整包留給本 feature，走正式 SDD
做到位，而不是塞進 hotfix。

### 13.2 為什麼「log + 續跑」是暫時、而非長久解

`uncaughtException` 之後行程狀態**未定義**（Node 官方文件明言 "It is not safe to resume normal
operation"）：可能殘留寫到一半的資料、懸空的 handle、不一致的記憶體狀態。原地續跑會**悄悄產出錯誤結果、
並遮蔽真正的 bug**。生產正解是奉行「let it crash」：非預期致命錯誤 → 記 log → `exit(1)` → 由監督者重啟一個
**乾淨行程**。這個「有監督者」在生產是不變量，只是實作層（容器／pm2／systemd）可選。
本 feature 已落地此翻轉：handler 統一走 `fatal(kind, value)`（`apps/worker/src/lib/fatal.ts`，log 格式與
exit code 語意見 `specs/007-worker-process-supervision/contracts/supervision-runtime.md`），
「暫時策略」但書自此收斂。

### 13.3 監督者選型定案與生產化路線圖（ADR-002 摘要）

原藍圖把監督者列為「容器化／pm2／systemd 三選一」留給 clarify；經 ADR-002 盤點後**定案為容器化**：

- **systemd 出局**：dev 在 Windows/PowerShell，systemd 不存在，監督設定會變成 dev 上無法演練的平台特定資產。
- **pm2 出局**：只為 restart 引入一套新工具鏈，卻不提供環境隔離與可攜性；且 infra 已在 compose，再加 pm2 等於維護兩套執行模型。
- **容器化勝出**：與既有 `docker-compose.yml` 收斂成單一系統描述；Docker 內建 restart 指數退避（100ms 起、每次翻倍、有上限），crash-loop 防護即取即用；Windows dev 用 Docker Desktop 即可驗收；worker 趟完 pnpm monorepo 容器化的坑後，008 的 api/web 幾乎複製貼上。

同時，原藍圖「api/web 容器化如需另案」升格為明確排程，生產化拆成三部曲：

| Feature | 主題 | 性質 | 章節 |
| --- | --- | --- | --- |
| 007 | worker 容器化 + 監督 + let it crash | **行為翻轉**（崩潰語意改變，需驗證 job 重派） | 本章 |
| 008 | api/web 容器化、`docker compose up` 一鍵全棧 demo | **純打包**（無行為變更） | §14 |
| 009 | 可觀測性基線（結構化日誌、healthz、指標入 log） | **橫切三端** | §15 |

拆三個而不是併一個大 feature 的理由、以及「只文件化不實作」（Gateway 擴展、Pub/Sub 語意、認證、
有損寫入）與「明確拒絕」（k8s、Kafka、TSDB、OIDC、Redis HA）的完整清單，見 ADR-002 §5–§7。

### 13.4 範圍：要做什麼 vs 明確不做

**要做**：

- **worker 容器化**：`apps/worker/Dockerfile`（多階段建置，處理 pnpm workspace 依賴裁剪），
  `docker-compose.yml` 新增 worker service（`depends_on` redis/mongo、`restart: on-failure`、env 注入）。
- **翻轉 process handler 為 `exit(1)`**：把 `apps/worker/src/main.ts` 的 `unhandledRejection`／
  `uncaughtException` 由「log + 續跑」改為「log + `process.exit(1)`」（可抽共用 `fatal(kind, value)` helper，
  順帶統一非 Error 值處理）。**務必與既有 graceful shutdown（SIGTERM／SIGINT → `worker.close` →
  `mongoClient.close` → redis `quit`）界線清楚**，避免致命退出路徑與正常關閉路徑互相干擾。
- **crash-loop 防護**：以 Docker 內建 restart 退避 + `on-failure` 重試上限承接（不自己造輪子），
  但要**驗證**行為：連續快速失敗時間隔遞增、達上限後停止並可從 log 判讀（避免熱迴圈打爆 LLM 配額與 Redis／Mongo）。
- **健康探針（必做，輕量）**：worker 週期性寫 Redis heartbeat key（帶 TTL），compose `healthcheck` 讀取判定，
  補「行程還活著但卡住」這個 restart policy 偵測不到的盲點。判準與後續動作見 13.6 clarify。
- **驗證 in-flight job 重派**：worker 被殺／崩潰重啟後，BullMQ 的 `stalled` 機制與 `attempts` 讓當時
  in-flight 的 job 被重新消化（本專案 `concurrency: 2`、有 limiter）。
- **可控故障注入旗標（正式交付，非臨時 code）**：以 env flag（如 `WORKER_CHAOS=uncaught|rejection`）
  讓 worker 在啟動後以可控方式拋出致命錯誤。它既是本 feature 驗收的注入手段，也保留下來作為日後
  「故障演練 demo」的正式機制（見 §16 的預告）——監控台監控它自己的死而復生，是 007/009 串成
  一個畫面的敘事。預設關閉、文件寫明僅供演練。

**明確不做（避免膨脹）**：

- api／web 的容器化與一鍵 demo——**排程在 Feature 008（§14）**，不是「如需另案」。
- 結構化日誌、api `/healthz`、指標——**排程在 Feature 009（§15）**；本 feature 只做監督所需的最小存活訊號。
- 完整 CI/CD 發布管線、image registry、雲端編排（k8s）——ADR-002 §7 明確拒絕／另議。
- 對 BullMQ 重試策略（attempts／backoff）的調整——那是 job 級語意，與 process 級監督正交。

### 13.5 Branch（草案）

```bash
git checkout develop
git checkout -b 007-worker-process-supervision   # 或依當時排定的 feature 編號
```

### 13.6 待 `/speckit-clarify` 決定的關鍵問題

> 原藍圖的第一題「監督者選型」已由 ADR-002 定案為容器化（見 13.3），不再是 clarify 議題。

1. **dev 是否也用容器跑 worker**：初步方向是 dev 保留 `tsx watch`（熱重載價值 > 監督價值、人在場看 log
   即可；見 ADR-002 §4.4），容器 + 監督用於 demo/prod-ish 情境。需釐清兩種模式的切換方式（compose
   profile？獨立 script？）與文件呈現。另注意 `tsx watch` 在行程自行 `exit` 後是「等待檔案變更」而非
   自動重拉——dev 模式下致命錯誤的期望行為要說清楚。
2. **restart 策略細節**：`restart: on-failure` 是否帶最大重試次數（如 `on-failure:5`）？達上限停擺後
   如何被注意到（目前只有 `docker ps`／log；系統性告警屬 009 之後的範圍）？或改用 `unless-stopped`
   接受無限重啟（Docker 退避有上限但不會放棄）？
3. **graceful shutdown 交互**：`exit(1)` 致命路徑與現有 SIGTERM／SIGINT 優雅關閉如何不打架？致命退出前是否
   仍嘗試釋放連線（還是直接硬退、交由監督者重啟後重建連線）？另 `docker stop` 走 SIGTERM + 逾時 SIGKILL，
   `stop_grace_period` 要涵蓋 `worker.close()` 的收尾時間。
4. **健康探針判準**：heartbeat key 的寫入週期與 TTL、compose `healthcheck` 的 `interval`／`timeout`／
   `retries` 取值？以及 unhealthy 之後的動作——compose 本身**不會**自動重啟 unhealthy 容器，探針定位是
   「可觀察的示警」還是要搭配重啟機制？
5. **in-flight job 重派的驗證方式**：worker 崩潰重啟後，BullMQ 的 `stalled` 機制與 `attempts` 是否已足以讓
   當時 in-flight 的 job 被重派？需設計可重現的驗證場景（本專案 `concurrency: 2`、有 limiter）。
6. **image 基底與建置細節**：Node 基底（`node:24-alpine`？——已定案為 Node 22 alpine，與 `.nvmrc` 同源；2026-09 起釘為 `node:22.23.3-alpine@sha256:…`（**已變更**（2026-10-23）：改釘 `22.23.4-alpine`，見 §15.6「相依套件資安修補」；**已變更**（2026-12-26）：改為 `26.15.1-alpine`，見 §15.6「Node 26 與相依資安修補」））、workspace 依賴裁剪方式（`pnpm deploy` vs
   filtered install）、`.dockerignore` 範圍、建置產物與 `tsx` 的取捨（容器內跑 `node dist/main.js` 而非 `tsx`）。

### 13.7 初步技術方向

- **process handler 收斂為 `fatal` helper**（示意，實際以 tasks 為準）：

```ts
// apps/worker/src/main.ts bootstrap() 內
const fatal = (kind: string, value: unknown): never => {
  const detail = value instanceof Error ? (value.stack ?? value.message) : String(value);
  log("error", `${kind}（致命，worker 將結束交由監督者重啟）：${detail}`);
  process.exit(1);
};
process.on("unhandledRejection", (reason) => fatal("unhandledRejection", reason));
process.on("uncaughtException", (err) => fatal("uncaughtException", err));
```

  前提是屆時**監督者已就位**——否則不得合併此翻轉（見 13.1 的「兩半」論）。

- **worker Dockerfile（多階段草案）**：builder 階段 `pnpm install --frozen-lockfile`（workspace root context，
  帶入 `packages/contracts`、`packages/shared`）→ `pnpm --filter worker build`；runtime 階段只帶入建置產物與
  production 依賴（`pnpm deploy --filter worker --prod` 或等效裁剪），入口 `node dist/main.js`。
- **compose worker service（草案）**：

```yaml
  worker:
    build:
      context: .
      dockerfile: apps/worker/Dockerfile
    restart: on-failure          # 重試上限與否見 13.6 Q2
    depends_on:
      - redis
      - mongo
    env_file: apps/worker/.env   # 覆蓋 REDIS_HOST/MONGO_URL 為 service name
    healthcheck:                 # 讀 heartbeat，判準見 13.6 Q4
      test: ["CMD-SHELL", "node dist/healthcheck.js"]
      interval: 30s
      timeout: 5s
      retries: 3
```

  注意容器內連線位址是 compose service name（`redis`／`mongo`），與 host 上 `tsx watch` 用的
  `127.0.0.1` 不同——env 注入策略要把這件事處理乾淨（`.env` 分檔或 compose `environment` 覆蓋）。

- **heartbeat 探針**：worker 主迴圈（或 BullMQ worker 事件）週期性 `SET worker:heartbeat <ts> EX <ttl>`；
  healthcheck script 檢查 key 存在且未過期。活著但卡住（活鎖）→ key 過期 → unhealthy 可見。
  （**已變更**：key 現為每實例一把 `worker:heartbeat:<instanceId>`，healthcheck 只看自己的，見 §15.6。）
- **crash-loop 防護交給 Docker**：restart 退避是 Docker 內建（指數、有上限），本 feature 的工作是**驗證**
  而非實作：連續快速失敗時觀察 `docker inspect`／log 的重啟間隔遞增，與 `on-failure` 上限行為。
- **驗證崩潰重啟**：用 13.4 的故障注入旗標（`WORKER_CHAOS` env flag，正式機制而非臨時拋錯 code）注入
  `uncaughtException`／浮空 rejection，觀察行程 `exit(1)` 後由 Docker 拉起新容器、且佇列中的 job 被
  BullMQ 重派、`ai/error`／重試語意不受影響。同一旗標日後供 §16 的故障演練劇本重複使用。

### 13.8 驗收（初步）

- `docker compose up -d worker` 能成功建置並啟動 worker 容器，端到端消化診斷 job（cache、streaming、
  `ai/error` 語意與 host 模式一致）。
- 注入致命錯誤（`uncaughtException`／浮空 `unhandledRejection`）時，worker `exit(1)` 並由 Docker 依退避策略
  自動重啟；log 明確標示致命與重啟。
- 重啟後 in-flight／佇列中的 job 能被消化（不永久卡死），`ai/error`／重試語意與 hotfix 前一致。
- crash-loop 情境（連續快速失敗）觀察到重啟間隔遞增；若設 `on-failure` 上限，達上限後停止且可從 log 判讀，
  不會無限熱迴圈打爆 LLM 配額／Redis／Mongo。
- graceful shutdown 仍正常：`docker stop`（SIGTERM）走既有優雅關閉、在 `stop_grace_period` 內收尾，
  不誤觸致命路徑；致命退出不殘留半開連線。
- 健康探針可判別「活著但卡住」：人工使 heartbeat 停寫，容器狀態轉為 unhealthy。
- 故障注入旗標（`WORKER_CHAOS`）為正式交付：預設關閉、有文件說明，且上述崩潰重啟驗收可用它
  **可重現地**重演（不需改 code 重 build）。
- dev 模式（`tsx watch`）不受影響：`scripts/dev-up.ps1` 照常可用，文件寫清楚兩種模式的使用情境。
- `apps/worker/src/main.ts` 的 handler 已由「log + 續跑」翻為「log + `exit(1)`」，且本指南與程式碼註解一致
  （移除 hotfix 期的「暫時策略」但書）。

---

## 14. Feature 008：整棧容器化與一鍵 Demo（Full-Stack Containerization & One-Command Demo）

> **狀態：已落地**——本 feature 已走完正式 SDD（`specs/008-fullstack-containerization/`）並實作驗收通過。
> 以下「要做／待 clarify」等段落保留起草時的規劃敘述作為由來，現況以各子節的「✅ 已落地」標註為準。
> 2026-09-27 審查修復另將 compose 的 Redis／Mongo 改為只綁 127.0.0.1、api 改讀 `REDIS_PASSWORD`，並補上運維加固
> （redis／mongo healthcheck＋`service_healthy`、資源上限、log 輪替、redis `maxmemory`＋`noeviction`、可選 Redis 認證、
> base image digest 雙釘、BuildKit 快取建置、web 改 `nginx-unprivileged`＋安全 header），見 §15.6。
>
> **前置**：Feature 007 已併回 `develop`（worker Dockerfile 與 compose 模式先由 007 趟坑，本 feature 收割）。
> 決策脈絡見 ADR-002 §5：api/web 容器化從「如需另案」升格為明確排程。

### 14.1 為什麼要有這個 feature（背景）

- **api（Gateway）崩潰的後果比 worker 更重**：所有 WebSocket 連線、訂閱表、jobId 路由同時蒸發。007 只
  監督了錯誤後果較輕的行程，補上 api 的容器化與 restart 才算把「執行模型」這個差距真正收掉。
- **demo 第一印象**：README 的啟動說明從「開四個終端機」變成「`docker compose up` 一鍵起全棧」，對
  可攜性與「我懂容器化」的訊號都是大回報。
- **純打包、無行為變更**：本 feature 不改任何執行語意，與 007 的「行為翻轉」性質不同，所以獨立成案
  （ADR-002 §5.2）。

### 14.2 範圍：要做什麼 vs 明確不做

**要做**（✅ 皆已落地，現況以此處為準）：

- **api 容器化**：`apps/api/Dockerfile`（沿用 007 的多階段模式），compose 增 api service（`depends_on`
  redis/mongo/seed、`restart: on-failure:5`、`stop_grace_period: 15s`、`init: true`）。**api 不宣告 `ports`**
  ——瀏覽器只面對 web 的單一入口，`/ws`／`/diagnoses` 由 nginx 同源反代至 `api:3000`（起草時寫「port 映射」
  已被 clarify 的單一入口拓樸取代，見 FR-006）。並補上優雅關閉處理（顯式 SIGTERM/SIGINT handler →
  `app.close()`；Gateway 的 `onModuleDestroy` 於收尾釋放 ws 連線並關 ws server，否則活躍連線會使關閉掛住，
  FR-004）與健康探針（FR-011）。收尾 code-review 移除了原併用的 `enableShutdownHooks()`（會另掛
  一組訊號監聽器與顯式 handler 競態、重複觸發 `app.close()`），現況與由來見 008 research D5。
  **健康探針已變更**：008 當時 api 沒有任何 GET 路由（探 HTTP 必得 404），故探針以「連 `ws://…/ws`
  等 `system/connected`」實作；**Feature 009 落地 `GET /healthz` 後已改走該端點**（涵蓋 Redis／Mongo
  連通深度，二態 200／503），`apps/api/src/healthcheck.ts` 已改寫、compose 的 `test` 指令不變
  （仍為 `node dist/healthcheck.js`）。現況見 `specs/009-observability-baseline/contracts/health-endpoint.md §6`。
- **web 容器化**：多階段建置（`pnpm --filter web build`）→ runtime 用 **`nginx:alpine`**（起草時列為 14.3
  clarify，已定案）同時提供靜態產物與 `/ws`、`/diagnoses` 的同源反向代理。
  （**已變更，2026-09**：runtime 改為非 root 的 `nginxinc/nginx-unprivileged:1.31.6-alpine`（uid 101），
  容器內 `listen 8080`、compose `8080:8080`，對外入口不變（現況：綁定位址改由 `WEB_BIND` 決定、預設只綁本機，即 `${WEB_BIND:-127.0.0.1}:8080:8080`，見 README「注意事項」）；另加 `server_tokens off`、安全 header、gzip 與快取策略，見 §15.6。）
- **compose profiles 切分執行模式**：`docker compose up -d` 維持只起 infra（dev 迴圈不變，app 仍用
  `tsx watch`）；**`docker compose --profile demo up -d --build`**（起草暫名 `full`，定案為 `demo`）起全棧
  demo，單一入口 `http://localhost:8080`。`demo` 分組涵蓋 web／api／worker／seed。
- **環境變數與定址收斂**：容器內用 service name（`redis`／`mongo`／`api`）；**瀏覽器端走同源相對路徑**
  ——前端產物不內嵌後端絕對位址，故起草時的「WS/API URL 注入方式」一問**已失去適用前提**（同源即無位址
  可注入，FR-009，見 §14.3）。設定經各 app 的 `env_file` 於執行時注入，三端一致。
- **一次性 seed 服務**：復用 api 映像的第三進入點 `node dist/scripts/seed.js`（`restart: "no"`），api 以其
  `service_completed_successfully` 為啟動條件（示範資料先於服務備妥，FR-012）。
- **文件更新**：README 與本指南 §16 的啟動說明改為雙軌（開發模式 vs 一鍵 demo）；`scripts/dev-up.ps1`
  保留為 dev 模式入口。

**明確不做（避免膨脹）**：

- image registry 發布、雲端部署、k8s、CI/CD 管線（ADR-002 §7）。
- HTTPS／網域／反向代理的生產級配置——demo 仍走 `http://localhost`。
- 任何執行語意變更（背壓、queue、streaming 行為一律不動）。

### 14.3 待 `/speckit-clarify` 決定的關鍵問題（✅ 四題皆已定案）

1. **web 伺服方式** → **定案：`nginx:alpine`**（伺服靜態檔並順帶同源反代 `/ws`、`/diagnoses`；一個容器兩件事、零應用程式碼）。（2026-09 改為 `nginx-unprivileged`，仍是 nginx、定案精神不變。）
2. **前端的 WS/API URL 注入** → **已失去適用前提**：clarify 定案入口拓樸為「單一入口 + 同源相對路徑」，前端產物**不內嵌任何後端絕對位址**，故「build-time env vs runtime config」這個選擇題**不再存在**（同源即無位址可注入，FR-009）。後續 feature MUST NOT 據此問題重新設計注入機制。
3. **profile 切法與命名** → **定案：`demo`**（起草暫名 `full`）。infra 不帶分組；`demo` 分組涵蓋 web／api／worker／seed。單獨起某一端以指名服務達成（`docker compose --profile demo up -d worker`）。
4. **seed 時機** → **定案：獨立的一次性服務**（init container 語意，`restart: "no"`），api 以其成功完成為啟動條件；展示者無需執行第二道指令。

### 14.4 驗收（✅ 已通過，判準以 spec SC-001–SC-007 為準）

- 單一指令 `docker compose --profile demo up -d --build` 起全棧：seed `Exited (0)` → web／api／worker `healthy`（複合就緒訊號）。
- 開單一入口 `http://localhost:8080` 完整走 §16.2 的 demo 劇本（telemetry、背壓比值、診斷 streaming、cache 命中）。
- `docker compose --profile demo down` 乾淨收場；`down -v` 後重起可重現初始狀態、劇本可重跑。
- dev 模式不受影響：不帶 profile 的 `docker compose up -d` 仍只起 infra，四終端機流程照舊。
- README 啟動說明雙軌清楚，新機器（只裝 Docker Desktop + clone repo + 填兩份 `.env`）可一鍵起 demo。

---

## 15. Feature 009：可觀測性基線（Observability Baseline）

> **狀態：已落地**——本 feature 已走完正式 SDD（`specs/009-observability-baseline/`）並實作驗收通過。
> 以下「要做／待 clarify」等段落保留起草時的規劃敘述作為由來，現況以各子節的「✅ 已落地」標註為準。
>
> **前置**：Feature 007 已併回 `develop`（延續其 heartbeat 探針）；008 亦已落地。
> 決策脈絡見 ADR-002 §5.3：範圍刻意壓在「基線」，Prometheus/Grafana/OTel 明確不做。

### 15.1 為什麼要有這個 feature（背景）

- **這個專案本身是監控台，但它自己目前不可被監控**——三端只有 console 純文字 log，無法聚合、無法判讀
  健康狀態。把這句話收掉本身就是 demo 敘事的一部分。
- 007 的監督者只解「行程死沒死」；「系統此刻健不健康、行為是否正常」需要日誌與指標承接。
- 結構化日誌 + healthz 是生產的入場券，成本一天級，是「生產意識」最便宜的證明（ADR-002 §3）。

### 15.2 範圍：要做什麼 vs 明確不做

**要做**（✅ 皆已落地，現況以此處為準）：

- **結構化日誌（api/worker）**：以 pino 取代手寫 `log()`／`console.log`，統一 JSON 格式與欄位約定
  （level、time、context、jobId/machineId 等關聯鍵），支援 `LOG_LEVEL` 環境變數。**唯一例外**是
  worker 的致命路徑 `apps/worker/src/lib/fatal.ts`——維持同步純文字 stderr 寫出（pino 的寫入是非同步的，
  改用它會在 `process.exit(1)` 前丟失致命日誌），理由見 `specs/009-observability-baseline/contracts/log-fields.md §7`。
  一次性 CLI 腳本（`seed.ts`、`smoke-gemini.ts`）同樣維持人類可讀輸出。
- **api `/healthz`**：**二態**（`healthy` → 200 / `unhealthy` → 503）回報 api 與 Redis／Mongo 的**即時**
  連通狀態（每次請求即時探測、不快取，免認證、`Cache-Control: no-store`）。008 的 api 容器 healthcheck
  已改由它消費（見 §14.2）。起草時寫的「WS server 連線數概況」未納入 body——連線數屬指標而非健康判準，
  改由下一項的週期摘要承接。
- **關鍵指標入 log（週期性摘要）+ web dev 面板**：queue 深度與 active/failed 計數、WS 連線數、LLM 呼叫
  延遲、cache 命中率，每 `METRICS_INTERVAL_MS`（預設 60000，下限 5000）合併為一則摘要入日誌，並經**新增
  的 `system/metrics` ws 訊息**廣播到 web 的**唯讀 dev 面板**（15.3 Q2 定案為「入 log + dev 面板」兩者
  兼具，見下節）。worker 側指標經 Redis `metrics:worker` 快照交 api 合併——**worker MUST NOT 直接 emit ws**
  （憲章 IV）。（**已變更**：快照 key 現為每實例一把 `metrics:worker:<instanceId>`，api 以 SCAN 掃描合併，見 §15.6。）
- **有損寫入語意明文化**：把「可丟失最後數秒 telemetry、errorlog 在重啟邊界可能重複」寫進
  `persistBatch` 註解與 README，引用 ADR-002 §6.4——有損是可以的，未宣告的有損才是問題。
  **已變更（2026-09-27 審查修復）**：fire-and-forget 寫入已改為有上限 buffer＋每秒批次＋單一 in-flight＋
  丟棄計數，`persistBatch` 已不存在，語意現寫在 `HistoryService` 類別註解；現況見 ADR-002 §6.4 與 §15.6。

**明確不做（避免膨脹）**：

- Prometheus／Grafana、`/metrics` exporter、OTel tracing、告警系統、log 聚合服務（ADR-002 §7 的邊界：
  這些不會讓三個核心賣點更亮）。
- web 端的 log 蒐集／上報（瀏覽器 console 即可）。**注意界線**：009 新增的 web dev 面板是**唯讀展示**
  後端送來的指標，方向是 server → client；「web 端 log 上報」（client → server）仍明確不做。
- 修改任何寫入語意（fire-and-forget 維持，只是明文化）。——009 範圍內遵守；寫入語意之後於 2026-09-27 審查修復另行變更，見 §15.6。

### 15.3 待 `/speckit-clarify` 決定的關鍵問題（✅ 四題皆已定案）

1. **日誌欄位約定** → **定案**：關聯鍵一律 camelCase、與 `packages/contracts` 逐字一致
   （`jobId`／`machineId`／`clientId`），且 **MUST NOT 再把關聯鍵內嵌進訊息字串**（同一筆事件只能有一個
   來源）。每筆固定帶 `service`（api／worker）與 `context`。pretty-print 由 `NODE_ENV` 推導（dev 開、
   production 關），`LOG_PRETTY` 可顯式覆寫；`pino-pretty` 只留 devDependency，不進 production image。
   欄位契約見 `specs/009-observability-baseline/contracts/log-fields.md`。
2. **指標呈現** → **定案：入 log + 前端 dev 面板兩者兼具**（`/stats` endpoint 淘汰——那是機器可抓取的
   匯出端點，落在 ADR-002 §7 明確拒絕的範圍）。面板為**唯讀**、預設收合，由 `VITE_METRICS_PANEL` 控制
   （dev 預設開、production build 預設關），資料來自新增的 `system/metrics` ws 廣播。**面板 MUST 呈現
   四種可區分樣態**：`live`／`stale`（連著但後端停更）／`disconnected`（前端沒連上）／`empty`（尚無資料）
   ——`stale` 與 `disconnected` 的排查方向相反，混為一態面板就沒有判讀價值。
3. **healthz 判準** → **定案：二態，無 degraded 中間態**。全部依賴 `up` → `healthy` + HTTP 200；
   任一 `down` → `unhealthy` + HTTP **503**，body 逐依賴列出 `status`／`latencyMs`／`error`。
   「失聯多久」不設遲滯：每次請求即時探測，單一依賴探測逾時（`HEALTH_PROBE_TIMEOUT_MS`，預設 2000ms）
   即判 `down`——探測**永不拋錯**，逾時與例外一律轉為 `down`。契約見 `contracts/health-endpoint.md`。
4. **與 007 heartbeat 的整合** → **定案：不整合，兩者各自獨立**。`worker:heartbeat`（TTL 30s）是 007 的
   存活探針、由 compose healthcheck 消費；`metrics:worker`（TTL 3 × 間隔）是 009 的指標快照、由 api 的
   收集器消費。命名空間不同、TTL 不同、消費者不同，**MUST NOT 互相取代或合併**——共用會讓兩種失效模式
   （行程死了 vs 指標停更）擠在同一個訊號上，兩邊都變得不可判讀。
   **後續（2026-09-27）**：「不整合」的定案不變，但兩把 key 都改為**每實例一把**——
   `worker:heartbeat:<instanceId>`、`metrics:worker:<instanceId>`（`instanceId` = `WORKER_INSTANCE_ID` ?? hostname）。
   單一 key 在多副本時會讓活著的副本替死掉的副本續命、指標互相覆寫；現在 healthcheck 只看自身實例，
   api 以 SCAN 合併各實例快照（細節見 §15.6）。

### 15.4 驗收（✅ 已通過，判準以 spec SC-001–SC-007 為準）

- api/worker 的所有 log 輸出為結構化 JSON，含 level 與 context，`LOG_LEVEL` 可調（`fatal.ts` 與一次性
  CLI 腳本為明文豁免）。同一次診斷可只用 `jobId` 串起 api → worker → 結果回傳。
- `GET /healthz` 正確反映依賴狀態：手動停掉 Redis 或 Mongo，**數秒內轉為 `unhealthy` + HTTP 503** 且
  body 指名失聯依賴；恢復後轉回 200。容器 healthcheck 已改由它消費（不再是 `/ws` 握手）。
- 從 log 可直接讀出關鍵指標的週期摘要（queue 深度、WS 連線數、LLM 延遲、cache 命中率），且 worker
  缺席時降級為 `worker: null`、api 側兩項照常輸出。摘要**不被 `LOG_LEVEL=warn` 濾掉**（等級由
  `METRICS_LOG_LEVEL` 獨立釘定）。
- **web dev 面板**顯示同一組指標的最新快照且與日誌一致，四種樣態（`live`／`stale`／`disconnected`／
  `empty`）可區分；`VITE_METRICS_PANEL` 關閉時完全不渲染。
- `persistBatch` 的有損語意已明文（註解 + README「已宣告的取捨」+ ADR-002 §6.4 引用），與程式行為一致。
- 三端行為無回歸：telemetry、診斷、streaming 全流程與改動前一致（含 007 的致命語意與 `worker:heartbeat`
  未被影響）。

### 15.5 007–009 之後的候選方向（未排程，刻意不併入三部曲）

以下兩項通過 ADR-002 §7 的判準（會讓核心賣點更亮），但**不併入 007–009**——併入會破壞三個
feature 各自的範圍紀律。記錄在此，待三部曲收尾後再決定是否立案：

- **效能證據自動化**（強化賣點一）：把 ADR-001 §8 的背壓比值（收 N 筆訊息、只觸發 M 次渲染批次）
  做成可重跑的 benchmark 場景（不同 mock 頻率下的比值、幀率），數字與圖表固化進 README，
  取代「demo 時現場手動演」。不併入的理由：它是 **web 端**的量測工作——007 聚焦 worker、
  008 明文「無行為變更」，而 009 的 web 觸及面僅止於**唯讀展示後端指標的 dev 面板**（15.3 Q2 定案），
  不含任何前端量測基礎建設，塞進任何一個都稀釋該 feature 的驗收。
  與 009 的 dev 面板相鄰但不同件事：那是 runtime 觀測，這是離線量測證據。
- **Redis Streams token 回放**（強化賣點三）：斷線重連後 streaming 續傳，是 ADR-002 §6 四項
  「只文件化」差距中唯一會讓賣點更亮的（升級路徑見 ADR-002 §6.2）。不併入的理由：這是
  **streaming 行為變更**，直接牴觸 008「純打包」與 009「不修改任何寫入語意」的邊界；若立案，
  須獨立 feature 並同步修訂 ADR-002 §6.2（從「文件化」升格為「實作」），走完整 SDD。

> **後續（2026-09-27 審查）**：兩項候選已對應到審查報告 §5.4 的建議 roadmap——**011 效能證據自動化**
> （Playwright＋CDP trace 在多個節拍量測訊息數、遙測點數、flush 次數與掉幀率，並修正比值定義）與
> **012 串流韌性**（Redis Streams＋last-id 續傳、重連以 jobId rebind、新增 `GET /diagnoses/:jobId`）；
> 另有 **010 資料層單一來源＋ingestion 邊界**（原列的「順手遷移 `@google/genai`」已在審查修復中完成）。
> 三者皆未排程，立案時仍走完整 SDD。
>
> **已變更（2026-09-27 第二輪審查）**：roadmap 修訂為 **010-lite → 012-lite → 011**（`docs/20260927-research-review02.md` §5.4）；
> 012-lite 改為優先採 BullMQ `returnvalue`＋`GET /diagnoses/:jobId`＋`stalled` 監聽，Redis Streams 降為備選。延後項總表見 ADR-002 §6.5。
>
> **已變更（2026-09-28 第三輪審查；2026-10-21 回補）**：roadmap 再修訂為 **quick-fix → 012-lite → 010-lite（縮小）→ 011**（`docs/20260927-research-review03.md` §5.4）。quick-fix 已於 2.1.0 落地（`fix/20261018-review03-quickfix`，見 §15.6「第三輪審查 quick-fix」）；它用掉契約 1.3.0，其餘三項的契約版號各順延一號為 012-lite＝1.4.0、010-lite＝1.5.0、011＝1.6.0（見 §15.6「第三輪審查 quick-fix」的「roadmap 版號順延」）。上一則的 010-lite → 012-lite → 011 已由本則取代。
>
> **已變更（2026-10-21，ADR-003）**：Redis Streams token 回放候選方向**已拒絕**。012-lite 改以 BullMQ 既有能力解決完成語意——
> worker 把結果當 `returnvalue` 回傳、api 驗證後填進 `job/status.result`，斷線重連以 `GET /diagnoses/:jobId` 取回結果並把
> 進行中的任務改綁到新連線；BullMQ 的 QueueEvents 本身就是一條 Redis Stream，自行實作 Streams 只補得到「重連期間的 token 動畫」，
> 卻要處理 `XADD`／`MAXLEN`／`XREAD`／last-id（第三輪報告 §5.5、§7 定案）。token 串流維持 at-most-once，重連後直接顯示結果、
> 不續播。上方「Redis Streams token 回放」一條保留為原規劃敘述；012-lite 藍圖見 §15.7，決策與推翻條件見
> [ADR-003](adr-003-completion-semantics.md)（2026-10-21 代理裁決、待覆核；第 1、9、17、63 條與 §7.1 已於 2026-10-22 覆核，其餘待覆核）。

### 15.6 1.0.0 之後的現況摘要

本節彙整 **1.0.0（`3e94ac2`，tag 原名 `v1.0.0`、2026-09-28 更名）之後**所有非 SDD 維護分支（fix／upgrade／docs）落地的現況；表中第 1～5 列與其後的 1.1.0 release 準備列於 2026-09-28 以產品版本 **1.1.0**（tag `1.1.0`）發布；第 6～9 列、2.0.0 release 準備列與 SDD feature 013 於 2026-10-17 以產品版本 **2.0.0**（tag `2.0.0`）發布；第 10 列與 2.1.0 release 準備列於 2026-10-18 以產品版本 **2.1.0**（tag `2.1.0`）發布；第 11 列起尚未發布（`CHANGELOG.md` `[Unreleased]`）。只改版號與文件的 release 準備分支、及直接 commit 以「—」列出、不編號。變更明細見 repo 根 `CHANGELOG.md`。這些分支都不是 SDD feature，
但改動了多處跨 feature 的行為；各章 reference code 保留，另以「已變更」註記指回本節。依 `develop` 的 merge 順序
（`git log --oneline --first-parent --merges 3e94ac2..HEAD` 核對）：

| 順序 | 分支 | merge commit | 內容 | 本節小節 |
| --- | --- | --- | --- | --- |
| 1 | `fix/20260927-research-review` | `a8ef62a` | 第一輪審查（`docs/20260927-research-review.md`）P0～P2 修復，16 個 commit | 第一輪審查修復 |
| — | （直接 commit 於 `develop`） | `eab5db4` | 第一輪審查報告移除已修復項目 | — |
| 2 | `upgrade/20260927-tech-stack` | `6be71c6` | 技術棧升級，17 個 commit | 技術棧升級 |
| 3 | `docs/20260927-research-review02` | `63b6f66` | 新增第二輪審查報告 `docs/20260927-research-review02.md` | — |
| 4 | `fix/20260927-research-review02` | `898ccfc` | 第二輪審查 Batch A／B 修復 | 第二輪審查修復 |
| 5 | `fix/20260927-review02-batch-cd` | `4c43d18` | 第二輪報告 Batch C（文件與 release 準備）、Batch D（測試基礎建設），外加 6 項 code-review findings | Batch C／D |
| — | `docs/20260928-release-1.1.0` | `8ae83f4` | 1.1.0 release 準備（版號、CHANGELOG、文件版本註記） | — |
| 6 | `docs/20260927-research-review03` | `3ad0e9b` | 新增第三輪審查報告 `docs/20260927-research-review03.md`（2026-10-15 併入；發現的缺陷含 P1，截至 2.0.0 未修；quick-fix 見第 10 列） | — |
| 7 | `fix/20261017-pause-toggle-label` | `b7f7780` | 修正 013 開發期間改成的固定「暫停」：按下後換成「恢復」（Play 圖示；1.1.0 起即換字，當時為英文 `Resume`）、拿掉 `aria-pressed`、暫停橫幅 `role=status` | 013 UI 全面改版（「暫停」條） |
| 8 | `upgrade/20261017-gemini-3.5-flash-lite` | `7d9f9d9` | 預設 LLM 模型改 `gemini-3.5-flash-lite`、3.x flash 送 `thinkingLevel: MEDIUM`、`AI_MAX_OUTPUT_TOKENS` 預設 4096 | Gemini 3.5 flash-lite 升級 |
| 9 | `docs/20261018-demo-video` | `84feedd` | README demo 影片以 2.0.0 介面重錄、新增錄影劇本 `record-demo.cjs` | Demo 影片重錄 |
| — | `docs/20261017-release-2.0.0` | `45b1460` | 2.0.0 release 準備（版號、CHANGELOG、文件版本註記） | — |
| 10 | `fix/20261018-review03-quickfix` | `09d5a7e` | 第三輪審查報告 §6 Batch E（quick-fix）：P1 與日誌遮蔽、HTTP 錯誤回應、relay 與 Gateway 入站限速、worker 終態事件順序、關閉總時限、web 結果未送達收尾、測試門檻 ratchet；契約升 1.3.0 | 第三輪審查 quick-fix |
| — | `docs/20261018-release-2.1.0` | （以 `git log --first-parent --merges` 為準） | 2.1.0 release 準備（版號、CHANGELOG、文件版本註記，以及首次 Linux CI 抓到的 `ThemeToggle.test.ts` localStorage 洩漏修正；版號由原規劃的 2.0.1 改為 2.1.0，見下方「第三輪審查 quick-fix」裁決 14） | — |
| 11 | `fix/20261021-ci-and-flaky` | （以 `git log --first-parent --merges` 為準） | `ci.yml` 恢復所有分支 push 自動觸發（DOC-18）、修正 nightly mutation 抓到的 `TopBar.test.ts` 不穩定測試、§15.5 roadmap 註記更新 | CI 恢復自動觸發與 flaky 測試 |
| 12 | `fix/20261022-ui-zero-count-neutral` | （以 `git log --first-parent --merges` 為準） | 013 UI 待辦：機群健康四類計數為 0 時數字改中性 `ink-3` | 零值計數中性色 |
| 13 | `fix/20261022-ui-humanize-error-zh` | （以 `git log --first-parent --merges` 為準） | 013 UI 待辦：AI 診斷失敗時未能分類的英文原文不再當主訊息，改顯通用繁中句、原文收進預設收合的「技術細節」 | 失敗訊息英文後援改繁中 |
| 14 | `fix/20261022-ui-tab-title-alert` | （以 `git log --first-parent --merges` 為準） | 013 UI 待辦：分頁標題與 favicon 隨嚴重台數與離線狀態變化（favicon 在執行期依目前主題的 token 組成） | 分頁標題與 favicon 告警 |
| 15 | `fix/20261022-ui-steps-heading` | （以 `git log --first-parent --merges` 為準） | 013 UI 待辦：AI 診斷面板進行中的步驟清單加小標「處理步驟」並以分隔線與原始串流隔開 | 處理步驟小標 |
| 16 | `docs/20261022-adr003-review` | （以 `git log --first-parent --merges` 為準） | 使用者覆核 ADR-003 代理裁決第 1、9、17、63 條與 §7.1；憲章 1.6.1（Principle III 補列 `GET /diagnoses/:jobId`） | ADR-003 覆核與憲章 1.6.1 |
| 17 | `fix/20261023-deps-security` | （以 `git log --first-parent --merges` 為準） | 相依套件資安修補（proxy-addr critical、vite、vitest 4.1.12、source-map-js、qs、postcss-selector-parser、fast-copy）與 `node:22.23.4-alpine` 基底映像；CI 加 `pnpm audit --prod --audit-level=high` | 相依套件資安修補 |
| 18 | `fix/20261226-deps-security` | （以 `git log --first-parent --merges` 為準） | Node 26 升級、mongodb 7／happy-dom 21 與其他 critical／high 相依修補、mongo 7.0.50／redis 7.4.12 映像 | Node 26 與相依資安修補 |

之後的維護分支落地時，MUST 在本表補一列並在下方新增對應小節。改動跨 feature 現況的 SDD feature 也在本節末尾新增小節（目前為「013 UI 全面改版」與「012-lite 串流韌性」；後者的完整藍圖與落地摘要在 §15.7），但不列入本表。

**第一輪審查修復**（`fix/20260927-research-review`，報告 `docs/20260927-research-review.md`）：

- **契約**：`ClientControlMessageSchema`、`CreateDiagnosisBodySchema`／`ResponseSchema`、`AiStreamEventSchema`
  （`ai/*` 帶 `attempt`）、`JobStatusSchema`、`WorkerMetricsSchema` 全面 Zod 化；`machine/data` 為裸陣列、
  以 `isTelemetryPoint` 守衛；`DiagnosisJobPayload` 移除 `promptVersion`；`asyncapi.yaml` 升 1.1.0（其後 1.2.0 見第二輪修復段、1.3.0 見下方「第三輪審查 quick-fix」，各版明細見 repo 根 `CHANGELOG.md`），
  並有 asyncapi↔Zod 漂移測試。
- **建置**：packages `exports` 加 `development` condition，乾淨 clone 免 build 即可 typecheck／test；
  worker／web dev 即時吃 packages src，api `start:dev` 先以 `tsc` build packages（改 packages 後需重跑）；
  Node 統一 22（`.nvmrc`、`engines >=22`、CI 讀 `.nvmrc`；**已變更**：`engines` 已收緊為 `>=22.12`、pnpm 升 10，見下方技術棧升級小節）；CI 補 `pnpm build`。
- **api**：Gateway 輸入加固（`safeParse`、error listener、`maxPayload` 16 KiB、Origin 白名單
  `WS_ALLOWED_ORIGINS`、`machineIds` 與名冊取交集）；`uncaughtException`／`unhandledRejection` 同步寫
  JSON fatal log 後 `exit(1)`；env Zod fail-fast；讀 `REDIS_PASSWORD`；Redis 連線分 blocking／command；
  `POST /diagnoses` Zod 驗證＋冪等（201／400／415／409／503，見 §8.4 註記）；最終失敗由 api 補送
  `ai/error(worker_failed)`；telemetry 寫入改有上限 buffer（5000）每秒批次、單一 in-flight、溢位丟最舊並
  計數、錯誤 log 節流、errorlog 佇列區分可重試／終局；關閉順序 stopProducer → flush（5s）→ `app.close()`；
  既存 telemetry collection 的 TTL 以 `collMod` 更新（`TELEMETRY_TTL_SECONDS` 改值真的生效）；errorlogs
  補 TTL index（30 天）。compose 的 Redis／Mongo 只綁 127.0.0.1。
- **worker（AI 管線）**：
  - 去重：取鎖後 double-check cache、`randomUUID` 鎖值＋Lua compare-and-del；`AI_DEDUPE_LOCK_SECONDS × 1000 ≥ AI_TIMEOUT_MS + 5000`（5 秒餘裕） 啟動驗證。
  - 逾時：`AbortSignal.timeout(AI_TIMEOUT_MS)` 統一逾時並交給 SDK，殭屍串流不再送 token。
  - SDK：遷移至 **`@google/genai`**；`responseJsonSchema` 由 `DiagnosisResultSchema` 產生走原生 structured output；
    僅 `gemini-2.5-flash` 系列送 `thinkingBudget: 0`（**已變更**：3.x `flash`／`flash-lite` 另送 `thinkingLevel: MEDIUM`，見下方「Gemini 3.5 flash-lite 升級」）。
  - `AiProvider` 新形狀：`id`／`model`／`signal`／`finishReason`／`usage`，錯誤為 `AiProviderError{retryable}`。
  - 重試：非最終嘗試不送 `ai/error`，所有事件帶 `attempt`，不可重試錯誤轉 `UnrecoverableError`。
  - 空脈絡短路：窗口內無 telemetry、`latestState` 為 `unknown`、無 errorlog、無維修紀錄時，送不可重試的
    `ai/error(no_context)`，不查快取、不取鎖、不吃 `AI_RPM`、不打 LLM（`isEmptyContext`，`context-builder.ts`）；名冊內有資料的機台不會觸發。
  - 金鑰：`GEMINI_API_KEY` **任何環境皆可留空**，缺席時每筆診斷立即以 `provider_error` 失敗、不重試。
  - 限流：**取鎖後 Redis 固定窗 `ai-rpm:<分鐘>`＋`moveToDelayed`**，取代 BullMQ limiter；cache 命中與等待者不吃額度。
  - 寫入：先 insert `diagnoses`（`jobId` unique，衝突退回非 unique）再 set cache；cache 讀回 `safeParse`；
    `diagnosisTriggers` TTL 30 天；signature 含 provider id＋model＋`PROMPT_VERSION`。
  - env fail-fast（新增 `WORKER_CONCURRENCY`、`REDIS_COMMAND_TIMEOUT_MS`）；關閉時 dedupe 等待迴圈交回佇列
    （`stop_grace_period` 45s 維持）；heartbeat 依處理槽進度判斷卡死。
- **web**：jobId 前端產生、送出前先建 pending；in-flight 去重；fetch 15s 逾時；`attempt` 換輪清空串流文字；
  `ai/done` 二次 schema 防線；StreamingPanel 不再逐 token 朗讀；行動版 dialog／focus trap；溢位合併與
  `droppedMessages` 計入背壓比值；Pause 且連線中凍結 stale；退避在 `system/connected` 才歸零（已變更為 `machine/subscribed`，見下方 web 條）、`online` 事件重連；
  `machines` 改 `shallowRef`；Tailwind token 依 design-spec v0.5（`canvas`、`fg-subtle` #7C8A98、`2xs`／`pill`／`md`／`lg`／`number`；**已變更**：013 起 design-spec 退役、token 改為雙主題 CSS 變數，見下方「013 UI 全面改版」）。
- **worker 多實例 key**：`worker:heartbeat:<instanceId>`（TTL 30s）、`metrics:worker:<instanceId>`（TTL 3 × 間隔）；
  `instanceId = WORKER_INSTANCE_ID ?? os.hostname()`（容器內即 container id；限 `^[A-Za-z0-9._-]+$`、≤128，不合法拒絕啟動）。
  demo 容器內 `WORKER_INSTANCE_ID` 由 compose `environment` 釘為空字串，一律使用 hostname（container id），`apps/worker/.env` 裡的值只對 host 直跑生效。
  worker healthcheck 只看自身實例的 key；api 每個結算週期以 `SCAN MATCH metrics:worker:* COUNT 100` 分頁＋`MGET`，
  逐筆 `WorkerMetricsSchema` 驗證、排除 `collectedAt - snapshotAt > 2.5 × windowMs`（容忍 worker 漏寫一次） 的舊快照後合併（`count`／`hits`／
  `misses` 加總、`avgMs` 以 count 加權、`p95Ms` 取最大作近似上界、`maxMs` 取最大、`hitRate` 重算、`snapshotAt` 取最新；
  零筆 → `worker: null`），`WorkerMetrics` 契約形狀不變；worker 優雅關閉時主動 `DEL` 自身兩把 key，崩潰靠 TTL＋讀取端過濾。
  Gateway 仍為單實例（ADR-002 §6.1）。
- **運維層（compose／Dockerfile／nginx）**：
  - redis（`redis-cli ping`，有密碼時經 `REDISCLI_AUTH`）與 mongo（`mongosh --eval "db.adminCommand('ping').ok"`、`start_period` 40s）
    加 healthcheck，api／worker／seed 改 `depends_on: condition: service_healthy`。
  - 所有服務共用 `x-logging`（json-file `max-size 10m` × `max-file 3`）與 `deploy.resources.limits`（redis 384m／0.5、mongo 1g／1.0、
    api 512m／1.0、worker 512m／1.0、seed 256m／0.5、web 128m／0.5）。
  - redis `--maxmemory 256mb --maxmemory-policy noeviction`（BullMQ 要求 noeviction）；host shell 或 repo 根 `.env` 設
    `REDIS_PASSWORD` 即以 `--requirepass` 啟用認證（探針同步帶密碼），此時 `apps/api/.env(.demo)` 與 `apps/worker/.env` 必須同值。
  - `stop_grace_period`：worker 45s（AI 逾時 30s＋寫入 ≤10s＋緩衝；dedupe 等待迴圈會交回佇列、不計入；調高 `AI_TIMEOUT_MS`
    MUST 一併調高）、api 15s（stopProducer → flush 5s → `app.close()`）。**已變更**（2026-10-18）：兩端另有行程內關閉總時限——api 12 s、worker `AI_TIMEOUT_MS`＋10 s，逾時記 warn 後 `exit(0)`；兩端都對第一次訊號後 1 秒內的同名訊號視為重送而忽略，見下方「第三輪審查 quick-fix」。
  - base image tag＋digest 雙釘（`node:22.23.3-alpine`、`nginxinc/nginx-unprivileged:1.31.6-alpine`、`redis:7.4.11-alpine`、
    `mongo:7.0.43`；**已變更**（2026-10-23）：node 改釘 `22.23.4-alpine`，見下方「相依套件資安修補」）；升版流程：`docker buildx imagetools inspect <image>:<tag>` 取新 digest，tag 與 digest 一起改。
  - 建置：BuildKit `RUN --mount=type=cache`＋`pnpm fetch`＋`pnpm install --offline --filter <app>...`；`pnpm deploy --legacy --prefer-offline`
    （legacy deploy 會跑一次解析、需要 registry metadata，**但版本仍依共用 lockfile**——2026-09-27 乾淨 cache 實測 api image 全部 production 套件與 `pnpm-lock.yaml` 逐一相同（計數方法與數字見 README「技術棧」部署列），見 ADR-002 §6.5；撰寫時曾寫「不讀 lockfile」，已更正。pnpm 10 起非 injected workspace 須加 `--legacy`，否則 `ERR_PNPM_DEPLOY_NONINJECTED_WORKSPACE`）。全棧 demo 需 BuildKit（Docker 23+ 預設）。
  - web runtime 改 `nginx-unprivileged`（uid 101），容器內 `listen 8080`、compose `8080:8080`（對外入口不變；現況為 `${WEB_BIND:-127.0.0.1}:8080:8080`，預設只綁本機）；`server_tokens off`、
    `X-Content-Type-Options`、`X-Frame-Options DENY`、`Referrer-Policy`、CSP（`default-src 'self'`、`connect-src 'self'`——CSP3 的 `'self'` 已涵蓋同源 ws/wss；要相容舊 Safari 再加回 `ws: wss:`、
    `frame-ancestors 'none'` 等）、gzip、`/assets/` `immutable` 一年、`index.html` `no-cache`。
  - packages 加 `files: ["dist"]`、`sideEffects: false`（runtime image 不再帶 src／測試）；root `pnpm.overrides`（multer ≥2.3.0、
    qs ≥6.16.0、body-parser ≥1.20.6、postcss ≥8.5.23、nanoid ≥3.3.18）使 `pnpm audit --prod` 由 19 項（9 high）降至 3 項（0 high，
    餘 file-type 與 `@nestjs/core` 需升主版本；**已變更**：2026-09 技術棧升級改用 NestJS 11（Express 5）＋`@nestjs/bullmq` 12 後 `pnpm audit --prod` 歸零，multer／qs／body-parser 三項 override 因 Express 5 相依鏈已自帶修補版而移除（**已變更**（2026-10-23）：因 `@stryker-mutator/core` → typed-rest-client 釘 `6.15.1`，重新加入 `qs@<6.16.0`，見下方「相依套件資安修補」），現況見 root `package.json` 的 `pnpm.overrides`）；`.gitignore` 補 `*.tsbuildinfo`、`.vite/`。

**技術棧升級**（`upgrade/20260927-tech-stack`，merge `6be71c6`；依據為該分支 commit、root／各套件 `package.json` 與
`docs/20260927-research-review.md` §4 表）：

- **後端框架**：NestJS 10 → **11.2.6**（預設 **Express 5**，express 5.2.1）、`@nestjs/bullmq` 10 → **12.0.0**、`@nestjs/cli` 11；
  本專案只有 `/diagnoses` 與 `/healthz` 兩條路由、無萬用字元路由，Express 5 路由語法變更不需改程式。`pnpm audit`（全量與 `--prod`）**歸零**，
  multer／qs／body-parser 三項 override 移除（現存 override 只剩 postcss、nanoid）。BullMQ 5／ioredis 5／mongodb 6 維持。
- **前端工具鏈**：Vite 5 → **7.3.6**（刻意不升 8／Rolldown）、`@vitejs/plugin-vue` **6**、vue-tsc **3**、Vue `~3.5` patch、Pinia 2 → **3**、
  eslint-plugin-vue **10**（eslint 本體維持 9）；Tailwind 3 維持（v4 視覺回歸風險高、收益低）。`vite.config.ts` 不需改動；Vite 6 起
  `resolve.conditions` 依 `NODE_ENV` 展開，dev 讀 packages `src`、`vite build` 讀 `dist`。
- **測試**：vitest 2 → **4.1.11**（全套件；移除 critical advisory）；vitest 4 預設不排除 `dist`，各套件 `vitest.config.ts` 補 `exclude`。
- **Zod 3 → 4.6.5**：
  - 移除 `zod-to-json-schema`，漂移測試與 Gemini `responseJsonSchema` 改用內建 `z.toJSONSchema`（Gemini schema 逐鍵相同、prompt sha256 不變，故 `PROMPT_VERSION` 未升）。
  - 驗證加嚴：`z.uuid()`（RFC 4122 版本位）、時間戳改 `z.iso.datetime({ offset: true })` 對齊 RFC 3339；生產端 `randomUUID()`／`toISOString()` 皆通過。
  - 外部可見變化：`POST /diagnoses` 的 400 回應 `issues[].code` 由 `invalid_string` 變 **`invalid_format`**（repo 內無消費者）。
  - **接受的代價**：web bundle 約 190 kB → **224.32 kB（gzip 75.62 kB）**，來自 Zod 4 classic 本體（方法鏈 API tree-shake 差、預設載 en locale）；
    `events.ts` 的 schema 建構已標 `@__PURE__`。後續選項為 web 改用 **`zod/mini`**（審查報告 02 §5.5 實測 Zod 部分 gzip 約 29.7 → 9.4 kB），
    需改寫 contracts 撰寫 API，屬跨 feature 決策，立案前須走 ADR；目前未排程。
- **契約**：五個控制訊息型別（`TelemetryPoint`、`SystemConnected`、`MachineSubscribed`、`Pong`、`SystemMetrics`，另含 `SystemUnauthorized`）
  由手寫 TS 改為 Zod schema＋`z.infer`，export 名稱不變；asyncapi 漂移測試擴為 12 則 message 與 3 個 `components.schemas` 全數結構比對，
  並有覆蓋率測試（新增 message 漏列即紅），`format` 不再略過；`system/metrics` 驗證規則上收契約，web 改用 `SystemMetricsSchema`。
  高頻 `machine/data` 仍只走手寫 `isTelemetryPoint`（硬規則 1）。此分支未改 wire 結構，`info.version` 當時維持 1.1.0（第二輪審查 DOC-2 認定驗證加嚴與 `invalid_format` 仍屬契約變更，已併入 1.2.0，見下方第二輪修復段）。
- **套件管理與 Node**：pnpm 9.0.0 → **10.34.5**（root `packageManager` 附 sha512 hash）；pnpm 10 預設不跑依賴 lifecycle scripts，
  `onlyBuiltDependencies` 明列 esbuild、msgpackr-extract，其餘列入 `ignoredBuiltDependencies`。pnpm 10 的 `pnpm deploy` 對非 injected
  workspace 須加 **`--legacy`**（api／worker Dockerfile 已改）。root `engines.node` 由 `>=22` 收緊為 **`>=22.12`**（Vite 7／plugin-vue 6 最低需求）。
  Node 版本三者關係：repo 根 `.nvmrc` 為 **`22`**（開發與 CI 的版本單一來源，CI 以 `node-version-file` 讀取），Dockerfile 釘
  **`node:22.23.3-alpine`**（tag＋digest）作可重現建置，root `engines.node >=22.12` 是最低可用門檻——`.nvmrc` 解析出的 22 線最新版與
  Dockerfile 的 22.23.3 都滿足它（**已變更**（2026-10-23）：Dockerfile 改釘 `node:22.23.4-alpine`，見下方「相依套件資安修補」）。
- **建置**：`packages/shared` 補 `tsconfig.build.json` 排除測試檔。

**第二輪審查修復**（`fix/20260927-research-review02`，merge `898ccfc`，報告 `docs/20260927-research-review02.md`）：

- **契約版本**：`asyncapi.yaml` 的 `info.version` 當時升為 **1.2.0**（**已變更**：現為 1.3.0，見下方「第三輪審查 quick-fix」；向後相容的 minor：涵蓋技術棧升級帶來的驗證加嚴與 `invalid_format`、本輪新增的 optional `system/metrics.persist` 等），各版變更明細見 repo 根 `CHANGELOG.md`。

- **api Gateway**：
  - 授權：有設 `WS_AUTH_SECRET` 時 `ai/*`、`job/status`、`system/metrics` 只送已授權連線；未設時連上即授權。
  - 違規（畸形訊息、錯誤 token；**已變更**：2026-10-18 起含超過入站速率，見下方「第三輪審查 quick-fix」）累計 10 次以 `1008` 關閉；有 `WS_AUTH_SECRET` 時 `WS_AUTH_GRACE_MS`（預設 10000，1000–60000）內未授權亦 `1008`；心跳改為帶 nonce 的協定層 ping，pong 須原樣帶回。
  - 慢 client：`WS_SEND_HIGH_WATER_BYTES`（預設 1048576，65536–268435456）超標略過高頻流推送（遙測批次與 `ai/token`；`ai/done`／`ai/error`／`job/status` 等終態與控制訊息照送，漏掉的 token 由 `ai/done` 補齊）、連續 3 tick 超標 terminate；
    `MAX_WS_CONNECTIONS`（預設 500，1–100000）達上限 upgrade 回 503；有 `WS_AUTH_SECRET` 時未授權連線子上限 `max(10, floor(20% × MAX_WS_CONNECTIONS))`（**已變更**：2026-10-18 起再取 `min(MAX − 1, …)` 與 `max(1, …)`，見下方「第三輪審查 quick-fix」）。
  - 授權期限改由獨立 sweep 檢查（間隔 `min(WS_HEARTBEAT_MS, WS_AUTH_GRACE_MS)`），不再受心跳間隔拖長。
  - `POST /diagnoses`：檢查順序為名冊 `404` → `socketId` 在線／已授權（否則 `409`，中文 message）→ `jobId` 冪等；既有 `409` 條件不變。
  - relay 的 Redis／QueueEvents 錯誤日誌改為轉態節流（轉態時記、故障期間每 30 秒至多一則）；`system/metrics` 新增 optional `persist: { dropped, failed }`。
- **web**：ping 後 5 秒未回 pong 即視為斷線、立即重連；Diagnose 只在連線就緒時可按（`system/connected` 且已 `machine/subscribed`、未斷線、未收到 `system/unauthorized`），卡片 icon 等所有入口共用同一閘門（未就緒時不送 POST）；退避改在 `machine/subscribed` 才歸零；`409` 顯示可讀訊息；
  `system/unauthorized` 以 TopBar「未授權」chip 呈現；內嵌面 token 改名 `bg-surface-inset`（design-spec v0.6；013 起 design-spec 已退役，現況 token 見 `apps/web/DESIGN.md`）。
- **worker**：chaos 在 production 預設拒絕武裝，容器內演練需另設 `WORKER_CHAOS_ALLOW_IN_PRODUCTION=true`（§16.3 第 5 列）；
  新增 `AI_MAX_OUTPUT_TOKENS`（2048，截斷視為不可重試的 `schema_invalid`；**已變更**：預設改 4096，見下方「Gemini 3.5 flash-lite 升級」）、`AI_TEMPERATURE`（0.2）；
  鎖 TTL 條件改為 `AI_DEDUPE_LOCK_SECONDS × 1000 ≥ AI_TIMEOUT_MS + 5000`；致命 kind 補 `invalidConfig`／`bootstrap`。
- **運維**：web 入口改 `${WEB_BIND:-127.0.0.1}:8080:8080`（對外示範設 `WEB_BIND=0.0.0.0`）；nginx 對 `/diagnoses`
  `limit_req` 10 r/m、burst 5、超限 `429`，`/ws` `limit_conn` 每來源 20 條（Docker Desktop 下來源皆為 gateway，兩者皆實為全體共用一桶）；redis／mongo
  `restart: unless-stopped`；web `depends_on: api: service_healthy`；api／worker 加 `files: ["dist"]`、worker build 排除
  `smoke-gemini.ts`、`.dockerignore` 補 `**/` 前綴；demo `TELEMETRY_TTL_SECONDS` 改 86400；五套件 test 移除 `--passWithNoTests`。
  root 聚合 script 內的裸 `pnpm` 需先 `corepack enable`（README 已註明）。

**Batch C／D**（`fix/20260927-review02-batch-cd`，merge `4c43d18`；報告 `docs/20260927-research-review02.md` §6）：

- **Batch C（文件與 release 準備）**：
  - 契約：`asyncapi.yaml` 的 `info.version` 當時升為 **1.2.0**（其後升 1.3.0，見下方「第三輪審查 quick-fix」；明細見上方第二輪修復段與 `CHANGELOG.md`「asyncapi 契約版本」）；新增 repo 根 `CHANGELOG.md`（版本策略：產品版本與契約版本兩條獨立演進）。
  - 產品版本：六份 `package.json`（root 新增 `version`、五套件由 `0.1.0` 對齊）為 **1.1.0**，已於 2026-09-28 與 tag `1.1.0`、CHANGELOG 條目一致發布（產品 tag 自此不帶 `v` 前綴；**已變更**：2026-10-17 六份升為 2.0.0、tag `2.0.0`；2026-10-18 升為 2.1.0、tag `2.1.0`）。
  - 憲章升 **1.5.0**：Principle III「型別來源分層」改為全部 WS message 與 `POST /diagnoses` 一律 Zod＋`z.infer`；Governance 新增「跨 feature／跨分支決策 MUST 回補真實來源（涵蓋維護分支）」與「契約變更 MUST 升 `info.version` 並記 CHANGELOG」。`CLAUDE.md` 補「維護分支」小節。
  - 本節由「2026-09 修復摘要」改名為「1.0.0 之後的現況摘要」（原「v1.0.0 之後」，隨 tag 更名）並加上維護分支表；ADR-002 新增 §6.5「已知未做與延後項」表。
  - specs 001–008 補狀態與「已變更」橫幅；第一輪報告數字更正後凍結為歷史快照。
  - 文件一致性自動檢查：`packages/contracts/src/docs-contract-version.test.ts`（README／指南／CHANGELOG 的 `info.version` 現況宣稱＝`asyncapi.yaml`）、api／worker 各一支 `readme-env-table.test.ts`（README 環境變數表涵蓋 `env-schema.ts` 全部 key、反向不留幽靈變數）。
- **Batch D（測試基礎建設）**——指令、前置與門檻以 README「測試與品質門檻」為準：
  - **覆蓋率**：root `vitest.config.ts` 以 `test.projects` 聚合五個套件，`pnpm test:coverage`（`@vitest/coverage-v8`，合併報告）；不退步門檻 lines 60％／branches 50％（**已變更**：2026-10-18 起為隔離實測 −3 的 89％／85％，另有十個核心檔逐檔下限，見下方「第三輪審查 quick-fix」；012-lite 合併門第 1 輪起為十三個，加入 `job-routing-registry.ts`、`diagnosis-lookup.service.ts`、`job-status-payload.ts`，見 §15.7.6）；CI 以它取代 `pnpm test` 並上傳 lcov。2026-09-28 實測總計 lines 約 81％、branches 約 76％。
  - **整合測試**：worker／api 各有 `vitest.integration.config.ts` 與 `test:integration`，需 `docker compose up -d`；Redis db 15＋隨機前綴、Mongo 隨機資料庫、測後清理。涵蓋 Lua compare-and-del 鎖、並發去重、鎖換手、限流 `INCR`／`EXPIRE`、cache／lock TTL、`collMod`、Mongo 錯誤碼 85／86／11000、`HistoryService.writeOnce` 計數協調。實測修正一則認知：Mongo 7 允許**不同名**的非 unique 與 unique `{ jobId: 1 }` 索引並存（此時重複資料撞 11000 而非 85），`diagnosis-repository.ts` 註解已更正。
  - **跨 process e2e**：新套件 `tests/e2e`（`@flow-gatekeeper/e2e`，`pnpm test:e2e`）＋`docker-compose.e2e.yml`：獨立專案 `flow-gatekeeper-e2e`、只開 `127.0.0.1:18080`、env 一律用已提交範本、worker `AI_PROVIDER=fake`；四場景（訂閱→POST→事件序列、cache 命中、409／404、worker `SIGKILL` 後 stalled 重派），跑完 `down -v`。需 Compose 2.24.4+（`!reset`／`!override`）；一鍵 demo 本身仍 2.20.2+。
  - **fake AiProvider**：`apps/worker/src/ai/fake-provider.ts` 實作 `AiProvider`（硬規則 4），固定假診斷逐段串流；由 `AI_PROVIDER`（`gemini`｜`fake`，預設 `gemini`）、`FAKE_AI_TOKENS`（20，1–1000）、`FAKE_AI_TOKEN_DELAY_MS`（500，0–60000）控制，production 下允許但啟動 warn、非法值拒絕啟動。`id`／`model` 進快取簽章，不與 gemini 快取互相命中。
  - **變異測試**：`stryker.config.mjs` 只變異五個接線層核心檔、`break` 70；`.github/workflows/nightly-mutation.yml` 每日由 `main` 排程、checkout `develop`。首跑總分約 72，`monitoring.gateway`（66.5）與 `processor`（62.7）單檔低於 70，列追蹤。
  - **斷言面補齊**（報告 TQ-4～TQ-9）：`processor` 事件序列與重試分支、`job-status-relay`、`HistoryService`、pino logger 包裝、web 元件測試（`CopilotDrawer`、`MachineNodeCard`、`MetricsPanel`、metrics store）。
  - **CI**：`ci.yml` 改為契約 lint → typecheck → lint → `test:coverage`（含門檻、上傳 lcov）→ build，加 `permissions: contents: read`、`concurrency`、`timeout-minutes: 20`；當時仍只保留 `workflow_dispatch`（**已變更（2026-10-21）**：恢復所有分支 push 自動觸發，見下方「CI 恢復自動觸發與 flaky 測試」）。
- **code-review findings（6 項，行為與結構收斂）**：
  - Gateway「已發 close(1008) 但對端不回 close frame」的逾期回收：**現況為逐連線計時器**——`requestClose()` 發出 close 時掛 `setTimeout(min(WS_HEARTBEAT_MS, WS_AUTH_GRACE_MS)).unref()`，到期即以 `close-not-honoured` terminate，對端正常回 close 時由 `cleanup` 清掉計時器；**未設 `WS_AUTH_SECRET` 時違規關閉也適用**，且不依賴心跳或授權 sweep 的檢查間隔（`f2d9cb0`）。演進：`12dcdd5` 先把回收放在心跳 sweep，final-review（`620d4b6`）補回授權 sweep 共用檢查，final-review-2 再改為逐連線計時器並移除兩個 sweep 的回收分支。
  - Gateway 以逐連線 `closeTimer` 為「關閉中」的單一來源（`isClosing()` 由其推導），違規與授權逾期共用唯一關閉入口 `requestClose()`，移除重複的 `closing` 旗標（原以 `closeRequestedAt` 時戳表示，`f2d9cb0` 改為計時器）。
  - web `useDiagnoseTrigger`：`hasClient` 改由 `connectionBlockedReason` 推導，連線把關條件只寫一處。
  - 日誌節流器收進 `@flow-gatekeeper/shared/logging`（`packages/shared/src/logging/throttle.ts`）：`LogThrottle`、`ConnectionErrorThrottle` 與共用節流窗常數 `ERROR_LOG_THROTTLE_MS`（30 s），api 與 worker 不再各抄一份；api `lib/connection-error-throttle.ts` 只留 ioredis 事件接線。
  - worker 連線錯誤節流的 key 只用連線名、不含錯誤內容（`createThrottledErrorReporter().error(conn, log)`），key 集合有界。
  - `docker-compose.yml` 的 healthcheck `start_interval` 註解補上 Compose CLI 2.20.2+ 需求（與 README 前置需求一致）。
- **最終兩段式審查（2026-09-28）**：全支 `develop..HEAD` 收尾前分兩段審查，修正共 9 個 commit（標 `[final-review]`／`[final-review-2]`），逐項判定見報告附錄 C.9。
  - **第一段**：乾淨 Opus 5.5 跑 `/code-review xhigh develop..HEAD`，13 項 findings、修 9 項（6 commit：`620d4b6`、`67a7f0b`、`3e1436a`、`591b380`、`c3cf2ba`、`0348a35`），統籌者另補漏 1 commit（`aadbe96`）。主要修正：Gateway 授權 sweep 補回關閉逾期回收（後被第二段取代）；worker `findJobIdIndex` 在同鍵 unique 與非 unique 索引並存時**優先認 unique**，不誤 drop 既有索引；`AI_PROVIDER=fake` 時略過 `GEMINI_MODEL` thinking 警告；e2e harness 起全棧前無條件 `down -v`、ws-client 常駐 error listener、整合測試完整還原 Nest Logger；nightly mutation timeout 放寬到 180 分（推估值，待 runner 實測收斂）；`tests/e2e/package.json` 移除 `version` 維持「六份 package.json 對齊 tag」。補漏：契約 `system/metrics.collectedAt` 語意改為僅供顯示與稽核、新鮮度以收訊時刻判定（報告 CT-4）；`apps/api/.env.demo.example` 補 `METRICS_INTERVAL_MS`／`METRICS_LOG_LEVEL`（DOC-11）；README 明寫 `AI_TIMEOUT_MS` MUST 小於前端 45 秒 watchdog。
  - **第二段**：Fable 5.1 對上述 fix commit 跑 `/code-review high`，8 項 findings 全修（`f2d9cb0`、`11223ca`）：關閉逾期回收改為**逐連線計時器**（見上方 code-review findings 第一點）；`packages/contracts` `collectedAt` 註解與 asyncapi 同步；api 新增 `src/test-support/nest-logger.ts`（`overrideNestLogger`／`silenceNestLogger`）取代三處手抄；e2e ws-client 握手階段加逾時並 terminate。
  - **未修、待決**：`AI_PROVIDER=fake` 在 production 只 warn、是否改為須 opt-in 旗標（需使用者決策）；`@vitest/coverage-v8` 釘死而 `vitest` 用 caret，下次升級相依時統一；兩項重構類建議。報告第二輪其餘未排程項已集中到 ADR-002 §6.5.1。
  - **收尾數字**（2026-09-28 實跑）：`pnpm test:coverage` 94 檔 982 測試通過，lines 81.52％、branches 76.56％；整合測試 27（worker 20＋api 7）；e2e 5 場景；契約 lint／typecheck／lint／`pnpm -r build` 全綠。
- **e2e 實測發現（留給 012-lite）**：worker 被 `SIGKILL` 後，BullMQ 需等 job lock（30 s）過期、再經 stalled 檢查（每 30 s，先標記、下一輪才搬回 wait），重派的 `waiting`／第二次 `active` 約在 kill 後 **92 秒**才出現、`completed` 約 101 秒；這段期間前端**收不到任何事件**，已超過前端 45 秒無進展 watchdog。stalled 重派**不遞增** `attemptsMade`，重跑的 `ai/*` `attempt` 維持 1、`seq` 從 0 重播。這是審查報告 AR-1／AR-3（relay 未監聽 `stalled`、等待者無 keepalive）的實測佐證，處理排入 roadmap 012-lite（ADR-002 §6.5）。**已落地（012-lite，2026-10-21）**：relay 監聽 `stalled` 並送 `reason: "stalled"`、worker keepalive 10 s、BullMQ lock 15／5／2，設計上界約 35 s；`attempt`／`execution` 改由 `job/status` 帶（見 §15.7.6）。上述 92 s 為當時的實測。

**Gemini 3.5 flash-lite 升級**（`upgrade/20261017-gemini-3.5-flash-lite`，merge `7d9f9d9`，2026-10-17；使用者裁決：2.5 系列已舊，改用另一專案每天穩定使用的 `gemini-3.5-flash-lite`）：

- **預設模型**：worker `GEMINI_MODEL` 預設由 `gemini-2.5-flash` 改為 `gemini-3.5-flash-lite`（`env-schema.ts`、`smoke-gemini.ts`、`apps/worker/.env.example`）。
  模型名進快取簽章，換模型後舊快取自然失效；契約不變。
- **thinking 設定**：`lib/model-capabilities.ts` 新增 `leveled` 類——3.x 以後的 `flash`／`flash-lite`（含 preview 變體）不接受 `thinkingBudget: 0`
  （實測 400），改送 `thinkingConfig.thinkingLevel: MEDIUM`（`THINKING_LEVEL` 常數）；3.x 的 pro 等其他變體維持 `always-on`、不送設定；2.5 flash 系列仍送 `thinkingBudget: 0`。
  等級由使用者在實測後裁決（`gemini-3.5-flash-lite` 短 prompt：HIGH 首 token 約 2.5 s／thoughts 約 600；MEDIUM 約 2 s／450；LOW、MINIMAL 不到 1 s 但不思考）。
- **輸出上限**：thinking token 計入 `maxOutputTokens`。真實診斷 prompt 實測 MEDIUM 的 thinking token 為 0～約 1150（模型動態決定，多數為 0）、
  結果約 200～470 token，單次實測合計最多約 1460（兩個上界相加約 1620）；`AI_MAX_OUTPUT_TOKENS` 預設因此由 2048 改為 4096（2.5 倍以上餘裕）；`leveled` 模型低於 4096 時 worker 啟動會 warn，
  `always-on` 模型的 8192 門檻不變。usage log 另記 `thoughtsTokens`，截斷時可判斷是 thinking 還是回覆吃掉上限。
- **temperature 維持 0.2**：Google 的 Gemini 3 開發指南建議所有 Gemini 3 模型維持 1.0（低於 1.0 可能 looping 或品質下降）。合併門第 1 輪提出後，
  以真實診斷 prompt 交替實測 0.2 與 1.0（各 10 次，其中 3 次撞 429 不計）：兩者皆 0 次截斷、全部通過 schema；0.2 嚴重度 8／9 一致、回中文 9／9，
  1.0 為 6／8 與 6／8。使用者裁決維持 0.2；若日後 log 出現 `max_tokens` 截斷，先試 1.0。
- **smoke 與預設值單一來源**：`smoke:gemini` 改送與 worker 相同的 `thinkingConfigFor(model)`（模型拒收 thinking 設定時 smoke 就會失敗）；預設模型名改由
  `env-schema.ts` 的 `DEFAULT_GEMINI_MODEL` 單一來源。模型判定只依名稱：`gemini-flash-lite-latest` 這類不帶版本號的 `*-latest` 別名判不出系列（不送 thinking 設定、不檢查上限），啟動時 warn 建議寫完整模型名。
- **回應性（003 SC-001「首 token ≤ 5 s」）**：真實 prompt 實測首 token 0.6～4.2 s、全程 1.4～4.6 s（不思考時約 1 s 內出首 token，思考約 1000 token 時約 3～4 s）。
  仍在 5 s 內但**餘裕有限**：context 變長或思考變多時可能超標；這是保留 MEDIUM 推理的已知取捨，超標時先評估改 LOW／MINIMAL。
- **實機**（一鍵 demo 容器，2026-10-17）：首次診斷全程約 4.5 s、快取命中約 200 ms，回覆為繁體中文（2.5 flash 時約四分之三回英文；prompt 未指定語言，屬模型行為、非保證）。

**Demo 影片重錄**（`docs/20261018-demo-video`，merge `84feedd`，2026-10-17；為 2.0.0 release 準備）：

- **影片**：`docs/demo/flow-gatekeeper-demo.mp4`（23 秒、1440×900、30fps H.264）與海報依 README 劇本表重錄，對象為一鍵 demo 容器（`:8080`，正式 build），AI 為 `gemini-3.5-flash-lite`；
  README 下載連結改指 `releases/download/2.0.0/`，劇本表時間點改為實錄值。1.0.0 舊介面影片作廢、只留在 1.0.0 release。
- **錄影劇本** `apps/web/scripts/record-demo.cjs`：CDP `Page.startScreencast` 逐格取 JPEG，以 node 端收到時刻為時間戳（CDP metadata 時間戳與排程時鐘實測差 2～3 秒），
  ffmpeg concat 轉 30fps H.264（limited range，避免 QuickTime 發灰）；Playwright 自帶 ffmpeg 只有 VP8，需另備含 libx264 的 ffmpeg。headless 與有頭模式的 recordVideo 都錄不到系統游標，
  劇本以 `addInitScript` 注入假游標（頁面 CSP `style-src self` 擋 `<style>`，樣式走 CSSOM、動畫走 Web Animations）。開錄前量 `press-02` 尖峰週期（容器內實測約 13.0～13.3 秒，非名目 12 秒）對齊時間軸。
  輸出 BT.709／limited range 並標記色彩；先在暫存目錄編碼完成才覆寫 `docs/demo/`（不用 .tmp＋rename：Windows 上目標被播放器開著時 rename 會失敗），覆寫失敗時保留暫存成品並印出路徑；逐格寫檔失敗或對齊失準皆在呼叫 LLM 前中止；Chromium 尋找與面板狀態對照抽成 `apps/web/scripts/lib/browser.cjs`，與截圖劇本共用。
  使用者裁決：輸出 mp4（ffmpeg 用下載解壓即用的可攜版，不安裝到系統）、注入假游標、對 demo 容器錄。

**第三輪審查 quick-fix**（`fix/20261018-review03-quickfix`，merge `09d5a7e`，2026-10-18；報告 `docs/20260927-research-review03.md` §6 Batch E；主要 commit：`7cd7a3f`（api）、`5e538bb`（relay／Gateway）、`d1384f6`（worker）、`b8d5bc0`（web）、`819391f`（coverage 門檻與報告目錄，TQ-15／TQ-20）、`3d45c3e`（契約 1.3.0 與文件回補）；合併門各輪修正另見該分支的 `git log --first-parent`；變更明細見 `CHANGELOG.md` `[2.1.0]`，backlog 見 ADR-002 §6.5.1 的 review03 列）：

- **做了什麼**：
  - api 日誌與 HTTP：P1（API-1）producer `Queue` 在建構時掛節流 `error` listener，Redis 認證失敗不再經 BullMQ `console.error` 把 `REDIS_PASSWORD` 明文寫進 stderr；
    共用 logger 以 `formatters.log` 對整個 log 物件任意深度剝 `command.args`（CT-13）；`PinoLoggerService` 收到 Error 時導到 `err` 鍵、剝掉 body-parser 錯誤的 `body`（API-11）；
    全域 `HttpExceptionFilter`（API-7／API-17）——body-parser 的 4xx 回固定英文 `{statusCode, message}`、記 warn 並依 `status:type` 節流，`HttpException` 維持 Nest 原行為，body-parser 其他 4xx 回該狀態碼的 reason phrase（charset／encoding 的 415 為 `Unsupported Media Type`、`request.aborted`／`request.size.invalid` 的 400 為 `Bad Request`），非 `HttpException` 的 5xx 除 500 回 `Internal server error` 外回標準 reason phrase，皆保留 error 日誌；停用 `X-Powered-By`，json／urlencoded 上限 16 kb。
  - relay 與 Gateway：送出 `completed` 後綁定保留 10 s（AR-5，`failed` 不加寬限）；ai-stream subscriber 加掛 `close`／`reconnecting`，整段斷線只記一則 warn（AR-6）；
    兩支 relay 的 Redis 連線關閉各限 3 s、逾時 best-effort `disconnect()`（API-12）；每連線入站 token bucket 穩態 20 則／秒、容量 40，超速計違規；`WebSocketServer` 設 `autoPong: false`，client 送來的協定層 ping frame 不再自動回 pong（原本繞過 token bucket、違規計數與背壓，實測 2 s 把送出緩衝推到高水位 72 倍）；應用層 pong 不受背壓略過、超過高水位照回（API-13，使用者裁決 13）；
    未授權子上限改為 `max(1, min(MAX − 1, max(10, floor(MAX × 0.2))))`（API-14）；Gateway 註解漂移（API-15）。
  - worker：`ai/done`／`ai/error`（含 `no_context`）經 `publishTerminalEvent` await 送出才結束 job，失敗只記 warn、不改 job 結果，`ai/token` 維持 fire-and-forget（AR-5／WK-14）；
    快取命中改為 `insertTrigger` → `updateProgress(100)` → `ai/done`，與 LLM 路徑一致（AR-A12）；`no_context` 終態記 warn 不帶 stack（WK-19）；
    關閉加重入保護與總時限，Gemini SDK 明確傳 `retryOptions.attempts: 1`（WK-21）。
  - web：收到 `completed` 後 2 s（單調時鐘 `performance.now()`）無 `ai/done` 即轉「結果未送達」失敗、串流標題為「原始串流」，只對這種失敗允許同 jobId 遲到的 `ai/done` 救回完成——上限為後端完成後約 10 s 內（relay 綁定寬限）且中間沒有重連（AR-6）；reducer 以 `seq <= lastSeq` 判新一次執行（AR-S8）；
    WS 連上即送第一次 ping（WEB-16）；`lastActivityAt` 改 plain Map、串流捲到底每幀至多一次，且只有捲到比程式上次捲動的位置更上方才算使用者上捲、回到底部即恢復跟隨（WEB-17，**部分修復**：`jobs` 仍逐 token 寫入 reactive、partial-json 每則 token 重新解析，依使用者裁決 12 接受、留在 backlog——Gemini 每秒約 10–20 則 token、代價小，改成每幀合併會動到 reducer 主路徑與它和 2 s 救回、`ai/done` 的順序；backlog 見 ADR-002 §6.5.1）；web 直接依賴 `zod`、`src/zod-config.ts`（`jitless`）作為 `main.ts` 第一個 import（WEB-13）；
    tailwind content 排除測試檔、postcss 以絕對路徑指向設定（WEB-15／TQ-23）。
  - 測試：三支 `main.test` 改檔頂 import（TQ-14）、liveness 斷言精確次數（TQ-16）、兩支重試語意測試（TQ-17）；coverage 輸出目錄可用 `COVERAGE_DIR` 覆寫，Stryker 報告目錄可用 `MUTATION_REPORT_DIR` 覆寫（TQ-15；Stryker 的 sandbox 每次以 mkdtemp 獨立建立，並行時只有報告會互相覆寫）；
    門檻改為隔離實測 −3：全域 lines 89／branches 85（合併門第 2 輪修正後於 HEAD 隔離實測 lines 92.33、branches 88.40，137 檔 1988 支；job-status-relay 與 shared logging 因重構重量下修 branches 下限，見 `vitest.config.ts`），十個核心檔以 glob 設逐檔下限（TQ-20，數值見 `vitest.config.ts`）。
  - WEB-4 補強與 WEB-22 已由 013 解決，不改碼（ADR-002 §6.5 WEB-4 列）。
- **使用者裁決（2026-10-18）**：
  1. 2 s 未送達收尾的文案為「診斷已在後端完成，但結果未送達畫面，請重試」，沿用重試鈕；只有此種失敗可被遲到的 `ai/done` 救回。
  2. 覆蓋率門檻＝實測 −3（全域與十個核心檔），取整數往下（報告原建議 78／73）。
  3. WS open 時立即送第一次 ping，再起 interval。
  4. 快取命中路徑改「先寫 trigger → `updateProgress(100)` → await `ai/done`」。
  5. 關閉總時限 api 12 s、worker `AI_TIMEOUT_MS`＋10 s（預設 40 s；交叉審查後由固定 40 s 改為隨 `AI_TIMEOUT_MS` 推導），逾時 warn 後 `exit(0)`；第二次訊號立即 `exit(0)`（第 2 輪起依裁決 11 排除 1 秒內的同名重送）。
  6. HTTP 錯誤回應維持 `{statusCode, message}` 形狀、固定英文 message、不回顯輸入、body 不進日誌；停用 `X-Powered-By`；body 上限 16 kb。
  7. web 加 `zod` 直接依賴（與 contracts 同 `^4.6.5`）並以 `jitless` 設定檔作為第一個 import。
  8. Gemini SDK 不自行重試（重試交給 BullMQ）。
  9. 範圍外納入 API-15、API-14、WEB-17、TQ-23；relay 10 s 寬限只用在 `completed`，失敗終態的跨連線順序依實務成立、接受不加寬限（ADR-002 §6.5.1）。
  10. 契約升 **1.3.0**（minor），`asyncapi.yaml` 描述改為現況；review03 roadmap 的契約版號各順延一號（見下方「roadmap 版號順延」）。
  11. （合併門第 2 輪）api 與 worker 收到第一次訊號後，1 秒內（< 1000 ms）再收到同名訊號就忽略並記 info；第 1000 ms 起的同名訊號、或任何不同名的訊號立即 `exit(0)`，exit 至多一次。起因：POSIX dev 的 watch 工具會把一次 Ctrl+C 送成兩次 SIGINT。
  12. （合併門第 2 輪）WEB-17 剩下的部分——`jobs` 逐 token 寫 reactive、partial-json 每則 token 重新解析——接受，留在 backlog（ADR-002 §6.5.1）。
  13. （合併門第 2 輪）送出緩衝超過高水位時應用層 pong 照回，放大只靠入站 token bucket 擋；協定層 ping frame 改為不自動回應（`autoPong: false`）。屬 wire 行為變更，因 1.3.0 尚未發布，直接併入 1.3.0、不再升版。
  14. （release，推翻紀錄：原規劃 2.0.1）產品版號定為 **2.1.0**：本批含對外可見的相容性變更（HTTP 400 形狀、body 上限、WS 入站限速、日誌形狀）且契約升 1.3.0，依 1.1.0 前例升 minor，避免被當成可直接升級的 patch；發版前先以 GitHub Actions（ubuntu）手動跑一次 CI，補「覆蓋率門檻只在 Windows 量過」的證據。執行結果：run `39136629429`（`develop` `09d5a7e`，ubuntu、Node 22）因 `ThemeToggle.test.ts` 測試間洩漏主題偏好而紅燈——本機 Node 26 的實驗性 `localStorage` 遮蔽 happy-dom、寫入無效，所以本機看不出來；同一次量得 Linux 覆蓋率 lines 92.35％／branches 88.4％，與 Windows 一致。修正後於打 tag 前在 `develop` 重跑。
  15. （release）第三輪審查仍未修／部分修的 P2（AR-4、AR-S7、WK-13、WK-4 補強、AR-5 根治、DOC-18／TQ-19／INF-14、CT-14、CT-15、TQ-18、WEB-24，以及 §3.9 文件類）全部帶著發布，逐條寫進 `CHANGELOG.md` `[2.1.0]` 相容性注意（依本次新增的 release 流程第 1 步「未修 P1／P2 逐條確認」）；GitHub Release 頁面以精簡版列出部署者看得到影響的項目並連到 CHANGELOG。
  16. （release）發布日期沿用 2026-10-18，即使實際打 tag 時已跨午夜（同 2.0.0 前例）。
- **行為變更（對外可見）**：
  - HTTP：壞 JSON 由 `400 {message: <解析錯誤原文>, error: "Bad Request", statusCode}` 改為 `400 {statusCode, message: "Invalid JSON body"}`（不再回顯本文片段、少 `error` 欄位）；body > 16 kb 回 `413 {statusCode, message: "Payload too large"}`（原上限 100 kb、message 為 body-parser 原文）；body-parser 其他 4xx 改回 reason phrase（charset／encoding 的 415 由 `unsupported charset "X"` 等原文改為 `Unsupported Media Type`，`request.aborted`／`request.size.invalid` 的 400 為 `Bad Request`）；非 `HttpException` 的 5xx 除 500 外回標準 reason phrase；回應不帶 `X-Powered-By`。
    `POST /diagnoses` 由 controller／service 回的 201／400（契約不符）／404／409／415（Content-Type）／503 不變；web 的錯誤文案只採用含中文的後端 message，畫面不變。
  - WS：入站每連線 20 則／秒（容量 40），超速每則計一次違規，累計 10 次以 `1008` 關閉——web 前端穩態遠低於 1 則／秒，只影響自寫腳本；client 送的協定層 ping frame 不回應（`autoPong: false`），應用層 pong 在送出緩衝超過 `WS_SEND_HIGH_WATER_BYTES` 時照回。Zod schema 與訊息結構不變，契約版本因 wire 行為改變升 1.3.0（見下方「契約 1.3.0」）。
  - 時序：`ai/done`／`ai/error` 從 worker 送出一定早於 BullMQ 的 `completed`／`failed`；`completed` 後綁定保留 10 s，寬限內同 jobId 重送仍回 409。
  - 關閉：api 12 s、worker `AI_TIMEOUT_MS`＋10 s 內必定自行 `exit(0)`；compose `stop_grace_period`（api 15s、worker 45s）不變，調高 `AI_TIMEOUT_MS` 時 worker 的 grace MUST 同步調為 `AI_TIMEOUT_MS`＋15 s。
- **契約 1.3.0**（使用者 2026-10-18 裁決，向後相容的 minor）：`asyncapi.yaml` 的 `info.version` 當時升為 **1.3.0**（**已變更**：現行 `info.version` 為 **1.4.0**，見 §15.7 012-lite 與 `CHANGELOG.md`「asyncapi 契約版本」）。schema 沒有改動，變的是 wire 行為與描述——
  `machine/subscribe`／`ping` 描述每連線入站限速（20 則／秒、容量 40，超速計違規，達 `WS_MAX_VIOLATIONS` 以 1008 關閉）；`ping`／`pong` 描述 client 送的協定層 ping frame 不回應、應用層 pong 不受背壓影響（裁決 13 併入 1.3.0）；
  `ai/*` 的 `attempt` 描述改為同一 attempt 內 `seq` 未遞增（`seq <= 上一個 seq`）即視為新一次執行；`POST /diagnoses` 新增 413、壞 JSON 400 的 body 改為固定形狀、body 上限 16 kb。明細見 `CHANGELOG.md`「asyncapi 契約版本」1.3.0。
- **roadmap 版號順延**：第三輪審查 roadmap（報告 §5.4：quick-fix → 012-lite → 010-lite → 011）原定 012-lite＝契約 1.3.0、010-lite＝1.4.0、011＝1.5.0；1.3.0 已由本 quick-fix 使用，三者各順延一號為 **012-lite＝1.4.0、010-lite＝1.5.0、011＝1.6.0**（報告本身凍結不改）。

**CI 恢復自動觸發與 flaky 測試**（`fix/20261021-ci-and-flaky`，merge 以 `git log --first-parent --merges` 為準，2026-10-21；自 `develop` `27bc587`；變更明細見 `CHANGELOG.md` `[Unreleased]`）：

- **做了什麼**：
  - CI 觸發（第三輪報告 DOC-18／TQ-19）：`ci.yml` 的 `on:` 由只有 `workflow_dispatch` 改為 `push`（`branches: ["**"]`，tag 不觸發）＋`workflow_dispatch`，不設 `pull_request`；`concurrency: cancel-in-progress` 照舊。
    只改文件的 push 不跑：GitHub 的 `paths-ignore` 不支援 `!` 例外，所以改用 `paths`——先 `**` 全收、再 `!docs/**`、`!**/*.md` 排除，最後加回測試會讀的三個檔：`README.md`（`apps/{api,worker}` 的 `readme-env-table.test.ts`、contracts 的 `docs-contract-version.test.ts`）、`CHANGELOG.md` 與本指南（`docs-contract-version.test.ts`）。新增讀取 Markdown 或 `docs/` 檔案的測試時 MUST 把該檔加回 `ci.yml` 的清單，否則改壞那份文件時 CI 不會跑。
    tag 不觸發的理由：release 的 `git push origin main --follow-tags` 中 `main` 那次已經會跑，tag 再跑一次只是重複。`nightly-mutation.yml` 只改檔頭註解，排程不變。
  - 不穩定測試：`apps/web/src/shared/components/TopBar.test.ts`「Escape 收回：攔截按鍵（defaultPrevented）…」在 2026-10-19 nightly mutation（run `39330345679`）的 Stryker dry run 失敗（`expected false to be true`），同一 commit 在 10-18、10-20 都通過。
    根因：Vue runtime-dom 的事件 invoker 會略過「事件時間戳 ≤ 該監聽器掛上時間」的事件（防止傳遞途中才掛上的 handler 處理同一事件），時間戳由路徑上第一個 Vue invoker 以 `Date.now()` 記下，精度只到毫秒。覆蓋外框（`@keydown.esc`）與輸入框（`@keydown.enter`）在點圖示鈕展開時才掛載；keydown 若在掛載的同一毫秒內從輸入框送出，輸入框的 invoker 先記下時間戳，冒泡到外框時被判成「掛上前的事件」略過，`preventDefault` 沒有執行。機器越快越容易落在同一毫秒；固定 `Date` 後可百分之百重現同一則錯誤訊息。
    真實按鍵不可能與掛載同一毫秒，所以是測試問題，元件不改。修法：該 describe 以 `vi.useFakeTimers({ toFake: ["Date"] })` 固定時鐘（計時器與 microtask 照常），`openByClick` 展開後以 `vi.advanceTimersByTime(1)` 明確推進 1 ms；漏推進時改為穩定失敗，不再偶發。同組「輸入法組字中的 Escape 不收回」原本可能因同一原因空過，現在確實走到元件的組字判斷。
    掃過 web 其他元件：巢狀的同型別鍵盤／focusout 監聽只在 TopBar 這一處。
  - 文件回補：ADR-002 §3 第 9 列、§6.5.1 infra Low 列與 §7 末段；本指南 §6.10 現況註記、上方「Batch C／D」的 CI 條、§15.5 roadmap 註記（改為第三輪的 quick-fix → 012-lite → 010-lite（縮小）→ 011，並指向「roadmap 版號順延」）；README「一鍵全檢」的 CI 敘述；`CHANGELOG.md` `[Unreleased]`。第三輪報告凍結不改。
- **驗證**：`TopBar.test.ts` 單檔在本機 Node 26 與 Node 22.23.3（CI 版本）各連跑 10 次（各 5 次加 `--sequence.shuffle`）全數通過（45／45）；拿掉 1 ms 推進則「Escape 收回」穩定失敗、訊息與 CI 相同；`stryker run --dryRunOnly`（與 nightly 相同設定，只跑 initial test run）526 支通過。
- **使用者裁決（2026-10-21）**：
  1. （推翻紀錄）CI 恢復 **push** 自動觸發，保留 `workflow_dispatch`、**不加** `pull_request`。原提案為第三輪報告附錄 C 的 (a)「恢復 `pull_request`（加 `paths-ignore`）、不恢復 push」；使用者問「為何不建議恢復 push」後改為 push。
     理由（Claude 回答使用者提問「為何不建議恢復 push」時提出，使用者採納）：本 repo 從未開過 PR，合併一律本機 `--no-ff` 後 push `develop`，只恢復 `pull_request` 等於 CI 永不自動跑；當初關閉的理由「私有 repo 期間節省 Actions 分鐘」（`6417069`）在 repo 公開後已不成立；push 自動跑一次約 2 分鐘（2026-10-18 實測），公開 repo 不計費，連續 push 由 concurrency 取消舊 run。不加 `pull_request` 是因為同 repo 分支的 PR 會讓同一個 commit 跑兩次。
- **仍未處理**（不在本分支範圍）：第三輪報告 Batch F 第 6 點其餘的 INF-14（nightly 不論 `develop` 有無變更每日照跑；180 分 timeout 為私有 repo 2 vCPU 時的推估值，公開 repo 4 vCPU 下 2026-10-15～20 成功的 run 實測 7 分 08 秒～10 分 22 秒）、INF-15（重跑 mutation、更新基準），以及 §3.8 DOC-18 條目的 `compose config -q`、e2e 進 CI 的方式；ADR-002 §6.5.1 infra Low 列的 INF-8 餘項同樣未處理。

**零值計數中性色**（`fix/20261022-ui-zero-count-neutral`，merge 以 `git log --first-parent --merges` 為準，2026-10-22；自 `develop` `eb60786`；變更明細見 `CHANGELOG.md` `[Unreleased]`）：

- **做了什麼**：`FleetHealth.vue` 的四類計數（rail 面板與手機 `compact` 摘要條共用同一組 segment）在計數為 0 時，數字由狀態色（`text-ok-fg`／`text-warn-fg`／`text-crit-fg`，停滯 `text-ink`）改為中性 `text-ink-3`，非 0 維持原色；比例條與摘要條的可讀名稱（`barLabel`／`toggleLabel`）不變。`apps/web/DESIGN.md` FleetHealth 段補上零值規則。
- **依據**：013 critique 快照 `apps/web/.impeccable/critique/2026-10-17T05-27-46Z__src-app-vue.md` 第 29 行（Aesthetic and Minimalist Design：「零值計數仍染狀態色」）、第 77 行（Minor Observations：「零值計數用 ink-3」）與色弱者 persona（「『嚴重 0』染紅無意義」）；即下方「013 UI 全面改版」T073 待辦清單的「零值計數改中性色」。
- **取捨**：狀態圓點**保留**狀態色——它是圖例鍵，對應卡片狀態色與比例條各段，一起中性化會讓四類只剩文字標籤可辨，而 critique 只點名計數文字。比例條**不動**——0 佔比的段寬度本來就是 0、不會出現。ink-3 對玻璃的對比為淺色 6.61（rail，玻璃疊 rim）～6.90（摘要條，玻璃疊 bench）、深色 5.77（摘要條落在桌面格線上的像素為 5.55），皆依 `theme.css` 檔頭量測表，仍 ≥ 4.5:1。
- **驗證**：`FleetHealth.test.ts` 新增 rail 與 compact 的零值／非零值 class 斷言、計數由 0 變非 0 恢復狀態色、圓點仍為 `bg-ok/warn/crit/stale`；web 全套 vitest（69 檔、1378 測試）、`typecheck`、`lint` 通過。
- **README 截圖**：`docs/screenshots/fleet-health.png` 等含機群健康面板的 README 截圖拍於本分支之前，畫面中的零值計數仍是狀態色；依「二進位資產只留最終版」本分支不重拍，於下次 release 重拍截圖時更新（`apps/web/scripts/screenshots.cjs --readme`）。

**失敗訊息英文後援改繁中**（`fix/20261022-ui-humanize-error-zh`，merge 以 `git log --first-parent --merges` 為準，2026-10-22；自 `fix/20261022-ui-zero-count-neutral` 尖端開出、併回 develop 時以 develop 為準；變更明細見 `CHANGELOG.md` `[Unreleased]`）：

- **做了什麼**：`copilot-reducer.ts` 的 `humanizeError` 末段後援由「短原文（< 120 字、單行）照顯」改為「短原文含漢字才照顯，其餘一律回通用句 `GENERIC_DIAGNOSIS_ERROR`（「診斷失敗，請重試。」）」；新增 `humanizeFailure(raw, code)` 回 `{ error, errorDetail? }`——主訊息改顯通用句、而原文是短的單行非中文句時，`errorDetail` 帶原文（trim 後）。reducer 的三條失敗路徑（`ai/error`、`job/status: failed`、`lookup/result` failed）改用它，失敗態型別多一個 optional `errorDetail`（web 內部呈現狀態，非通訊契約）。`CopilotDrawer.vue` 失敗態在錯誤框下方加「技術細節」展開鈕（12px `ink-3`、`ChevronDown`、`aria-expanded`／`aria-controls`，預設收合、換態或換任務時收回），展開後原文以 mono 12px 放在內凹區塊（`bg-bench border-edge`）。`apps/web/DESIGN.md`（Disclosure 變體、Mono 用途、英文例外清單）與 `apps/web/PRODUCT.md`（失敗態敘述、英文例外清單）同步；ADR-003 D12、代理裁決第 18 條與第 56 條（影響範圍與理由兩處）的「< 120 字英文原文會照顯」加註已變更。
- **依據**：013 critique 快照 `apps/web/.impeccable/critique/2026-10-17T05-27-46Z__src-app-vue.md` 第 30 行（Error Recovery 3 分：「< 120 字原文後援可能是英文」）與第 77 行（Minor Observations：「`humanizeError` < 120 字後援可能英文」）；即下方「013 UI 全面改版」T073 待辦清單的同名項。PRODUCT.md「UI 文案全部為繁體中文」。
- **取捨**：
  - **原文不丟、收進技術細節**：只改成通用句會讓「沒被分類的錯誤」在畫面上完全無從排錯（例如新的供應商錯誤句），demo 評估者也得去翻 worker 日誌；收合的小字不搶主訊息，預設不展開，也不進 live region 公告（公告只念主訊息）。
  - **只收本分支以前就會上畫面的那段原文**（< 120 字、單行）：長堆疊與多行 JSON 維持不上畫面（FR-007），細節範圍與舊行為一致，不新增外露面。已知分類（含 012 的 `persist_failed`、多次中斷兩條）命中時只顯固定句、不帶技術細節，固定句與判斷順序不變（`specs/012-stream-resilience/contracts/ui-copy.contract.md` §1 的排序規則照舊，契約檔不需改）。
  - **含漢字照顯**：目前實際走這條的正式訊息是 worker 空脈絡短路的 `no_context`（`apps/worker/src/processor.ts` `NO_CONTEXT_MESSAGE`「此機台近期沒有遙測、異常事件或維修紀錄，無資料可供診斷（未呼叫 AI）」），本來就是給人看的句子，改成通用句反而丟資訊；判斷用 `\p{Script=Han}`，含日文漢字也算，日韓文錯誤在本專案不會出現。
  - **用按鈕而非 `<details>`**：sheet 焦點陷阱的 `FOCUSABLE_SELECTOR` 不含 `summary`，Tab 循環會跳過它；按鈕寫法與原始串流的展開鈕一致。
  - **store 自己組的 POST 失敗句不動**：`failureMessage` 回的都是 web／api 端的中文固定句，不經 `humanizeError`。
- **驗證**：`copilot-reducer.test.ts` 改寫「未知短訊息」案例（英文短句 → 通用句），新增中文短句照顯、含中文的長句／多行 → 通用句，以及 `humanizeFailure` 的英文短句帶 `errorDetail`、已知分類（含 012 兩條）不帶、中文與恰為通用句的原文不重複帶（含 worker `no_context` 的實際訊息）、長／多行／空不帶、reducer 三條失敗路徑都帶；`CopilotDrawer.test.ts` 新增「技術細節」預設收合、展開後顯示原文（mono、內凹）、公告只念通用句、重試後消失、再失敗回到收合，以及經 store／reducer 實跑的已分類錯誤與中文短句都不顯示；web 全套 vitest（69 檔、1388 測試）、`typecheck`、`lint` 通過。

**分頁標題與 favicon 告警**（`fix/20261022-ui-tab-title-alert`，merge 以 `git log --first-parent --merges` 為準，2026-10-22；自 `fix/20261022-ui-humanize-error-zh` 尖端開出、併回 develop 時以 develop 為準；變更明細見 `CHANGELOG.md` `[Unreleased]`）：

- **做了什麼**：新增 `apps/web/src/shared/composables/useDocumentAlert.ts`——純函式 `documentAlertOf({ critical, connection, everConnected })` 決定分頁標題與 favicon 版本，`faviconSvg(kind, colors)`／`faviconDataUrl` 組出 favicon 的 SVG data URL（`data:image/svg+xml;charset=utf-8,`＋`encodeURIComponent` 編碼），`readFaviconColors()` 以 `getComputedStyle(<html>)` 讀目前主題的 `--c-surface`／`--c-ink`／`--c-ink-3`／`--c-accent`／`--c-crit`／`--c-stale`；`useDocumentAlert(getter)` 只 watch 衍生出的字串、值變了才寫 `document.title` 與自建 `<link rel="icon">` 的 `href`，以 `MutationObserver` 看 `<html data-theme>`、主題換了就重組 favicon，scope 結束時還原標題、移除自建的 link、disconnect。`App.vue` 以 `store.fleetHealth.critical`、`store.connectionStatus`、`store.everConnected` 接線。三態：離線（與 `bannerOf` 逐態對應：`reconnecting`，或曾連上後 `disconnected`）→「○ 重新連線中 · flow-gatekeeper」／「○ 已斷線 · flow-gatekeeper」＋離線版 favicon；嚴重台數 > 0 →「● 嚴重 N · flow-gatekeeper」＋嚴重版；其餘 →「flow-gatekeeper」＋基礎版。實務上斷線時是「重新連線中」（`useHighFrequencyWs` 退避重連），`disconnected` 只在即時通道被卸載（`close()`）時出現。之前 repo 沒有 favicon（瀏覽器自行去要的 `/favicon.ico` 只拿到 SPA fallback 的 `index.html`，分頁只有預設圖示）；`index.html` 不放 favicon link（由 composable 自建，放一個沒有 href 的 link 沒有作用）。`apps/web/DESIGN.md`（Components「分頁標題與 favicon」、One Source Rule 註明 favicon 不例外）與 `apps/web/PRODUCT.md`（Operating Context「周邊注意力訊號」）同步；README §4 加一句。
- **依據**：013 critique 快照 `apps/web/.impeccable/critique/2026-10-17T05-27-46Z__src-app-vue.md` 第 66 行（[P2] 沒有周邊注意力訊號：「`document.title`／favicon 不隨嚴重台數變」，Fix「title 前綴『● 嚴重 1 · flow-gatekeeper』、favicon 狀態色點」）與值夜班操作員 persona（「無分頁告警」）；即下方「013 UI 全面改版」T073 待辦清單的同名項。PRODUCT.md 原則 2「狀態永遠誠實」。
- **取捨**：
  - **警告不上分頁**：critique 只點名嚴重；mock 會週期性出警告尖峰，分頁標題跟著跳會讓人對分頁訊號麻痺，等到真的嚴重時反而不看。分頁訊號留給「需要現在回來看」的狀況。
  - **離線要標、而且蓋過嚴重**：斷線時時鐘照走（`staleClock` 斷線不凍結），10 秒後機台全數轉停滯、嚴重數歸 0，只看嚴重的話分頁會退回「flow-gatekeeper」、讀成一切正常，違反「狀態永遠誠實」。判定與主區橫幅 `bannerOf` 逐態對應（`reconnecting` 一律標，不論是否曾連上；`disconnected` 只在曾連上時標），優先序同向（斷線 ＞ 其他）；字沿用連線 chip 的「重新連線中」「已斷線」。第一次嘗試結果出來前（`disconnected` 且從未連上）不標，與橫幅的中性「連線中…」一致，免得每次開頁先閃一個離線標題。未授權時 api 逾時後以 1008 關閉、前端退避重連，標題會在基礎與「○ 重新連線中」之間切換，與橫幅的連線段一致；未授權那一段（connected＋authError 的「未授權」橫幅）標題維持基礎，不另設未授權標題。
  - **「●」「○」用 Unicode 幾何字元、不用 emoji**：「⚠」等字元在部分平台會被畫成彩色 emoji、寬度不一；實心／空心圓與 favicon 的實心紅點／空心灰圈對應。
  - **favicon 在執行期讀 token 組 data URL、不存靜態 SVG 檔**（合併門第 1 輪 M2 改）：第一版用三個靜態 SVG 檔、理由寫「data URL 得把 hex 寫進 TS」——這句不成立，data URL 的顏色可以在執行期從 CSS 變數讀，TS 原始碼不必出現任何色值（`useDocumentAlert.test.ts` 以 regex 斷言原始碼沒有 hex）；反而是靜態檔把 hex 寫死在 `public/`，與憲章第 II 條「色值 MUST 只存在 `apps/web/src/styles/theme.css`」、PRODUCT.md「Token 紀律」、DESIGN.md Don't 第一條矛盾。現在 favicon 隨 app 主題走，框與底的對比由 token 本身保證；讀不到 token（測試環境、theme.css 尚未套用）時不動 favicon、只改標題，不丟例外。CSP：`apps/web/nginx.conf` 三處 CSP 本來就是 `img-src 'self' data:`，不需改。**代理裁決**：不開憲章例外，改執行期讀 token；替代方案 (a) 走 `/speckit-constitution` 放寬「靜態資產可寫死 theme.css 既有 token 值」、保留靜態 SVG，待使用者覆核。
  - **不另起 1 Hz 計時器**：critique 的 Fix 寫「1 Hz tick 更新」，實作改為 watch 衍生值——`fleetHealth` 本來就隨批次與 1 Hz `staleNow` 重算，字串沒變不寫 DOM，比固定每秒寫一次少寫，也不碰硬規則 1（不新增逐筆寫入的 reactive state）。暫停時沿用暫停那一刻的計數，與機群健康同一個凍結快照。
  - **不閃爍、不設 live region**：標題只在狀態變化時換一次，沒有輪播或閃動，與 `prefers-reduced-motion` 無關；畫面上的機群健康與連線 chip 已有可讀名稱，分頁標題不再額外朗讀。
- **驗證**：`useDocumentAlert.test.ts` 新增 `documentAlertOf` 五種情況（正常、嚴重 N、重新連線中／曾連上後已斷線蓋過嚴重、從未連上但重新連線中也標離線、第一次嘗試結果出來前不標）、`faviconSvg` 三版（基礎無狀態點、嚴重版 crit 實心點、離線版 stale 空心圈）、data URL 編碼（不留原始 `#`、`<`、`"`、空白，可解回原文）、composable 原始碼無色值字面（hex、`rgb()`／`rgba()`、`hsl()`／`hsla()`）、theme.css 淺深兩區塊對每個 favicon token 都有 `--c-<name>: R G B;`、`readFaviconColors` 的三元組轉換、缺值與格式不符（兩元、非數字、四元、`rgb()`、超過三位數）回 null、嚴重數變化 → 標題與 favicon 跟著換、回 0 還原、斷線與重連、切換 `data-theme` → favicon 改用深色 token、衍生值不變時不重寫 DOM、讀不到 token 時不建 link 只改標題、沒有 link 時自建並在 scope 結束時移除（`MutationObserver` 只 disconnect 一次，之後切主題也不再寫）、既有 link 還原原 href；`App.test.ts` 新增接線測試（批次帶入嚴重機台 → 嚴重標題與 crit 點、`reconnecting` → 離線標題與 stale 圈、unmount 還原並移除 link）；web 全套 vitest（70 檔、1415 測試）、`typecheck`、`lint` 通過，`vite build` 通過（`dist/index.html` 不含 favicon link、產物無 favicon 圖檔）。

**處理步驟小標**（`fix/20261022-ui-steps-heading`，merge 以 `git log --first-parent --merges` 為準，2026-10-22；自 `fix/20261022-ui-tab-title-alert` 尖端開出、併回 develop 時以 develop 為準；變更明細見 `CHANGELOG.md` `[Unreleased]`）：

- **做了什麼**：`CopilotDrawer.vue` 進行中區塊最後的步驟清單（`jobSteps(progress)`）包進一個 `border-t border-edge pt-3` 的區塊（`data-testid="copilot-steps"`），開頭加 `<h3>` 小標「處理步驟」（`mb-2 text-sm font-semibold text-ink-2`，與 `DiagnosisResultView`／`ResultSkeleton` 的區段標頭同一組 class）；`<ol>` 的可讀名稱由 `aria-label="診斷處理步驟"` 改為 `aria-labelledby` 指向小標（`useId`），讀屏念「處理步驟 清單 N 項」。推擠式側欄與 bottom sheet 共用同一段 markup，兩種版面相同。`apps/web/DESIGN.md`（Cards / Containers 新增「處理步驟」一條）與 `apps/web/PRODUCT.md`（Copilot 面板進行中敘述）同步。
- **依據**：013 critique 快照 `apps/web/.impeccable/critique/2026-10-17T05-27-46Z__src-app-vue.md` 第 77 行（Minor Observations：「進行中步驟清單緊接『原始串流』鈕下方像其內容（加『處理步驟』小標）」）；即下方「013 UI 全面改版」T073 待辦清單的同名項。
- **取捨**：
  - **分隔線沿用原始串流展開區的規則、不新增 token**：`StreamDisclosure` 本身就是 `border-t border-edge pt-3` 開頭的一段；步驟區塊用同一條規則，兩段成為並列的同級區段，清單不再像是「原始串流」鈕底下的內容。只加小標不加分隔線的話，小標與展開鈕同字級同色，仍可能被讀成展開內容的第一行。
  - **小標比照結果區段標頭（14px/600 `ink-2`）、不用 12px 標籤**：與上方骨架的「摘要」「建議動作」與「原始串流」鈕同一層級；DESIGN.md Don't 禁止 uppercase eyebrow／kicker，不另做小一階的標籤。
  - **用 `div` 不用 `section`**：帶名稱的 `section` 會成為 region 地標，面板裡多一個地標只增加讀屏的地標清單雜訊；可讀名稱已經由 `ol` 的 `aria-labelledby` 提供。
  - **進度列下的「目前步驟」摘要不動、不加小標**：那行是 12px「目前步驟 · 佇列 · 嘗試」，骨架填滿後清單被擠到捲動區下方時仍看得到目前步驟（critique 第二輪 Minor）；它是摘要、不是第二份清單。進度說明行的高度例外（代理裁決第 54 條）不受影響。
- **驗證**：`CopilotDrawer.test.ts` 新增推擠式側欄與 bottom sheet 兩種版面下：進行中有唯一的「處理步驟」小標、`ol[aria-labelledby]` 對上小標 id 且有步驟、區塊帶 `border-t border-edge`、不在原始串流展開區之內且位在其後；閒置、已完成、失敗三態不渲染小標與步驟區塊；既有「步驟標籤全中文」測試改由 `copilot-steps` 區塊取清單。web 全套 vitest（70 檔、1420 測試）、`typecheck`、`lint` 通過。
- **README 截圖**：`docs/screenshots/copilot-streaming.png` 拍於本分支之前，畫面中的步驟清單仍無小標、無分隔線；依「二進位資產只留最終版」本分支不重拍，於下次 release 重拍截圖時更新（`apps/web/scripts/screenshots.cjs --readme`）。README §9 的進行中區塊文字已改為現況（進度列下為目前步驟與任務 meta，最下方是帶小標的處理步驟清單）。

**ADR-003 覆核與憲章 1.6.1**（`docs/20261022-adr003-review`，自 `develop` `5732795`；merge 以 `git log --first-parent --merges` 為準，2026-10-22；變更明細見 `CHANGELOG.md` `[Unreleased]`）：

- **做了什麼**：使用者回來後逐題覆核離席期間的代理裁決——ADR-003 §7 第 1 條（BullMQ 15／5／2＋keepalive 10 s）、第 17 條（`previousSocketId`）、第 63 條（斷線凍結 watchdog）與 §7.1 全部待覆核點（owner 核對、終態×進行中 503、D12 兩點、合併門第 1 輪實作補 (a)～(f)、第 2 輪實作補、D8／D10 修法）皆維持／接受，各條下加「覆核」行、檔頭狀態列改寫；第 9 條（憲章 Principle III 補列 GET）裁決現在做：`/speckit-constitution` PATCH 1.6.0 → 1.6.1，「三端契約」的 HTTP 範圍由 `POST /diagnoses` 延伸為診斷 HTTP 端點（含 `GET /diagnoses/:jobId` 的 query／成功 response），契約變化記 CHANGELOG 的義務同樣涵蓋 GET。
- **未覆核**：ADR-003 §7 其餘條（2～8、10～16、18～62）與指南 §15.6「分頁標題與 favicon 告警」的 UI-3（favicon 不開憲章例外）仍標待覆核；T081 瀏覽器手動演練待使用者驗收。

**相依套件資安修補**（`fix/20261023-deps-security`，自 `develop` `f7a7396`；merge 以 `git log --first-parent --merges` 為準，2026-10-23；變更明細見 `CHANGELOG.md` `[Unreleased]` 的 Security）：

- **做了什麼**：`pnpm audit` 由 critical 1／high 3／moderate 10／low 1 降為 0（braces 公告 GHSA-vfj7-8cjw-p6xm 已撤銷，registry 更新前曾列為 high 1，見下）。直接依賴：`apps/web` 的 `vite` `^7.3.7`、root 與六個子專案（七份 `package.json`）的 `vitest` `^4.1.12` 與 root `@vitest/coverage-v8` `4.1.12`（同主版號 patch）。傳遞依賴以 root `pnpm.overrides` 設下限（與既有 postcss／nanoid 同法）：`proxy-addr@<2.0.8`（經 express，執行期）、`source-map-js@<1.2.2`（經 `@vitest/coverage-v8`，以及經 postcss 與 `@vue/compiler-*` 進 `vite build`）、`qs@<6.16.0`、`postcss-selector-parser@<7.1.6`、`fast-copy@>=4.0.0 <4.1.0`（經 `packages/shared` 的 devDependency `pino-pretty`，只用於 dev 的 pretty log，prod 映像以 `pnpm deploy --prod` 建置、不含它；選擇器只比對 4.0.x，將來若有套件用 fast-copy 3.x 不會被強制跨主版號）。三份 Dockerfile 的 node 基底由 `node:22.23.3-alpine` 改釘 `node:22.23.4-alpine@sha256:fe4f6d74…`（Docker Hub index digest，與 `docker buildx imagetools inspect` 一致）；redis／mongo 不動（主版號升級另案）。
- **取捨**：
  - **用 overrides、不等上游**：qs 被 stryker 的 typed-rest-client 2.3.1 釘死在 `6.15.1`、postcss-selector-parser 被 tailwind 3 限在 6.x，只能 override；proxy-addr（express `^2.0.7`）、source-map-js（magicast `^1.2.1`）、fast-copy（pino-pretty `^4.0.0`）的修正版都在宣告範圍內，重新解析本來就會拿到；仍設 override 是為了防止 lockfile 被還原或合併時退回有弱點的版本。可移除條件：上游的宣告下限已涵蓋修正版（例如 express 改宣告 `^2.0.8`）、或該路徑的套件已不在依賴樹中時，逐條移除。
  - **postcss-selector-parser 跨主版號**：tailwindcss 3 宣告 `^6.1.2`，6.x 線沒有修正版（GHSA-rj75-hqrm-r3gf 只在 7.1.6 修），override 讓 tailwind 吃 7.x；同一條 override 也讓 tailwind 帶入的 postcss-nested 6.2.0（宣告 `postcss-selector-parser ^6.1.1`）改吃 7.x（postcss-nested 本身仍是 6.2.0），但 `apps/web/postcss.config.js` 只用 `tailwindcss` 與 `autoprefixer`、未用 `tailwindcss/nesting`，目前沒有實際影響。7.0.0 的破壞性變更只有「迭代中插入節點改為安全」。驗證：override 前後各跑一次 `vite build`，`apps/web/dist` 逐位元組相同；合併門第 1 輪審查另以同一份 tailwind 3.4.19 分別搭 6.1.4 與 7.1.6 編譯，涵蓋 `[&>li]`、`[&.foo.bar:hover]`、`group-[.is-active]`、`hover:before:`、`has-[.x]`、`@apply` 等變體，輸出逐位元組相同（6574 bytes）。移除條件：tailwind 升 4，或上游把 postcss-selector-parser 的宣告範圍放寬到 7.x 時移除。
  - **braces 公告已撤銷**：`braces` 3.0.3 的 GHSA-vfj7-8cjw-p6xm 已於 2026-10-23 撤銷（`withdrawn_at` 2026-10-23T12:53:02Z，summary 為「Withdrawn Advisory」；pnpm audit 顯示的 patched `<0.0.0` 是 npm「無修正版」的慣例，撤銷與否以 `withdrawn_at` 判斷）；`pnpm audit` 在 registry 更新前仍可能列出（high），非實際弱點。2026-10-23 稍後 registry 已同步，本機 `pnpm audit` 已為 0。路徑為 `@stoplight/spectral-cli` → fast-glob → micromatch，以及 tailwindcss 3.4.19 → chokidar 3.6.0／micromatch 4.0.8／fast-glob 3.3.3，用於建置與開發期（tailwind、contract:lint，含 `apps/web` 的 `vite build`、dev server 與 web Dockerfile 的 builder stage）。spectral-cli 保留（使用者先前裁決，不改 dlx）。
- **CI 加 prod audit 門檻**（合併門第 1 輪 L7，使用者裁決放進本分支；第 2 輪使用者裁決拆成獨立 job）：`ci.yml` 新增與 `check` 並行的 `audit` job（checkout → pnpm/action-setup → setup-node 讀 `.nvmrc` → `pnpm audit --prod --audit-level=high`；permissions `contents: read`、concurrency 與觸發沿用 workflow 層級設定，`timeout-minutes: 10`）。第 3 輪使用者裁決拿掉依賴安裝與 setup-node 的 `cache: pnpm`：pnpm audit 只讀 `pnpm-lock.yaml`，lockfile 能否安裝由並行的 check job 驗證；本機在沒有 `node_modules` 的 `git archive` 匯出目錄實跑 `pnpm audit --prod --audit-level=high` 為 0、exit 0，防止新的 prod 依賴把 critical／high 帶進正式環境。只看 prod 依賴、只擋 high 以上：dev-only 的公告（例如已撤銷但 registry 仍列出的 braces）不會擋；獨立 job 與 check 並行，紅燈時一眼看出是資安門檻而非測試失敗。既有 prod 依賴出新公告時也會紅燈；先升級或加 override，確定誤報（例如公告已撤銷但 registry 未更新）時用 `pnpm.auditConfig.ignoreGhsas` 並附理由與移除條件。**不加 `--ignore-registry-errors`**：registry 故障時寧可紅燈、用 workflow_dispatch 重跑，也不悄悄跳過檢查——跳過時 CI 綠燈卻沒做過 audit，看不出差別。本機 2026-10-23 實跑結果為 `No known vulnerabilities found`、exit 0。README「一鍵全檢」與 ADR-002 §6.5.1 的 INF-8 餘項同步。
- **驗證**（Node 22.23.4）：`pnpm check`（contract:lint、typecheck、lint、五套件＋e2e harness 單元測試 2551 支）、`pnpm test:coverage`（148 檔、2520 支，門檻通過）、`pnpm build`、`pnpm test:e2e`（6 檔、14 場景，映像以 `node:22.23.4-alpine` 重建）全數通過。lockfile 另有 `@jridgewell/sourcemap-codec` 1.5.5 → 1.6.0 的去重（升級 vite／vitest 時的連帶變動）。

**Node 26 與相依資安修補**（`fix/20261226-deps-security`，自 `develop` `8241c97`，2026-12-26；變更明細見 `CHANGELOG.md` `[Unreleased]`）：

- **做了什麼**：Node 22 → 26（`.nvmrc` 26.15.1、`engines >=26`、`@types/node ~26`、三份 Dockerfile 改 `node:26.15.1-alpine`）；Node 25 起官方映像不內附 corepack，Dockerfile 改先 `npm install -g corepack@0.37.0`。`mongodb` 6 → 7、`happy-dom` 20 → 21 修 critical／high，其餘以同主版號升級與 `pnpm.overrides` 修補；`mongo` 7.0.43 → 7.0.50、`redis` 7.4.11 → 7.4.12。pnpm 10.34.5 → 10.34.10（同主版號 patch；修 GHSA-288g-9q44-phgg（high，env 佔位符外洩祕密，10.x 影響 >=10.7.0 <10.34.10）與內含 `cross-spawn` 的 Windows 指令注入 GHSA-ghv9-86vm-4v8m。GHSA-jg5c-8mvg-5wph 只影響 12.0.0～12.9.x，10.x 不受影響）。
- **帶著的 moderate**：`minimatch` 10.x、`glob` 13.x、`cron-parser` 4.x 的修正版都要跨主版號，本次不處理。

**013 UI 全面改版**（SDD feature `013-ui-redesign`，spec／plan／tasks 見 `specs/013-ui-redesign/`；屬 SDD feature 而非維護分支，不列入上表；變更明細見 `CHANGELOG.md` `[2.0.0]`）：

前端整套視覺改為「實驗室玻璃與蝕刻刻度」，視覺真實來源由 design-spec＋refs 切換為 impeccable 工件 `apps/web/PRODUCT.md`＋`apps/web/DESIGN.md`。全部是前端改動：`packages/contracts`、`asyncapi.yaml` 與後端行為不變（FR-039），只消費既有 12 則 WS 訊息與 `POST /diagnoses`；高頻遙測仍是「先進 buffer、每幀至多一次批次提交」（硬規則 1）。

- **視覺真實來源切換**：
  - `apps/web/design/design-spec.md` 檔頭標註「已退役（2026-10，feature 013）」並保留全文；`apps/web/design/refs/`（含 `_sources/`）已自 repo 移除。
  - 現況視覺依 `apps/web/PRODUCT.md`（產品定位、介面約束、無障礙門檻）與 `apps/web/DESIGN.md`（雙主題 token 與元件）；
    方向契約 `apps/web/.impeccable/surfaces/src-app-vue.md` 只供設計流程使用，不得出現在瀏覽器交付物（`apps/web/dist/`）。
  - 憲章第 II 條「視覺」條目與「開發工作流程與品質門檻」段的 design-spec 引用已於本次修訂改指向上述工件；CLAUDE.md 真實來源段同步。本指南 §9 整章改標為歷史。
- **雙主題**：
  - 淺色／深色共用同一組語意 token 名稱、只有值不同。色值只存在 `apps/web/src/styles/theme.css`
    （`:root[data-theme="light"|"dark"]` 兩組 CSS 變數），Tailwind 以 `rgb(var(--c-…) / <alpha-value>)` 引用，元件只用語意 class。
  - 偏好存 localStorage `fg.theme`；首次載入預設 light，不跟隨 `prefers-color-scheme`；掛載前先套用，切換在同一幀完成；讀寫失敗回預設、不報錯。
- **三 stage 拓樸**（`StageTopology.vue`）：
  - 主區改為「前處理 → 成型烘烤 → 包裝分揀」三欄，歸屬沿用 `machine-groups.ts`（不在任何分組者歸最後一欄）。
    欄間連線的粗細與流速隨下游 stage 的產能變化；偏好減少動態效果時只變粗細、不流動。
  - 版面以**容器寬度**判斷：內容寬 < 708px（3 × 220 + 2 × 24）改為單欄堆疊，連線改成朝下短箭頭、不流動。
    1366×768 面板展開時恰為 708px，仍三欄並排；1024×768 原接受堆疊，T073 裁決（2026-10-17）把推擠式面板門檻提到 1366px 後，1024–1365 改走 bottom-sheet、拓樸維持三欄（卡片 220px 下限不縮，否則嚴重時的五位數溫度會被截斷）。
  - 搜尋過濾後空欄保留並顯示空狀態，欄寬與順序不變。側欄只留品牌列、機群健康、異常摘要列與主題切換，不再重複機台清單。
- **背壓 strip**（`BackpressureStrip.vue`，取代 TopBar 的 BackpressureBadge）：
  - 常駐於主區頂端，讀數為「每秒訊息 → 每秒批次 → 合併比」（標籤「合併比 · 訊息 ÷ 批次」，下方常駐一行白話說明）。三個讀數同取**最近 60 秒視窗**
    （每秒訊息、每秒批次為視窗內平均，合併比＝視窗內訊息總數 ÷ 批次總數，三者相除對得上；`shared/lib/rate-series.ts`）；`backpressureRatio` 算的自載入累計比值**只在 tooltip**。
    暫停期間與恢復後 2 筆樣本標 `invalid`，排除於合併比、平均、最高水位與走勢線（丟棄數照計）；斷線／重新連線／暫停時以狀態 pill「已斷線／重新連線中／已暫停」標示。
  - 下緣是 0–60 線性比值刻度（1 格 = 1:1、每 10 格標數字）與液位線，比值 > 60 時釘在右端並標「>60」。
    近 60 秒走勢線畫單秒合併比一條（T073 第三輪由訊息／批次兩條改），不共用比值刻度（y 軸自 0、離群值釘頂、無效秒斷線）；刻度上 0 到液位為實心液柱、另有最高水位短線與 1:1 錨點。60 秒內丟棄數 > 0 時以警示色顯示「丟棄 N 則」，歸零即消失、不佔版面。
  - 手機保留比值、每秒訊息與丟棄數；任何斷點都不整體隱藏。資料由 store 每秒取樣，不逐筆寫 state。
- **診斷串流骨架與結果順序**：
  - 串流中以容錯的漸進解析（`domains/ai-copilot/lib/partial-json.ts`）把已解析的摘要、可能原因、建議動作填入與完成態相同的骨架，
    未解析欄位顯示佔位、解析失敗不對操作者報錯；原始串流可展開查看。
  - 完成態順序固定為「摘要與嚴重度 → 建議動作 → 可能原因 → 證據」。證據預設展開前 2 筆，`source` 相同且 `excerpt` 正規化後相同者合併為一列並標 `×N`。
  - 完成時以一行 meta 顯示完成時間與耗時，加嚴重度色條，不再用滿版進度條。失敗態顯示分類說明、重試與中斷前的原始串流，不顯示骨架。
- **快取耗時對比**：耗時由前端從送出請求量到收到完成事件。快取命中時結果整塊直接呈現（不走逐字動畫），meta 為「快取 · N ms」，並列該台上一次非快取耗時，下方以同一刻度的兩條耗時橫條對照（只有一筆時不畫）；完成態在 meta 列下方提供「再次診斷」次要鈕。
  全站時間格式由 `apps/web/src/shared/lib/format.ts` 單一提供：絕對時間 `HH:mm:ss`（本地時區 24 小時制）；相對時間 ≤ 2 秒顯示「剛剛」，其餘「N 秒前／N 分鐘前」；
  耗時 < 1000 ms 顯示整數 ms，否則顯示一位小數的秒。
- **異常標記**（`domains/monitoring/lib/anomaly-latch.ts`）：
  - 機台由警告／嚴重回到正常後，卡片保留「最近異常」標記 **30 秒**（自回復起算，以 `staleNow` 判定，Pause 期間凍結顯示）。
    相對時間的錨點：進行中為「嚴重 · 進入 N 秒前」，回復後改以過去式「曾嚴重 · N 秒前回復」（T073 第四輪，讓卡片上現在式的狀態徽章、過去式的異常標記、「AI：」前綴的診斷 chip 三種時態分得開）。
  - 操作者確認（側欄異常列的 Check 鈕、聚焦卡片按 `x` 或手機覆蓋層；卡片 pill 本身不可互動——T073 第三輪把原「卡片標記可點清除」改掉，避免點選台時誤觸不可逆確認）後改為**劃線**的「已確認」，期滿消失。卡片標記與側欄異常摘要列讀寫同一份狀態。
  - 卡片另有診斷狀態 chip（4px 方角 tag：「診斷中 N%」／「AI：嚴重度」／「AI：嚴重度 · 快取」／「AI 失敗」，T073 第四輪加「AI：」前綴以標示是 AI 判定、不與狀態徽章混淆），由每機台診斷狀態衍生。
- **事件流合併**：每一列可點擊選取機台。新事件與清單中同機台、同嚴重度的最近一筆落在自該筆首筆（`firstTs`）起算的 60 秒固定窗內（閉區間）時合併——更新次數與結束時間、保留起始時間並移到頂端，不新增列；滿窗另起新列。
  列上顯示起訖與次數「`HH:mm:ss–HH:mm:ss · ×N`」（T073 裁決 2026-10-17 由原「相距 ≤ 10 秒滑動窗、只留最後時間」改，避免反覆跳動被壓成沒有起點的計數）。
  新增中性色的「回復正常」事件，同樣計入上限 50 筆，且不阻斷前後同類異常事件的合併。
- **Copilot 面板偏好**（UI 標籤「AI 診斷」）：
  - 所有 viewport 預設收合；沒有手動收合偏好時，選取機台即自動展開。
  - 只有按面板上的收合鈕才記錄手動收合偏好（localStorage `fg.copilot-panel`，跨重新載入保留）；之後選台不展開，觸發診斷或點展開把手才展開並清除偏好。
    Escape 收合只影響當次、不寫偏好；取消選取時面板收合（不改偏好）。
  - < 1366px 的 bottom-sheet 有抓取把手；閒置態（未診斷）只佔單列約 51px、非 modal（`aria-modal="false"`、無遮罩、焦點留在卡片），主區與 rail 以 `--fg-bottom-reserve` 依 sheet 高度留白（sheet 接手焦點後凍結），進行中／完成／失敗才轉 modal；
    收合後只要仍有選取機台，就退為 32px peek 條（顯示機台名與診斷狀態 chip）。標頭 chip 未診斷為「未診斷」、完成為中性的「已完成」。
- **暫停**：工具列「暫停」鈕按下後換成「恢復」（Play 圖示、墨色底，使用者 2026-10-17 裁決推翻 T073 第三輪的固定文字）；暫停時主區上方顯示「已暫停畫面更新 · 暫停於 HH:mm:ss」橫幅並附「恢復」鈕。
- **鍵盤快捷鍵**（`apps/web/src/shared/composables/useKeyboardShortcuts.ts`；按 `?` 開關說明層 `ShortcutHelp.vue`）：
  - `/` 聚焦搜尋；搜尋結果只剩一台時按 Enter 選取並把焦點移到該台卡片；方向鍵依視覺位置在卡片間移焦；Enter 選取聚焦的卡片。
  - `d` 對**選取**的機台觸發診斷（前置條件與去重同診斷按鈕，不作用於僅聚焦的卡片）；`x` 確認聚焦卡片的異常標記（改為劃線）。工具列另有說明鈕，與 `?` 共用同一個開關。
  - Escape 每次只關最上層一項：說明層 → 搜尋覆蓋 → 手機異常覆蓋層 → Copilot 面板（< 1366px 即 bottom-sheet）→ 取消選取。
  - 每張卡片只佔一個 Tab 停駐點；側欄寬度與事件流高度的拖曳把手可用方向鍵以 16px 步距調整（側欄 200–420px、事件流 100–360px）。
- **響應式策略**：
  - 工具列依自身寬度分三段：≥ 820px 全部顯示；640–819px 控制項只留圖示；< 640px 搜尋收成圖示鈕，點擊或按 `/` 展開為覆蓋式輸入（Escape 或失焦收回）。
    控制項分為導航、播放控制、系統狀態、主要動作四組，每組可見選項不超過 4 個。
  - 手機（< 768px）側欄隱藏：主畫面頂端改為常駐的「機群健康摘要條」（比例條＋四個計數），點擊展開異常摘要列覆蓋層；主題切換移入工具列的系統狀態分組。
  - Copilot 面板在 ≥ 1366px 為主區右側的推擠式面板（348px；T077 由 360 改，避免 1366 寬含捲軸時拓樸翻單欄）；< 1366px（含 1024 橫式與 768 直式）為 bottom-sheet，因為 1024 寬推擠會把拓樸擠成單欄、768 寬會把卡片欄擠到約 110px（門檻原為 1024，T073 第一輪 critique 後先提到 1280，交叉審查算出 1280–1365 推擠後拓樸仍 < 708px 而單欄，使用者裁決提到 1366）。
  - 驗收 viewport 為 1366×768、1440×900、1024×768、768×1024、390×844，兩主題下無文字溢出、無控制項重疊、無橫向捲動，hover／選取／脈動不造成 layout shift。
- **文案語言**：UI 文案全部改為繁體中文，術語以 `specs/013-ui-redesign/research.md` R13 為準
  （例：機群健康、事件流、已連線／重新連線中／已斷線、正常／警告／嚴重／停滯、AI 診斷、快取、重試；stage 標題只用中文）。
  維持原文的例外只有 machine id、job id、技術單位（°C、mm/s、u/min、%、ms、s、px）、`Mock`／`AI`／`WS` 等技術縮寫、佇列名稱 `diagnosis`、產品名「flow-gatekeeper」（rail 品牌列與分頁標題）與 AI 回覆內容（spec FR-038）。
- **最小字級與對比**：功能性文字（徽章、單位、計數、時間戳、表格儲存格）不小於 **12px**；兩主題下對比 ≥ 4.5:1，深色半透明面板以合成後的底色量測。
- **截圖劇本與瀏覽器相依（推翻既有取捨）**：
  - 新增 web devDependency `playwright-core`（不下載瀏覽器，只用本機已安裝的 Chromium；路徑由 `PLAYWRIGHT_CHROMIUM` 或 ms-playwright 目錄解析）
    與截圖劇本 `apps/web/scripts/screenshots.cjs`。
  - `--viewports` 模式輸出五個驗收 viewport × 兩主題共 10 張截圖，並量測 overflow、搜尋過濾前後、critical 脈動、hover、選取時卡片與 stage 欄的 rect
    （容差 0.5px，有差值即以非 0 結束），作為 layout shift 驗收。
  - `--readme` 模式一次產出 README「功能逐項展示」的 14 張（12 張淺色功能截圖＋深色全景＋拓樸裁切，輸出 `docs/screenshots/`）。
    斷線與失敗兩個情境都在劇本自己的分頁內重現：以 `page.routeWebSocket` 代理 `/ws` 切斷並拒絕重連、以 `page.route` 把 `POST /diagnoses` 攔成 503，
    不關 api、不停 worker（research R11 實作裁決）；拍不到的截圖不寫檔，結束時列出缺漏並以非 0 結束。
  - 這**推翻**了 `MachineNodeCard.css.test.ts` 註解記載的「以 CSS cascade 測試取代 Playwright 截圖、不新增瀏覽器相依」取捨。
    cascade 測試仍保留為單元層回歸（跑在 `pnpm test`、不需瀏覽器）；截圖劇本需先起 api 與 web dev server，手動執行，不進 CI。

- **T073 critique 結果與後續待辦（2026-10-17）**：改版前基準 20/40，四輪修正後最後一次評分 29/40（趨勢 20→28→29→29→29，快照在 `apps/web/.impeccable/critique/`）。門檻 30 未達，使用者裁決結案不再追分：四位獨立審查者的 P1 互不重疊且各輪都已修掉，分數停滯的結構性原因是「說明與文件」四輪皆 2 分（概念說明只靠 tooltip）。留給後續 feature 的待辦：768 高視窗的卡片密度（第二排卡片與異常標記被裁切）、AI 結果與機台現況脫鉤的交代（依據時刻、之後已回復）、側欄確認鈕改文字鈕並在確認後顯示「已確認」tag、桌機面板展開時工具列「診斷」主鈕降級、分頁 title／favicon 嚴重告警（已做，`fix/20261022-ui-tab-title-alert`）、卡片三線刻度改迷你量筒（閾值分段＋液位）、768 堆疊改 2 欄、進行中步驟清單加小標（已做，`fix/20261022-ui-steps-heading`）、零值計數改中性色（已做，`fix/20261022-ui-zero-count-neutral`）、`humanizeError` 的英文原文後援改繁中（已做，`fix/20261022-ui-humanize-error-zh`）。

**012-lite 串流韌性**（SDD feature `012-stream-resilience`，spec／plan／tasks 見 `specs/012-stream-resilience/`；屬 SDD feature 而非維護分支，不列入上表；2026-10-21 implement 完成）：完成語意改以 BullMQ `returnvalue` 為權威（`job/status: completed` 帶 `result`、`ai/done` 降為 best-effort）、新增 `GET /diagnoses/:jobId` 與重連 rebind（`JobRoutingRegistry`）、BullMQ lock 15／5／2＋keepalive 10 s（SIGKILL 後設計上界 35 s）、jobId 冪等與 `ai-fail` 負向標記；契約 asyncapi **1.4.0**。帶著 2.1.0 發布的 AR-4、AR-S7、WK-13、WK-4 補強、AR-5 根治由此修掉。設計決策見 ADR-003，藍圖與落地摘要見 §15.7（§15.7.6）。

### 15.7 Feature 012-lite：串流韌性（Stream Resilience）藍圖

> **狀態：已落地**（2026-10-21 implement 完成，落地摘要見 §15.7.6；2026-10-22 經合併門三輪後併回 `develop`（merge commit 見 `git log develop --merges`））。
> 撰寫時的狀態：藍圖已定案、已立案、尚未落地（2026-10-21 自 `develop` `e1cdb69` 開 branch `012-stream-resilience`；
> 規格見 [`specs/012-stream-resilience/spec.md`](../specs/012-stream-resilience/spec.md)）。設計決策見
> **[ADR-003](adr-003-completion-semantics.md)**（Accepted，2026-10-21 使用者離席期間代理裁決、待覆核）；
> 現況對照、行號與驗收細節以 spec 為準，本節只放方向與邊界（第三輪報告 DOC-16）。
>
> **前置**：第三輪審查 quick-fix 已於 2.1.0 落地（§15.6「第三輪審查 quick-fix」）。roadmap 依第三輪報告 §5.4 為
> quick-fix → **012-lite** → 010-lite（縮小）→ 011；契約版號依「roadmap 版號順延」為 **asyncapi 1.4.0**。
>
> **branch**：`012-stream-resilience`。Spec Kit 的 `create-new-feature.ps1` 預設取現有最大編號＋1（會得到 014），
> 因此以 `-Number 12 -ShortName stream-resilience` 建立 spec 目錄；本版腳本不建分支，分支另以
> `git checkout -b 012-stream-resilience` 手動建立。

#### 15.7.1 為什麼要有這個 feature（背景）

- **使用者看得到的「後端成功、畫面失敗」全部出在完成語意上**（第三輪報告 §0 第 3、9 點）。「完成」只靠一則
  Pub/Sub 訊息 `ai/done`（at-most-once）；`job/status: completed` 從不帶結果。2.1.0 的 quick-fix 只縮短了等待
  （worker await 終態事件、relay 寬限 10 s、web 2 s 收尾為「結果未送達」），沒有讓結果送達。
- **結果落庫但取不回**：`diagnoses` 有寫、api 沒有讀取端點；重連拿到新 `clientId` 後綁定失效，只能「連線中斷＋重試」。
- **worker 崩潰後約 92 秒零事件**：BullMQ 鎖參數全用預設 30 s／30 s／1，前端 45 s watchdog 先判失敗；等待同簽章
  鎖的 job 最長 80 s 沒有事件。
- **重複執行不冪等**：Redis 停頓超過鎖期限時同一 jobId 跑兩次（trigger 兩筆、hit／miss 重複、快取未寫成時重打 LLM）；
  寫庫失敗的重試每次都重打 LLM；供應商故障時同簽章請求各自重打（請求數 × 3 次）。
- 這幾項在 2.1.0 以「帶著發布」列在 `CHANGELOG.md` `[2.1.0]` 相容性注意（AR-4、AR-S7、WK-13、WK-4 補強、AR-5 根治），
  歸屬 012-lite。

#### 15.7.2 範圍：要做什麼 vs 明確不做

**要做**（設計取捨與替代方案見 ADR-003 各節）：

- **完成以 BullMQ `returnvalue` 為權威**（ADR-003 D1、D3）：processor 回傳 `{ result, cached }`；relay 在 `completed`
  驗證 `returnvalue` 後填 `job/status.result`／`cached`。`ai/done` 降為可重複、可遺失的提前通知；畫面以 `ai/done`、
  帶 `result` 的 `completed`、GET 三者先到者收尾。
- **jobId 冪等**（D6）：processor 開頭依序查 `ai-result:<jobId>` → Mongo `diagnoses`，命中即回原結果、不打 LLM；
  `diagnosisTriggers.jobId` unique＋upsert；hit／miss 以 `SET ai-metric:<jobId> NX` 只計一次；寫庫失敗以
  `persist_failed` 經既有失敗路徑送出、重試只重做寫庫。
- **BullMQ 參數與 keepalive**（D2、D4）：lock 15 s／stalled 5 s／maxStalled 2（具名常數），worker 10 s 無對外事件即
  `updateProgress(目前里程碑)` 補送；SIGKILL 後畫面最長無事件的設計上界 35 s。**與第三輪報告的 15／10／2 不同**，
  推導見 D4。
- **同簽章失敗去重**（D5）：LLM 階段失敗寫 `ai-fail:<sig>`（TTL 10 s），等待者與新 job 在取鎖與限流計數前看到就不打 LLM。
- **relay**（D7）：聽 `stalled` 送 `job/status { status:"waiting", reason:"stalled" }`；轉發 worker 放在 progress 物件裡的
  `attempt`／`execution`。
- **`JobRoutingRegistry`**：自 `AiStreamRelayService` 抽出綁定、終態寬限、孤兒回收與 rebind（第三輪報告 §5.3）。
  `failed` 終態套用與 `completed` 相同的 10 s 綁定寬限（同一段程式，D12），具體的 `ai/error` 晚到也送得到原連線；
  ADR-002 §6.5.1「失敗終態沒有 relay 寬限」列由本 feature 收掉。
- **`GET /diagnoses/:jobId?socketId=`**（D8、D9）：沿用 POST 授權閘門；`Job.fromId` → Mongo → 404；jobId 即 bearer
  capability；進行中且原連線在線時 409，原連線離線或無綁定時 rebind；先綁定後查詢。nginx 另設 GET 限流區（60 r/m）。
  （clarify 階段更新，2026-10-21）端點為 `?socketId=[&previousSocketId=]`：原連線仍在線但等於 `previousSocketId`（同一分頁重連、
  舊連線尚未被心跳回收）時同樣 rebind；409 分 `socket_unauthorized`／`job_bound_elsewhere`，依賴故障回 503（ADR-003 第 17、23、25 條）。
- **web**（D10、D11）：`completed` 帶 result 即收尾；重連在授權成功後逐台 GET 續接；2 s 未送達與 45 s watchdog 先 GET 一次；
  嘗試次數由 `job/status.attempt` 推進；新文案見 §15.7.5。
- **契約 1.4.0**（向後相容的 minor）：`job/status` 加 optional `attempt`／`execution`／`reason`（開放字串）／`cached`；
  `ai/done` 描述改為可重複可遺失；`http.ts` 加 GET 的 query 與回應 schema；contracts 加傳輸型別
  `DiagnosisJobReturnValue`、`DiagnosisJobProgress`。
- **憲章**：GET 的 query 與成功回應以 Zod 定義；建議以 PATCH 修訂 Principle III 補列 `GET /diagnoses/:jobId`，
  實際 `/speckit-constitution` 待使用者確認（不在離席期間做）。（已變更：2026-10-22 使用者裁決、已落地為憲章 1.6.1，見 ADR-003 §7 第 9 條）
- **文件回補**：清單見 ADR-003 §6（ADR-002 §3／§6.1／§6.2／§6.5／§6.5.1、本指南 §15.5、README「已知限制」與資料表、
  PRODUCT.md、`tests/e2e/README.md`、`asyncapi.yaml`、`CHANGELOG.md`），merge 前 MUST 完成。

**明確不做（避免膨脹）**：

- **Redis Streams token 回放**（定案拒絕，第三輪報告 §5.5、§7）：QueueEvents 本身是 Stream 且已帶 `returnvalue`；
  重連後不續播打字機動畫，直接呈現結果。
- **010-lite 的單一來源與協定協商**：`contracts/infra`、`AiErrorCode`（`failed` 仍只帶原文）、`DiagnosisJobPayloadSchema`
  的 `safeParse`、`WorkerMetrics.windowMs`、`system/connected` 的 `protocolVersion`／`stallTimeoutMs`、
  `AI_TIMEOUT_MS ≤ 35 s` 的啟動驗證、`MAX_ATTEMPTS` 常數化。
- **011 的效能量測**（`system/metrics` 的 ws 計數、背壓 badge 重定義、headless harness、bundle 預算）。
- Gateway 拆 `WsConnectionRegistry`／`SubscriptionService`／`TelemetryPipeline`（只抽 `JobRoutingRegistry`）。
- 多 api 實例、綁定外置 Redis、使用者身分驗證、`wss://`。
- WEB-17 餘項（使用者 2026-10-18 裁決 12，留在 backlog）；45 s watchdog 改單調時鐘（ADR-002 §6.5.1 backlog）。

#### 15.7.3 待 `/speckit-clarify` 決定的關鍵問題（已由代理裁決定案，見 ADR-003 §7）

1. **BullMQ 參數** → lock 15 s／stalled 5 s／maxStalled 2、keepalive 10 s（與報告的 15／10／2 不同：報告值的最壞情況正好 45 s）。
2. **`job/status` 新欄位** → optional `attempt`、`execution`、`reason`（`z.string()`）、`cached`；attempt／execution 經 worker 的 progress 物件傳遞。
3. **GET 授權與 rebind** → jobId 即 bearer capability；已完成任何已授權連線可讀；進行中且原綁定在線 → 409；原綁定離線或無綁定 → rebind；先綁定後查詢。（clarify 階段更新：原綁定在線但等於請求帶的 `previousSocketId` → 同樣 rebind，不回 409；見 ADR-003 第 17 條。）
4. **`ai-fail:<sig>`** → TTL 10 s、涵蓋不可重試錯誤、等待者看到即消耗 attempt、限流 INCR 前檢查、自己的 jobId 忽略、成功寫快取時 DEL。
5. **寫庫失敗** → 納入 `ai-result:<jobId>`（EX 3600）＋可重試的 `persist_failed`。
6. **e2e Redis 停頓方式** → `docker compose pause redis`。
7. **45 s watchdog** → 觸發先 GET 一次；文案「超過 45 秒沒有收到進度，結果未知，請重試」；不改單調時鐘。
8. **nginx** → GET 獨立 regex location＋`diag_read` 60 r/m、burst 10。
9. **憲章** → 建議以 PATCH 修訂 Principle III 補列 GET，實際修訂待使用者確認；GET 回應仍以 Zod 定義。（已變更：2026-10-22 落地為憲章 1.6.1）
10. **UI 文案** → 採 spec 接點表；原始串流以「`job/status`／GET 收尾」判斷不完整；同簽章失敗不加後綴；卡片 chip 不新增種類。
11. **完成來源** → 三來源先到者為準；`ai/done` 契約描述改為可重複可遺失。
12. **失敗終態寬限** → `failed` 套用與 `completed` 相同的 10 s 綁定寬限（同一段 registry 程式）；ADR-002 §6.5.1 該列由 012-lite 收掉。
13. **「重新派送」說明** → 只看 `reason: "stalled"`，`execution` 遞增不據以顯示。
14. **keepalive 殘餘風險** → Pub/Sub 斷線且串流中 SIGKILL 時最長約 55 s 無事件，接受、不加機制。

以上為 2026-10-21 使用者離席期間的代理裁決（第 12～14 條與第 9 條的改寫為同日補裁），覆核後若有推翻，於 ADR-003 §7 與本節同步更新。（2026-10-21 更新：之後 specify／clarify 階段補裁第 15～21 條、plan 階段設計點 P1～P25 補錄為第 22～46 條、checklist 推導為第 47～48 條、實作交叉審查補裁第 49～51 條、web 交叉審查補裁第 52～54 條、合併門第 1 輪補裁第 55～57 條、第 2 輪補裁第 58～63 條（2026-10-22），全文只在 ADR-003 §7，本節不逐條重列。）

#### 15.7.4 驗收（判準以 spec SC-001～SC-011 為準）

| # | 判準摘要 | 驗證方式 |
| --- | --- | --- |
| SC-001 | worker SIGKILL（串流中、首 token 前各一次）後最長無事件間隔 < 45 s（設計上界 35 s；Pub/Sub 同時斷線的複合故障不在判準內，約 55 s，已接受），任務最終 `completed` | e2e 場景 3 改寫（訊息加時間戳） |
| SC-002 | 持續 `CLIENT KILL TYPE pubsub` 期間，任務以帶 `result` 的 `job/status: completed` 收尾、不經「結果未送達」 | 新 e2e 場景 |
| SC-003 | 串流中 `docker compose restart api`，重連帶新 socketId GET：已完成 → 結果；進行中 → rebind 後收到 `completed`；api healthy 後 60 s 內（checklist 階段修正：6b 先停 worker 讓 job 停在佇列，進行中回 `waiting`＋`rebound: true`；6a 第 3 輪改在第 10 個 token 後重啟） | 新 e2e 場景 6a／6b |
| SC-004 | `docker compose pause redis` 50 s：trigger 恰 1 筆、LLM 恰 1 次、hit／miss 恰 1 次、`cached` 為 false；且 MUST 證明停頓確實造成重派（收到 `reason: "stalled"` 或 `execution ≥ 2`），未重派視為未重現、不放寬判準（ADR-003 第 48 條） | 新 e2e 場景 7 |
| SC-005 | GET 的 404／409（未授權、他人進行中）／400／200，`removeOnComplete` 後仍可由 Mongo 取回 | e2e＋api 單元／整合 |
| SC-006 | reducer 三種到達順序與 `ai/done` 重複，收斂到同一 completed 狀態，耗時與公告只一次 | web 單元 |
| SC-007 | 兩個同簽章 job、供應商持續失敗：LLM 呼叫 ≤ 4（現況 6），錯誤碼相同、`AI_RPM` 不因第二個 job 增加 | worker 單元＋整合 |
| SC-008 | Mongo 拒絕寫入 `diagnoses`：LLM 恰 1 次、最終 `ai/error.code = "persist_failed"`；`failed` 先於 `ai/error` 抵達 api 時，10 s 寬限內的 `ai/error` 仍送到原連線 | worker 單元＋relay 單元 |
| SC-009 | worker 每 10 s 至少一次進度（±1 s），api 轉成 `job/status: active` | worker／relay 單元（fake timer） |
| SC-010 | 契約 1.4.0、新欄位與 GET schema、漂移與文件版本測試、`CHANGELOG.md` 契約小節與相容性注意 | `pnpm check` |
| SC-011 | 不退步：既有 e2e 場景 1／2／4a／4b、覆蓋率全域與十個核心檔門檻、硬規則 1 不惡化 | `pnpm check`、`pnpm test:e2e` |

e2e 仍只在本機跑（CI 不含 e2e）；改寫場景 3（SC-001）並新增場景 5、6a／6b、7、8（SC-002～005）後全套實測約 4.6 分鐘（278 s，第 3 輪；規劃時估 10–15 分鐘）。真 BullMQ 的 worker 整合測試已新增
`apps/worker/src/integration/bullmq-lifecycle.int.test.ts`（`returnvalue` 與 lock 參數生效；撰寫時：repo 沒有這類測試，建議補一支）。

#### 15.7.5 與 013 UI 的接點（摘要，細表見 spec）

依 `apps/web/PRODUCT.md`（「狀態永遠誠實」、畫面不出現「worker」「stalled」）與 `apps/web/DESIGN.md`（卡片 220px 密度、
徽章不改變容器高度）。「停滯」保留給機台資料 10 秒未更新，不拿來形容診斷任務。

- **重新派送**（`reason: "stalled"`）：進度列下說明「後端處理程序中斷，任務已重新排入佇列（第 N 次執行）」，串流清空重來；
  只看 `reason`，`execution` 因重試或限流延後遞增時不顯示這行。
- **重連取回中**：維持進行中，說明「已重新連線，正在取回診斷狀態…」。
- **GET 取回的結果**：整塊直接出現（比照快取命中），完成 meta 可加「重新連線後取回」；耗時照常顯示但不作為快取對比基準。
- **原始串流**：以 `job/status`／GET 收尾即標「原始串流（不完整）」。
- **新失敗文案**：45 s「超過 45 秒沒有收到進度，結果未知，請重試」；GET 404「連線中斷期間的診斷結果已無法取回，請重試」；
  GET 409「這個診斷正由另一個視窗接收，請在該視窗查看或重試」；stalled 次數用盡「後端處理程序多次中斷，診斷已停止，請重試」；
  `persist_failed`「診斷結果無法寫入資料庫，請稍後重試」；「結果未送達」文案不變，只在 GET 退路也失敗時出現。
- **嘗試 N / 3** 由 `job/status.attempt` 推進；job meta `<dl>` 維持兩項（佇列、嘗試）。
- **卡片診斷 chip 不新增種類**；新術語定案後補進 PRODUCT.md，「已知產品限制」改寫（清單見 ADR-003 §6）。

#### 15.7.6 落地摘要（2026-10-21）

以下為 implement 之後的現況；設計理由與代理裁決（第 1～63 條；第 1、9、17、63 條與 §7.1 已於 2026-10-22 覆核，其餘待覆核）見 ADR-003，逐條細節以 spec 與 `CHANGELOG.md` `[Unreleased]` 為準。

- **契約 asyncapi 1.4.0**（向後相容的 minor）：`job/status` 新增 optional `attempt`／`execution`／`reason`（開放字串，已知值 `"stalled"`）／`cached`，`completed` 帶 `result`；`ai/done` 改為可重複、可遺失的 best-effort；`ai/error.code` 新增 `persist_failed`；`http.ts` 新增 `DiagnosisLookupQuerySchema`／`DiagnosisLookupResponseSchema`；傳輸型別 `DiagnosisJobReturnValue`、`DiagnosisJobProgress`。
- **完成語意**：worker 以 BullMQ `returnvalue` 回傳 `{ result, cached }`，api relay 驗證後放進 `job/status: completed`；web 以 `ai/done`、帶 `result` 的 `completed`、GET 回 completed 三者先到者收尾，之後的忽略；`completed` 不帶 result 時 2 s 後先 GET。
- **讀取與續接**：`GET /diagnoses/:jobId?socketId=[&previousSocketId=]`（BullMQ → Mongo → 404；409 分 `socket_unauthorized`／`job_bound_elsewhere`；503 為依賴故障或 BullMQ 5 s／Mongo 3 s 逾時）；先綁定後查詢、回 `rebound:true` 前核對 owner；綁定由新抽出的 `JobRoutingRegistry` 持有，`completed` 與 `failed` 共用 10 s 終態寬限。nginx 為 GET 另設 `diag_read` 60 r/m、burst 10。web 在授權成功後逐台 GET 續接，GET 帶 `previousSocketId`。
- **重派與 keepalive**：`apps/worker/src/lib/bullmq-options.ts` 的 lock 15 s／stalled 5 s／maxStalled 2、keepalive 10 s；relay 監聽 `stalled`；45 s watchdog 觸發先 GET、文案改「結果未知」，WS 斷線期間 watchdog 與 2 s 退路凍結、交由重連續接（ADR-003 第 63 條）。
- **冪等與成本**：processor 開頭以 jobId 查 `ai-result:<jobId>` → `diagnoses`；再執行命中快取前先查自己的結果；trigger 以 jobId upsert；hit／miss 以 `ai-metric:<jobId>` 只計一次；`ai-fail:<sig>` 負向標記（TTL 10 s）；`ai-result` 暫存寫入 best-effort。
- **UI**：說明行「後端處理程序中斷，任務已重新排入佇列（第 N 次執行）」「已重新連線，正在取回診斷狀態…」、完成 meta「重新連線後取回」、「原始串流（不完整）」（以 `job/status`／GET 收尾或執行期間經歷過重連）、新失敗文案；術語補進 PRODUCT.md；DESIGN.md 補記進度說明行允許改變進行中區塊高度。
- **e2e**：場景 3 改寫為 3a（串流中 kill）／3b（首 token 前 kill，fake provider 以 `FAKE_AI_FIRST_TOKEN_DELAY_MS=2000` 留出窗口），新增 5（Pub/Sub 斷線迴圈）、6a／6b（api 重啟）、7（Redis 停頓 50 s）、8（GET 回應形狀）。實測數字（2026-10-21 第 3 輪重跑，各場景單次）：3a `maxGap` **14.0 s**（kill → completed 28.7 s）、3b `maxGap` **18.8 s**（kill → completed 31.8 s，kill 前 0 個 token）、`W` **3.8 s／3.7 s**（容器側時鐘；先前一次 7.4 s／12.9 s），兩題皆收到 `reason:"stalled"` 且 execution 2；場景 7：解凍後 4.9 s completed、trigger 1、LLM call 1、hit＋miss 1、收到 stalled、execution 2、短路 `source: diagnoses`（P25 預期 ai-result，實測兩次皆為 diagnoses）；場景 5：踢掉 358 條 Pub/Sub 連線、只收 2/20 token 仍以 completed＋result 收尾；6a healthy 後 41 ms GET 到 completed、6b healthy 後 41 ms rebound、4.1 s completed；全套 14 條 **278.0 s**（build 走快取）。
- **文件回補**：ADR-002（§3 第 5 列、§6.1、§6.2、§6.5、§6.5.1）、README、PRODUCT.md、DESIGN.md、`tests/e2e/README.md`、`CHANGELOG.md`、009 `log-fields.md`；憲章 Principle III 補列 GET 原為**建議、待使用者**（當時未執行 `/speckit-constitution`）；已變更：2026-10-22 使用者裁決、經 `/speckit-constitution` PATCH 落地為憲章 1.6.1，見 §15.6「ADR-003 覆核與憲章 1.6.1」。

---

## 16. 本機啟動與端到端 Demo

> 啟動有**兩種軌道**（Feature 008 起）：**開發模式**（§16.1，四終端機、host 熱重載）與**一鍵 demo**（§16.1b，
> 單一指令、單一入口容器）。§16.2 的 demo 劇本兩軌皆適用，僅**入口位址**不同（dev `5173`／demo `8080`）。
> 起草時承諾「Feature 009 完成後會再補上『故障演練』劇本」——**已補於 §16.3**（2026-09-27）：除了 007 的
> `WORKER_CHAOS` 致命注入，也涵蓋依賴故障（Redis／Mongo 停掉）、金鑰缺席與畸形 WS 輸入。

### 16.1 開發模式（四終端機、host 熱重載）

Terminal 1：infra

```bash
docker compose up -d
docker compose ps
```

Terminal 2：API

```bash
pnpm --filter api seed
pnpm --filter api start:dev
```

Terminal 3：worker

```bash
pnpm --filter worker start:dev
```

Terminal 4：web

```bash
pnpm --filter web dev
```

入口：`http://localhost:5173`（api `http://localhost:3000`，ws 在 `/ws`）。

> **三端 DX 差異**：worker（`tsx watch --conditions=development`）與 web（Vite）直接吃 packages `src`，改
> `packages/contracts`／`shared` 即時生效；api 的 `start:dev` 先以 `tsc` build packages 再 `nest start --watch`，
> watch 吃的是 `dist`——**改完 packages 需重跑 `pnpm --filter api start:dev`**。PATH 上沒有 `pnpm` 時先
> `corepack enable`，或改用 `corepack pnpm ...`。

### 16.1b 一鍵 demo（單一指令、單一入口容器）

只需 Docker Desktop + 此 repo + 填妥兩份設定（`apps/api/.env.demo` 可全用預設；`apps/worker/.env` 填 `GEMINI_API_KEY`），**不需** Node／pnpm。demo 容器讀 `apps/api/.env.demo`（與 host 直跑的 `apps/api/.env` 刻意分開，避免 dev 值滲入 demo）：

```bash
Copy-Item apps/api/.env.demo.example apps/api/.env.demo   # demo 容器（api/seed）的 env
Copy-Item apps/worker/.env.example   apps/worker/.env      # 填 GEMINI_API_KEY
docker compose --profile demo up -d --build   # 首次建三個映像約數分鐘；需 BuildKit（Docker 23+ 預設）
docker compose ps -a                          # 判讀就緒：seed Exited(0) + api/web/worker healthy
```

入口：**`http://localhost:8080`**（單一入口；非 root 的 `nginx-unprivileged` 在容器內監聽 8080，同源反代 `/ws`、`/diagnoses` 至 api，api 不對外暴露埠）。要啟用 Redis 認證時，在 host shell 或 repo 根 `.env` 設 `REDIS_PASSWORD`，並讓 `apps/api/.env.demo`、`apps/worker/.env` 填同一值（三處一致）。停止＝`docker compose --profile demo down`；連同資料清除的重設＝`down -v` 後再 `up`。

### 16.2 Demo 劇本

1. 開入口位址——**開發模式** `http://localhost:5173`／**一鍵 demo** `http://localhost:8080`。
2. 看到 machine cards 持續更新。
3. 顯示 connection status 為 connected。
4. 把 mock frequency 調快，指著主區頂端的背壓 strip（013 起取代 TopBar 的 BackpressureBadge；三讀數同取近 60 秒視窗）說明：收進大量遙測資料點、只觸發少量渲染批次（例如合併比 41:1），這就是 rAF batching 的背壓效果，把抽象說法變成畫面上看得見的數字。（比值以資料點計、含丟棄筆數，實際數字隨節拍、機台數與幀率而異；不要宣稱固定比值。）
5. 等待或手動切出 critical machine。
6. 點 Diagnose。
7. drawer 顯示 job active。
8. token streaming 開始。
9. done 後顯示 severity、likely causes、evidence、suggested actions。
10. 再點同一台同類型錯誤，顯示 cached。
11. 暫停 worker，再建立 job，說明 API/Gateway 不崩潰且 job 可追蹤。
    （開發模式：Ctrl-C 該 worker 終端機；**一鍵 demo**：`docker compose --profile demo stop worker`。）
12. （選配，一鍵 demo）**Gateway 崩潰自癒演練**：`docker exec <api 容器名> pkill -KILL -f "dist/main.js"`
    → 監督者自動重啟、前端經 nginx ≤30s 自行重連。**MUST 用 in-process kill，不要用 `docker kill <容器>`**
    ——後者是手動停止、Docker 會抑制 restart，容器停在 `exited` 不會自動重啟（見 008 research D13）。

### 16.3 故障演練劇本

以一鍵 demo（§16.1b）為準；開發模式可用 `docker compose stop redis`／`mongo` 做同樣的依賴故障，但行程崩潰後不會自動重啟。
每個場景結束後把依賴拉回（`docker compose --profile demo start <服務>` 或 `up -d <服務>`），並確認 `docker compose ps -a` 回到四項就緒。

| # | 注入 | 預期觀察 | 判讀方式 |
| --- | --- | --- | --- |
| 1 | **Redis 停掉**：`docker compose stop redis` | api **不崩潰**：`GET /healthz` 轉 `503 unhealthy` 且 body 指名 `redis` `down`；此時按 Diagnose，`POST /diagnoses` 於 5 秒內回 **`503`**（不會永久掛住），前端顯示可讀錯誤；worker 的 command 連線在 `REDIS_COMMAND_TIMEOUT_MS` 內 reject、BullMQ 連線自動重連；heartbeat 寫不進去，worker healthcheck 轉 unhealthy（僅示警）。`docker compose start redis` 後 `/healthz` 回 200、worker 恢復消化、再按 Diagnose 正常。註：`depends_on: condition: service_healthy` 只在**啟動編排**時求值——執行中停掉 redis 不會連帶停掉或重啟 api／worker（它們靠自身重連撐過去）；但若此時對 api／worker 執行 `up -d`，它們會等 redis healthcheck 轉 healthy 才啟動。redis 停止期間 heartbeat 寫不進去，worker 自身的 `worker:heartbeat:<instanceId>` 過期 → worker 轉 unhealthy（僅示警） | 開發模式：`curl -i http://localhost:3000/healthz`；一鍵 demo（api 不對外開埠、nginx 也未反代 `/healthz`）：`docker compose ps` 看 api 轉 `unhealthy`，或 `docker inspect --format "{{json .State.Health}}" <api 容器名>` 看探針輸出；`docker compose logs --timestamps api worker` |
| 2 | **Mongo 停掉**：`docker compose stop mongo` | 遙測推送與背壓比值**照常**（寫入不在推送路徑上）；`/healthz` 轉 `503`（`mongo` `down`）；api 每秒一批的 telemetry 寫入失敗即整批丟棄並計入 `failedPoints`（有損語意、不重試，buffer 只吸收單批卡住期間的累積，不會因故障而累積到滿），error log **每 30 秒至多一則**並附 `droppedPoints`／`failedPoints`／`droppedErrorLogs` 累計數；期間的 errorlog 轉換進獨立佇列，網路類失敗放回重試。`start mongo` 後恢復寫入，佇列中的 errorlog 補寫進去（重複鍵視為成功） | `docker compose logs api` 找 `persist telemetry failed` 與 `totals ...` 行（逐類明細仍只在 api error log；總數可看 Metrics Panel 的 Persist（dropped/failed）或 `system/metrics.persist`，為 api 啟動以來累計）；`/healthz` 判讀同場景 1 |
| 3 | **金鑰缺席**：`apps/worker/.env` 的 `GEMINI_API_KEY` 留空後 `docker compose --profile demo up -d worker` | worker 正常啟動、只記一則 warn；遙測、背壓、`/healthz` 全部正常；按 Diagnose 後**第一次嘗試就**失敗（不重試、不等退避），drawer 顯示指名 `GEMINI_API_KEY` 的可讀訊息 | drawer 訊息、`docker compose logs worker`（`provider_error`、無 attempt 2／3） |
| 4 | **畸形 WS 輸入**：在監控台頁面的 DevTools console 執行 `const s = new WebSocket(location.origin.replace('http','ws') + '/ws'); s.onopen = () => { s.send('{not json'); s.send(JSON.stringify({ type: 'machine/subscribe', token: 1, machineIds: 'x' })); s.send('x'.repeat(20000)); }` | api **不崩潰**、容器 `RestartCount` 不變：前兩則被記一則 `ignored client message`（`invalid-json`／`schema`）後忽略，超過 `maxPayload` 16 KiB 的那則使該連線被關閉；原本的監控台連線與遙測不受影響 | `docker inspect --format "{{.RestartCount}}" <api 容器名>`、`docker compose logs api` |
| 5 | **worker 致命注入**（007）：`apps/worker/.env` 設 `WORKER_CHAOS=uncaught`（或 `rejection`）、`WORKER_CHAOS_AT=job`，**並同時設 `WORKER_CHAOS_ALLOW_IN_PRODUCTION=true`**，後重建 worker（`docker compose --profile demo up -d worker`），再按 Diagnose。worker 映像內建 `ENV NODE_ENV=production`，而 chaos 守衛在 production 預設拒絕武裝（只記一則 error）——不加這個開關，容器內演練**不會生效** | worker 同步寫出致命訊息後 `exit(1)`，Docker 依退避重啟；in-flight job 由 BullMQ stalled 機制重派，最終完成或以 `ai/error` 收尾；`WORKER_CHAOS_AT=startup` 則可演練連續 5 次失敗後停止重啟。若 log 只出現「WORKER_CHAOS 於 production 預設忽略」而沒有致命訊息，即漏設開關。**演練後務必清空三個變數（`WORKER_CHAOS`、`WORKER_CHAOS_AT`、`WORKER_CHAOS_ALLOW_IN_PRODUCTION`）再重建** | `docker inspect --format "{{.RestartCount}} {{.State.Status}}" <worker 容器名>`、`docker compose logs worker`；細節見 `specs/007-worker-process-supervision/quickstart.md` 場景 3／4 |
| 6 | **Gateway 崩潰**（008）：見 §16.2 第 12 步（`docker exec <api 容器名> pkill -KILL -f "dist/main.js"`） | 監督者重啟 api，前端經 nginx 自行重連；**已變更（012-lite，2026-10-21）**：重連並授權成功後，進行中的診斷以 `GET /diagnoses/:jobId` 續接——api 重啟期間已完成就直接顯示結果，仍在進行就改綁到新連線、之後照常收到 `completed`。（撰寫時：重連前的進行中診斷顯示「中斷 + Retry」，目前無結果讀取端點，Retry 若簽章相同會命中快取） | 同上 |

---

## 17. 常見坑

| 問題 | 解法 |
| --- | --- |
| 前端 `new WebSocket` 連不上後端 | 後端不能用 Socket.IO，要用原生 `ws`（見 1.5）。兩者協定不相容。 |
| streaming 推不到前端 | 檢查 `POST /diagnoses` 有沒有帶 `socketId`（必須是 `system/connected` 給的 uuid），以及 relay 是否 `bindJobToClient`（012-lite 起綁定改由 `JobRoutingRegistry` 持有）；**已變更（012-lite，2026-10-21）**：重連後以 `GET /diagnoses/:jobId?socketId=<新 clientId>&previousSocketId=<舊 clientId>` 續接——原連線已離線、綁定不存在或原連線等於 `previousSocketId` 時改綁；原連線仍在線且不是 `previousSocketId` 時回 409 `job_bound_elsewhere`、不改綁。GET 的 `socketId` 必須是已授權連線（有 `WS_AUTH_SECRET` 時要等 `machine/subscribed`），否則 409 `socket_unauthorized`。（撰寫時：重連後舊 jobId 不會改綁，需以新 jobId 重發。） |
| `.env` 不小心出現在 `git status` | 立刻確認 `.gitignore`，不要 commit；若已 commit，要移除歷史或換 key。 |
| Worker 想直接 emit WebSocket | 不要。Worker 透過 Redis Pub/Sub，Gateway 負責 WebSocket。 |
| Pub/Sub connection 卡住 | Redis subscriber connection 不要拿去做一般 command。 |
| Cache 永遠 miss | 檢查 signature 是否含 timestamp 或過細欄位。 |
| Cache 錯誤命中 | signature 加入 promptVersion、providerId、model、machineId、error summary。 |
| 前端仍卡頓 | 確認 `onmessage` 沒有直接寫 store，並量測 renderedBatches。 |
| AI 回傳非 JSON | final result 要 schema validation；必要時做 repair prompt 或 fallback error。 |
| 429 | 降低 `AI_RPM`，確認 worker 取鎖後的 `ai-rpm:<分鐘>` 固定窗限流與 retry/backoff 生效（已不使用 BullMQ limiter）。 |
| 設計對不齊 | 以 `apps/web/PRODUCT.md`、`apps/web/DESIGN.md` 為準：改視覺先改 DESIGN.md 與 `apps/web/src/styles/theme.css` 的 token，再用 `apps/web/scripts/screenshots.cjs` 重拍比對，不要只憑口頭描述（013 前的 `refs/*.png`／design-spec 已退役）。 |
| 改了 `packages/contracts` 但 api 行為沒變 | api `start:dev` watch 的是 packages `dist`，重跑 `pnpm --filter api start:dev`（worker／web 會即時生效）。 |
| `docker compose --profile demo up --build` 報 `--mount` 不支援 | Dockerfile 用 `RUN --mount=type=cache`，需 BuildKit（Docker 23+ 預設）；舊版先設 `DOCKER_BUILDKIT=1`（PowerShell：`$env:DOCKER_BUILDKIT=1`）。 |
| 想升級 base image | tag 與 digest 一起改：`docker buildx imagetools inspect <image>:<tag>` 取新 digest，更新 Dockerfile／compose 的 `image:@sha256:…`；只改 tag 不改 digest 等於沒升。 |
| 啟用 Redis 密碼後 api／worker NOAUTH 或 AUTH 被拒 | `REDIS_PASSWORD` 三處 MUST 一致：host shell 或 repo 根 `.env`（compose 據此決定是否 `--requirepass`）、`apps/api/.env`（demo 為 `.env.demo`）、`apps/worker/.env`。只設 app 端 → 對無密碼 Redis 送 AUTH 被拒；shell 殘留同名變數而 app 端留空 → NOAUTH。 |
| 啟動即退出並列出環境變數錯誤 | api／worker 的 env fail-fast：數值留空＝預設，非法值（0、負數、非數字、鎖 TTL × 1000 短於 AI 逾時＋5 秒餘裕）拒絕啟動，照錯誤訊息修正對應 `.env`。 |

---

## 18. 指令速查

```bash
# install Spec Kit
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@vX.Y.Z
specify init flow-gatekeeper --integration claude

# feature flow
/speckit-constitution
/speckit-specify
/speckit-clarify
/speckit-plan
/speckit-checklist
/speckit-tasks
/speckit-analyze
/speckit-implement
/speckit-converge

# env（PowerShell；每個 app 各一份，不要複製根目錄 .env.example——那是總覽說明）
Copy-Item apps/api/.env.example    apps/api/.env
Copy-Item apps/worker/.env.example apps/worker/.env
Copy-Item apps/web/.env.example    apps/web/.env      # 選用
Copy-Item apps/api/.env.demo.example apps/api/.env.demo   # 一鍵 demo 用
git status --short

# infra
docker compose up -d
docker compose ps

# checks（PATH 無 pnpm 時先 corepack enable，或改用 corepack pnpm ...）
pnpm install
pnpm contract:lint
pnpm typecheck
pnpm lint
pnpm test
pnpm check      # = contract:lint → typecheck → lint → test
pnpm check:coverage   # 同上，test 換成 test:coverage（CI 走這條）
pnpm build      # 選用：production 建置路徑

# 進階測試（review02 Batch D；前置與門檻見 README「測試與品質門檻」）
pnpm test:coverage                                   # 五套件合併覆蓋率，門檻 lines 89／branches 85＋十三個核心檔逐檔下限；勿並行跑，需要時以 COVERAGE_DIR 分開輸出目錄
pnpm --filter @flow-gatekeeper/worker test:integration   # 需 docker compose up -d
pnpm --filter @flow-gatekeeper/api test:integration      # 需 docker compose up -d
pnpm test:e2e                                        # 起獨立 compose 專案 flow-gatekeeper-e2e；需 Compose 2.24.4+
pnpm test:mutation                                   # Stryker 五核心檔，break 70

# run
pnpm --filter api seed
pnpm --filter api start:dev
pnpm --filter worker start:dev
pnpm --filter web dev
```

---

## 19. 參考來源

- 架構決策 ADR-001（原生 WebSocket vs Socket.IO）：`docs/adr-001-native-websocket.md`
- 架構決策 ADR-002（生產化範圍邊界：監督者選型、整棧容器化、運維層取捨）：`docs/adr-002-productionization-scope.md`
- Docker restart policy 與退避行為：`https://docs.docker.com/engine/containers/start-containers-automatically/`
- Compose healthcheck：`https://docs.docker.com/reference/compose-file/services/#healthcheck`
- Node.js `uncaughtException`（"not safe to resume"）：`https://nodejs.org/api/process.html#warning-using-uncaughtexception-correctly`
- GitHub Spec Kit 官方 repo：`https://github.com/github/spec-kit`
- Spec Kit installation guide：`https://github.com/github/spec-kit/blob/main/docs/installation.md`
- BullMQ 官方文件：`https://docs.bullmq.io/`
- MongoDB time-series collections：`https://www.mongodb.com/docs/manual/core/timeseries-collections/`
- AsyncAPI 2.6：`https://www.asyncapi.com/docs/reference/specification/v2.6.0`

