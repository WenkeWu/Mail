---
title: 部署 Runbook（gate→commit→migration→API→Pages→驗證）
status: 現況
updated: 2026-12-04
read-when: 要部署／上線／發版，或要確認線上版本是不是最新時（含常見坑與回滾）
---

# AtWhoMail 部署（Mail → Cloudflare）

## 什麼時候用

- 使用者要求「部署／上線／發版」
- 改了 `packages/api` 或 `web/` 之後要讓 production 生效
- 要確認「線上跑的是不是最新的 commit／bundle」

**不要用**於：單純改文件、只跑測試、或只是要讀線上狀態（直接 curl 即可）。

## 30 秒事實

| 項目 | 值 |
|---|---|
| git root | `D:\Mail`（**PUBLIC repo** `WenKeWu/Mail`）|
| 程式 | `D:\Mail\Atwhomail`（pnpm workspace）|
| API Worker | `atwhomail-api`（入口 `https://atwhomail-api.ulhome.workers.dev`，別名 `https://auth.atwho.org`）|
| 前端 Pages | `atwhomail-web` → `app.atwho.org`／`mail.atwho.org` |
| D1 | `mail-d1` |
| 固定順序 | **commit → migration → API → 前端 → 驗證**（N10：migration 由 owner／授權助手執行）|

## 步驟

### 0. 前置檢查（每次都做，30 秒）

```bash
cd D:/Mail
git branch --show-current          # 必須確認在哪條分支！
git status --porcelain | head -20  # 有沒有別人的未提交變更
```

> ⚠️ **這個工作目錄可能同時被其他 agent（Claude Code）使用**。若 `git branch` 不是你要的分支，或有不屬於你的變更 → **先停下回報**，不要 `git add -A`。

### 1. Gate（全部要綠）

```bash
cd D:/Mail/Atwhomail
pnpm test          # 目前基準 606 passed（workerd 474 + web DOM 132）
pnpm lint          # 8/8 typecheck
pnpm build         # 8/8
pnpm secret:scan   # PUBLIC repo，push 前必跑
```

任一失敗 → 修好再繼續，**不要**用 `--no-verify` 或略過。

### 2. Commit + push

```bash
cd D:/Mail
git add <明確路徑>            # 不要 git add -A
git -c core.safecrlf=false commit -m "<type>(mail): <一句話>"
git push origin main
git log --oneline -1
```

### 3. Migration（有 `migrations/*.sql` 新增時才做）

```bash
cd D:/Mail/Atwhomail
pnpm --filter @atwhomail/api exec wrangler d1 migrations apply mail-d1 --remote
```

- **需要 PTY**：會問 `Ok to proceed? (y/N)` → 送 `y`。
- 驗證：查 `d1_migrations` 的 `applied_at`，並用 `--command "SELECT ..."` 抽查資料是否被正確改寫。
- Migration 只新增檔案、只做加法；不要改既有檔案的語意。

### 4. 部署 API

```bash
cd D:/Mail/Atwhomail
pnpm deploy:api            # = pnpm --filter @atwhomail/api run deploy
```

記下輸出裡的 **Current Version ID**（例：`32411b6b`），回報時要寫。

### 5. 部署前端（Pages）

```bash
cd D:/Mail/Atwhomail/web
VITE_API_BASE=https://atwhomail-api.ulhome.workers.dev pnpm build
pnpm exec wrangler pages deploy dist --project-name atwhomail-web --branch main
```

記下 **Deployment ID**（例：`d3e46160`）。

### 6. 線上驗證（必做，不要只看部署指令的成功訊息）

```bash
# ① 前端 bundle 是否換了
curl -s https://app.atwho.org/ | grep -o 'index-[A-Za-z0-9_-]*\.js' | head -1
# ② 用「剛剛抓到的檔名」抓內容（不要用對話裡記得的舊檔名！）
curl -s https://app.atwho.org/assets/<剛剛的檔名> | grep -c '<本次新增的字串>'
# ③ API 是否活著
curl -s https://atwhomail-api.ulhome.workers.dev/api/geo
```

Worker 腳本內容可從 Cloudflare API 取得再 grep（確認新程式碼真的上線）：

```bash
curl -s -H "Authorization: Bearer $(cat ~/.atwhomail-cf-token)" \
  "https://api.cloudflare.com/client/v4/accounts/533a594f9db29a17a751d43a40703992/workers/scripts/atwhomail-api" \
  -o /tmp/api.js && grep -c '<本次關鍵字>' /tmp/api.js
```

### 7. 更新文件（強制）

- `docs/31-handoff.md`：加一列（功能、commit、API 版本、Pages 版本、migration 時間）
- 受影響的 `docs/NN-*.md`：更新 front-matter 的 `updated`
- `node scripts/docs-index.mjs`（**pre-commit hook 會擋**：INDEX 落後或未 staged 就不能 commit）

## 踩過的坑（照這個避開）

| 坑 | 症狀 | 解法 |
|---|---|---|
| 誤判線上版本 | grep 了對話裡記得的舊 bundle 檔名 → 得到錯誤結論 | **每次**重新 `curl` 首頁取當前檔名再抓 |
| 分支被切走 | commit 落到 `feat/xxx` 而不是 `main` | commit 前 `git branch --show-current`；已在錯分支時用 `git push origin <sha>:main`（fast-forward，不動工作樹）|
| Pages CDN 延遲 | 部署成功但 curl 仍拿到舊 bundle | 等 10–30 秒重試 |
| `wrangler d1 --remote` 7403 | 偶發連線錯誤 | 直接重試一次 |
| migration 卡住 | 沒有 TTY 不會送出 `y` | 用 `pty=true` 背景執行，再 `submit("y")` |
| D1 參數上限 | `IN (...)` 超過 100 個參數報錯 | id 分塊 ≤90 個 |
| 刪信順序錯誤 | FK 約束失敗 | `form_responses` → `form_instances` → `attachments` → `messages` |
| git-bash 路徑 | `git -C /d/...`、`node /d/...` 失敗 | 用 `D:/...` 形式 |
| 內嵌 `$(...)` 被擋 | 指令解析失敗 | 拆成兩步，不要嵌套命令替換 |
| 誤觸 Access | 用 `mail.atwho.org` 測 API | 公開端點走 `app.atwho.org`；管理端點需 Access JWT（`aud=mail`）|

## 回滾

| 層 | 做法 |
|---|---|
| 前端 | `wrangler pages deployment list` 找上一個 deployment → 在 Dashboard「Rollback」 |
| API | `wrangler rollback --name atwhomail-api`（或 `wrangler deployments list` 選版本）|
| Migration | **不自動回滾**；以新增一支反向 migration 處理，並先 `SELECT` 確認影響筆數 |

## 回報格式（照這個寫，使用者要一眼看到重點）

```
commit <sha>（<一句話>）
migration：<檔名> @ <UTC 時間>（或「無」）
API：<Version ID>
Pages：<Deployment ID>，線上 bundle=index-xxxx.js
驗證：<curl 結果／grep 命中數>
gate：test <n> passed／lint 8/8／build 8/8／secret:scan 乾淨
```
