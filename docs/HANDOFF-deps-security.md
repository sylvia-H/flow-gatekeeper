# 交接：`fix/20261226-deps-security` 的 Docker 驗收

> **已完成：第 3 節 Docker 驗收通過（2026-12-26，Windows 11、Docker 29.10.2、Compose 5.8.1、Node 26.15.1）。** 第 4 節不適用；第 5 節第 2～4 步（推送、PR、合併）尚未做。以下內文保留撰寫時原貌。
>
> - 驗收前併入 `origin/develop`（`5cbb54a`），並把 `packageManager` 升到 pnpm **10.34.10**（`0821294`；取代文中的 10.34.5）。pnpm 以 `npx pnpm@10.34.10` 取用，未裝 corepack。
> - 3.1：三個映像 build 成功；`seed` `Exited (0)`，其餘 healthy、重啟 0 次；Redis 7.4.12、MongoDB 7.0.50；`http://localhost:8080` 回 200，WebSocket 持續收到 `machine/data`。**未做人工畫面檢查。** api／worker 映像的套件版本全部在 `pnpm-lock.yaml` 內。
> - 3.2：api 14/14、worker 35/35，沒有 skip。3.3：e2e 6 檔 14/14。
> - 另跑 `contract:lint`、`typecheck`、`lint`、`test`、`build` 通過；`pnpm audit` 剩 4 個 moderate（CI 的 `--prod --audit-level=high` exit 0）。

寫於 2026-12-26。給 repo 擁有者與接手的 Claude session，在另一台有 Docker 的機器上接續。
先讀 repo 根的 `CLAUDE.md`。**第 3 節沒全過，不要併進 `develop`。**

## 1. 目前狀態

- 分支 `fix/20261226-deps-security`，自 `develop` `8241c97`，目標併回 `develop`。
- 內容：相依套件資安修補、Node 26、基底映像（`node:26.15.1-alpine`、`mongo:7.0.50`、`redis:7.4.12-alpine`）。明細見 `CHANGELOG.md` `[Unreleased]` 與指南 §15.6「Node 26 與相依資安修補」。
- 合併門已通過：第 1 輪（xhigh）1 條 medium 已修（`4082d14`），第 2 輪（high）沒有 medium 以上，第 3 輪依規則免開。
- **尚缺 Docker 驗收**（第 3 節）。

## 2. 已驗證（2026-12-26）

| 環境 | 項目 | 結果 |
| --- | --- | --- |
| Windows、Node 26.15.1 | `typecheck`、`lint`、`build` | 通過 |
| 同上 | `test:coverage` | 2520/2520 |
| 較早的 commit（哪一個：未確認） | `contract:lint`、audit | 通過 |
| WSL Linux | 整合測試 | api 14/14、worker 35/35（當時 Redis 是 **7.0.15**，不是 compose 的 7.4.12） |

audit 仍剩 4 個 moderate，修正版要跨大版，本次不處理。

## 3. 待驗（合併前的門檻）

CI 不建映像、不跑整合測試與 e2e，以下只能在有 Docker 的機器做。任一步失敗就停（見第 4 節）。

**前置**

- Docker Engine 25+、Compose 2.24.4+。
- Node 26.15.1（`.nvmrc`）、pnpm 10.34.5（`packageManager`）。
- 埠 6379、27017、8080、18080 沒有被占用。
- 指令以 PowerShell 為準，在 repo 根目錄執行。

```powershell
docker version
docker compose version
git fetch origin
git switch fix/20261226-deps-security   # origin 上找不到分支：原開發機還沒推送，要先從那台推上來
git pull --ff-only
git log --oneline HEAD..origin/develop  # 預期沒有輸出；有輸出代表 develop 已前進，先回報擁有者
npm install -g corepack
corepack enable
node -v                                 # 預期 v26.15.1
pnpm install --frozen-lockfile
```

**3.1 映像 build 與全棧啟動**

```powershell
# 只在檔案不存在時複製，避免蓋掉既有設定；不需要 GEMINI_API_KEY（只有 AI 診斷會失敗）
if (-not (Test-Path apps/worker/.env)) { Copy-Item apps/worker/.env.example apps/worker/.env }
if (-not (Test-Path apps/api/.env.demo)) { Copy-Item apps/api/.env.demo.example apps/api/.env.demo }

docker compose --profile demo build
docker compose --profile demo up -d
docker compose ps -a                    # 等約 1 分鐘後再看
docker compose exec redis redis-server --version
docker compose exec mongo mongod --version
```

通過標準：

- 三個映像（api／worker／web）build 成功。
- `seed` 為 `Exited (0)`；`api`、`web`、`worker`、`redis`、`mongo` 都是 `healthy`，沒有反覆重啟。
- Redis 是 7.4.12、MongoDB 是 7.0.50。
- `http://localhost:8080` 打得開，機台遙測有在跳動。

```powershell
docker compose --profile demo down      # 要先停掉，否則 demo 的 worker 會干擾整合測試
```

**3.2 整合測試**

```powershell
docker compose up -d --wait             # 只起 redis、mongo
pnpm --filter @flow-gatekeeper/api test:integration
pnpm --filter @flow-gatekeeper/worker test:integration
docker compose down
```

通過標準：兩個指令 exit code 0，api 14/14、worker 35/35，沒有 skip。

若 shell 或 repo 根 `.env` 有 `REDIS_PASSWORD`，redis 會啟用認證；驗收前先清掉。

**3.3 跨 process e2e**

```powershell
pnpm test:e2e
```

它用獨立的 compose 專案 `flow-gatekeeper-e2e`（web 在 `127.0.0.1:18080`），自己 build、起服務、清除；不需要 `.env` 或金鑰。
通過標準：exit code 0、全部通過（`tests/e2e/README.md` 記的是 6 檔 14 條；本分支上的實跑數字：未確認）。

非門檻：`pnpm test:mutation`（mutation 測試）未實跑。

## 4. 驗收失敗時

記下指令、完整輸出與 log，回報擁有者，**不要併**。

```powershell
docker compose --profile demo logs --timestamps > demo-logs.txt   # 3.1／3.2，要在 down 之前
$env:E2E_KEEP = "1"; pnpm test:e2e                                # 3.3：保留容器以便排查
docker compose -p flow-gatekeeper-e2e logs worker api > e2e-logs.txt
docker compose -p flow-gatekeeper-e2e --profile demo down -v      # 排查完清掉
Remove-Item Env:E2E_KEEP
```

`*-logs.txt` 不要 commit。

## 5. 通過之後

1. 在**本分支**把本文件刪掉（或在開頭標記「已完成」並附驗收結果），commit 後推送。在分支上做，是因為 `CLAUDE.md` 不允許直接 commit 到 `develop`。
2. 找草稿 PR：`gh pr list --head fix/20261226-deps-security`（PR 編號：未確認）。沒有的話用 `gh pr create --draft --base develop` 建立。
3. 確認 CI（`check`、`audit`）綠燈。只改 `docs/` 的 push 不會觸發 CI；需要補跑用 `gh workflow run ci --ref fix/20261226-deps-security`。
4. `gh pr ready <編號>`，再以 **merge commit** 併進 `develop`（不 squash、不 rebase）。訊息不用 GitHub 預設值：標題 `merge(deps-security): 併入 fix/20261226-deps-security`，內文條列主要變更。

推送與合併前依 `CLAUDE.md` 先取得擁有者同意。

## 6. `develop` → `main`（擁有者另行決定，不在本次範圍）

`main` 還沒有 10 月的相依修補。2026-12-26 查 `git log origin/main..origin/develop`（本分支未併入時）：83 個 commit、8 個合併節點，會一起帶進 `main` 的有：

- SDD `012-stream-resilience`：串流韌性，契約升 asyncapi 1.4.0（新增 `GET /diagnoses/:jobId`）。
- CI 恢復 push 自動觸發、修 flaky 測試。
- UI 四項：零值計數中性色、失敗訊息改繁中、分頁標題／favicon 嚴重告警、處理步驟小標。
- ADR-003 代理裁決覆核、憲章 1.6.1。
- 10/23 相依資安修補（`fix/20261023-deps-security`）。

發布前照 `CLAUDE.md`「`main` 的 release 流程」做（版本號、`CHANGELOG.md`、未修 P1／P2 逐條確認），並先重跑上面的 `git log` 確認清單。

## 7. 注意

原開發機的 repo 主工作區有**未提交**的 `docs/Flow-Gatekeeper-SDD-完整實作指南.md` 與 `CLAUDE.md` 修改，只存在那台機器上。本分支也改了指南，之後在那台拉新版時可能衝突；拉之前先處理這些修改。
