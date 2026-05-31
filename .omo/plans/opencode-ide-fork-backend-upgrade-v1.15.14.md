# opencode-ide-fork: Bundled Backend Upgrade 1.14.18+ide.0 → 1.15.14+ide.0

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bump the bundled `opencode` backend binary that ships inside the OpenCode IDE fork from the current pinned `1.14.18+ide.0` to the latest `dev` HEAD (commit `dcb1546e5`, semantic version `1.15.14`), without breaking any of the IDE's HTTP/SSE integration surface or the shared SQLite database used by IDE/CLI/desktop.

---

## Execution Outcome (v1.15.13 → v1.15.14 pivot)

This plan originally targeted **upstream tag `v1.15.13`** (commit `385cb6944`, dated `2026-05-30T23:40:45Z`). Task 0–7 of the v1.15.13 path executed cleanly:

- `make compile` + `gulp vscode-darwin-arm64` produced a `.app` with the v1.15.13 binary
- Backend HTTP smoke test (`/session/status`, `/event`) returned correct 401 + SSE
- 71/73 unit tests passed (2 pre-existing failures unrelated to backend bump)

**Task 8 (manual QA in the IDE window) failed** with a frontend `UnknownError`. Backend log at `~/.local/share/opencode/log/2026-05-31T144643.log` showed:

```
SQLiteError: duplicate column name: icon_url_override
ALTER TABLE `project` ADD `icon_url_override` text;
```

**Root cause:** The shared SQLite DB `~/.local/share/opencode/opencode.db` (35 GB on this machine) had been previously migrated by the user's system CLI (`opencode --version` = `1.15.14`, installed at `~/.opencode/bin/opencode`). CLI 1.15.14 had already applied 9 migrations beyond what `__drizzle_migrations` tracked, including the `icon_url_override` column. When v1.15.13's bundled backend tried to apply its own migration set, it collided on a column that already existed. Forward-compat break: bundled version < CLI version + shared DB = blocked.

**Investigation findings:**

- HEAD `dcb1546e5` introduces a completely new migration tracker at [`packages/core/src/database/migration.ts`](file:///Users/pingzi/Developer/work/AIGC/opencode/packages/core/src/database/migration.ts) using a new `migration` table (`id TEXT PRIMARY KEY, time_completed INTEGER NOT NULL`) instead of drizzle's `__drizzle_migrations`.
- The new tracker bootstraps by seeding `migration.id` from `__drizzle_migrations.name` on first run, then uses the new table as the source of truth.
- The shared DB on disk already contained a populated `migration` table with all 21 migrations marked completed (including HEAD-only `20260530232709_lovely_romulus`), written by CLI 1.15.14.
- Therefore: **HEAD `dcb1546e5` bundle would see all 21 migrations as completed, skip them all, and boot cleanly**.

**Pivot:** Target switched from `v1.15.13` tag to parent HEAD `dcb1546e5` (semantic `1.15.14+ide.0`). All original Task 0–9 methodology preserved; only the worktree base commit and manifest identity fields changed.

**Final state (verified by post-pivot QA):**

- `.vendored/opencode/bin/opencode`: sha256 `e5da6bd597364ef9ed434f4d1f1e624c6d7d5c904ca91b43e512414229c45868`, size `108722018`
- `build/opencode-backend.json`: `version: 1.15.14+ide.0`, `commit: dcb1546e5f567b3c6c2a018b0a3b0043e0d3ae69`, `commitShort: dcb1546e5`, `builtFrom: 0.0.0-build/v1.15.14-202605311516`, `builtAt: 2026-05-31T08:53:15Z`
- Packaged `.app` at `/Users/pingzi/Developer/work/AIGC/opencode/VSCode-darwin-arm64/OpenCode IDE.app` boots cleanly against the shared 35 GB DB with **zero SQLite errors**
- Backend log shows only pre-existing user-environment warnings (MCP `prompts/list` not implemented on user's `lsp`/`ast_grep` MCPs; 53 duplicate skill names from `~/.agents/skills/` ↔ `~/.config/opencode/skills/`)
- All 6 sidebar QA scenarios passed (sessions list / create / open / agent edit decorations / file watcher / delete)
- Shared DB semantics preserved: `OPENCODE_DISABLE_CHANNEL_DB=1` left in place per fork commit `7ad72f277d4`

**Lessons captured for future bumps:**

1. **Always check CLI version before picking the bundle target.** Rule: `bundled_version >= max(installed CLI version on dev machine, latest upstream release)`. If your CLI is on `dev` channel, target parent HEAD; if your CLI is on a stable tag, target the same tag or higher.
2. **Vanilla tag worktree is reproducible but version-fragile.** When CLI is newer than the tag and they share a DB, the tag bundle WILL crash on migration. Reproducibility loses to functional correctness.
3. **The fork's `OPENCODE_DISABLE_CHANNEL_DB=1` is a deliberate trade-off** (see fork commit `7ad72f277d4` rationale). Don't remove it without first considering whether session-history sharing is intentional for the user. The cost of sharing is the version coupling shown here.
4. **HEAD `dcb1546e5` introduced a new migration system** in `packages/core/src/database/migration.ts`. Future bumps that cross this commit boundary should verify the `migration` table is populated correctly (`SELECT count(*) FROM migration` on the shared DB should match the bundled migration count).

---

**Architecture:** This is a manifest + vendored-binary bump, not a code change. The fork already has the full vendoring pipeline (`make vendor-opencode-backend` + `build/lib/vendor-opencode-backend.js` validator). The validator script auto-rewrites the platform `sha256` when `--rewrite-sha256` + `OPENCODE_BACKEND_ALLOW_REWRITE=1` are set, but it does **NOT** rewrite the manifest's identity fields (`version`, `commit`, `commitShort`, `builtFrom`, `builtAt`) — those must be edited manually in this plan.

**Tech Stack:** bun (parent build), Node.js (validator script), npm + gulp (IDE compile), Electron (packaged app), VSCode smoke harness (mocha-based), VSCode unit-test harness (`npm run test-browser-no-install`).

---

## TL;DR

- Build a fresh `opencode-darwin-arm64` binary at parent-repo tag `v1.15.13` (commit `385cb6944`, dated `2026-05-30T23:40:45Z`).
- Run `make vendor-opencode-backend-dev` in the fork to validate + auto-rewrite `darwin-arm64.sha256` and copy the binary into `.vendored/opencode/bin/opencode`.
- **Manually** edit `build/opencode-backend.json` `version`/`commit`/`commitShort`/`builtFrom`/`builtAt` (the validator does not touch these).
- Discard the **existing uncommitted** sha256 change on `build/opencode-backend.json` (`bff42212…` → `70dc0551…`) before starting — it is a stale rebuild from a prior session that bumped the binary hash without bumping the version metadata. Doing a clean rebuild from `v1.15.13` overwrites both correctly.
- Confirm the fork's HTTP/SSE consumer surface (`/session`, `/session/status`, `/event`, plus 8 whitelisted SSE event types) still matches what the new backend emits.
- Run typecheck + relevant unit tests + a packaged-build manual QA pass through the OpenCode sidebar.
- Other platforms (`darwin-x64`, `linux-x64`, `linux-arm64`, `win32-x64`) stay `null` in the manifest — those slots are CI-filled per `build/opencode-backend.json` header comment. This plan is **darwin-arm64 only**.

**Estimated Effort:** Small (one developer, ~60–90 minutes wall-clock including a packaged-build cycle).
**Critical Path:** parent build → vendor + sha rewrite → manifest metadata edit → integration regression check → typecheck + tests → packaged build → manual QA → commit.

---

## Context

### Current State (as of plan-authoring time)

- **Fork repo** (`opencode-ide-fork`): on `main`, in sync with `origin/main`, head commit `9a85d1322ae`. Has **one uncommitted modified file** (`build/opencode-backend.json`, sha bumped to `70dc0551…` with no other fields changed) and one untracked `samples/opencode-sample-ext/out/` directory.
- **Parent repo** (`opencode`): `packages/opencode/package.json` → `1.15.13`. Tag `v1.15.13` resolves to commit `385cb694419f98103af0e8fc6187ddcbcbb6eecb` (`385cb6944`, dated `2026-05-30T23:40:45Z`).
- **User's installed CLI** (`which opencode`): reports `1.15.14`, which is one patch ahead of the source tree — irrelevant to this plan because we build from the in-repo `packages/opencode`.
- **Currently pinned bundle**: `version: 1.14.18+ide.0`, `commit: e96b9f03a5d087fcb6ba12234a12c51245e859af`, `builtAt: 2026-05-09T11:14:00Z`. Only `darwin-arm64` has a real sha; other four platforms are `null`.

### Integration Surface (already verified compatible)

The fork's only contract with the bundled backend lives in two files:

1. **HTTP endpoints**, consumed by [opencodeSessionsService.ts](file:///Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork/src/vs/workbench/contrib/opencode/browser/opencodeSessionsService.ts):
   - `GET /session`, `POST /session`, `GET /session/status`, `GET|POST /session/{id}/...`, `GET /event` (SSE).
   - All confirmed present in 1.15.13:
     - [`workspace-routing.ts:7-8`](file:///Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/src/server/shared/workspace-routing.ts#L7-L8) (`/session/status`, `/session`).
     - [`groups/session.ts:28`](file:///Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/src/server/routes/instance/httpapi/groups/session.ts#L28) (root `/session`).
     - [`groups/event.ts:8`](file:///Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/src/server/routes/instance/httpapi/groups/event.ts#L8) (`/event`).
     - [`middleware/compression.ts:11`](file:///Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/src/server/routes/instance/httpapi/middleware/compression.ts#L11) (`/event`, `/global/event` excluded from compression).

2. **SSE event-type whitelist**, in [opencodeSessionsSSEParser.ts](file:///Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork/src/vs/workbench/contrib/opencode/common/opencodeSessionsSSEParser.ts):
   - `session.created`, `session.updated`, `session.deleted`, `session.idle`, `session.status` — all still emitted by [`session/status.ts:36-44`](file:///Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/src/session/status.ts#L36-L44) and TUI sync paths.
   - `file.edited` → [`file/index.ts:66`](file:///Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/src/file/index.ts#L66).
   - `file.watcher.updated` → [`file/watcher.ts:26`](file:///Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/src/file/watcher.ts#L26).
   - `message.part.updated` → `cli/cmd/run.ts:655`, `cli/cmd/run/{demo,session-replay,subagent-data}.ts` (still emitted).

Conclusion from pre-flight: the integration surface is **fully backwards compatible** between 1.14.18 and 1.15.13. The upgrade is a runtime-only bump (bug fixes + provider/model fixes + perf), not an API migration.

### What Changes in This Plan

- **Two files modified, no code edits:**
  - `build/opencode-backend.json` — five identity fields + one sha256 value.
  - `.vendored/opencode/bin/opencode` — replaced binary, copied by validator. Tracked? **Check `.gitignore`** in pre-flight (Task 0) before assuming.
- **One plan document added:** this file (already present once Task 0 starts).

### Non-Goals

- **Not bumping platforms other than `darwin-arm64`.** The manifest header comment explicitly says "Non-host sha256 entries are filled by CI runners on each target platform." This plan does not touch CI configuration. Leave `darwin-x64`/`linux-*`/`win32-x64` as `null`; CI will refill them on the next release branch build.
- **Not changing fork code.** No new SSE types, no new HTTP routes, no new tracker behavior.
- **Not running `make install` / replacing `/Applications/OpenCode IDE.app`.** The QA step in this plan uses `make run` (dev launch) plus an optional `make build`; promotion to `/Applications` is a separate operational step the user runs by hand after they're happy.
- **Not bumping the `+ide.0` suffix** unless the user has shipped fork-only changes that warrant a `+ide.1`. As of writing, the only post-`+ide.0` commits in the fork (`9a85d1322` through `7ad72f277` on `main`) are fork-side IDE work, not backend patches, so they do not change the upstream-version identity. Keep the suffix as `+ide.0` to mean "vanilla upstream 1.15.13, no fork-side backend patches." If the user disagrees, they can override in Task 4.

### Risks

- **R1 (low):** Validator script edits only `sha256`. If the engineer forgets Task 4's manual metadata edit, the manifest will report `1.14.18+ide.0` for a binary that is actually `1.15.13`, exactly reproducing the current broken state. Mitigated by making Task 4 a hard checklist item with explicit JSON to paste.
- **R2 (low):** A pre-flight `make vendor-opencode-backend` (non-dev variant) will **fail** with the stale uncommitted manifest sha because the parent dist binary's actual sha (`bf301f80…`, dated May 31) matches neither the committed sha (`bff42212…`) nor the uncommitted local edit (`70dc0551…`). Mitigated by Task 0 explicitly discarding the uncommitted change and Task 2 rebuilding from a clean checkout of `v1.15.13`.
- **R3 (medium):** The current parent dist binary (`packages/opencode/dist/opencode-darwin-arm64/bin/opencode`, sha `bf301f80…`, built May 31) was built from whatever the parent repo HEAD was at the time, **not** necessarily from `v1.15.13`. Reusing it without rebuild is unsafe. Mitigated by Task 2 doing a clean `git checkout v1.15.13` before `bun packages/opencode/script/build.ts`.
- **R4 (low):** Parent repo currently has staged changes (`AM Makefile`, `A packages/opencode/src/bus/bus-event.ts`, `A packages/opencode/src/bus/index.ts`) and untracked directories. We must **not** include those in the bundled binary. Mitigated by Task 2 using a worktree at `v1.15.13` instead of mutating the current parent checkout.
- **R5 (low):** `bun packages/opencode/script/build.ts --single --skip-install` runs only the build half; it does not validate the binary's identity. If the worktree is dirty, the build will silently embed the dirty state. Worktree (R4 mitigation) covers this.

---

## File Map

**Modified (commit-level):**
- `build/opencode-backend.json` — six fields touched: `version`, `commit`, `commitShort`, `builtFrom`, `builtAt`, `platforms.darwin-arm64.sha256`. Optionally `platforms.darwin-arm64.size` if the byte count changed (vendor script does not modify `size`; manual edit required if drifted).

**Generated/regenerated (may or may not be tracked):**
- `.vendored/opencode/bin/opencode` — replaced by `cp` inside the validator.
- `.vendored/opencode/VERSION.json` — overwritten by the validator with the new manifest values.

**Added:**
- `.omo/plans/opencode-ide-fork-backend-upgrade-v1.15.13.md` — this plan.

**Untouched but verified:**
- `src/vs/workbench/contrib/opencode/common/opencodeSessionsSSEParser.ts` — read-only sanity check in Task 5.
- `src/vs/workbench/contrib/opencode/browser/opencodeSessionsService.ts` — read-only sanity check in Task 5.

---

## Task 0: Pre-flight cleanup

**Files:**
- Inspect (no edit): `build/opencode-backend.json` (currently dirty).
- Inspect (no edit): `samples/opencode-sample-ext/out/` (currently untracked, unrelated).

- [ ] **Step 1: Confirm fork branch + cleanliness target**

Run from `opencode-ide-fork`:
```bash
git status --short
```
Expected: exactly one line `" M build/opencode-backend.json"` plus possibly the untracked `samples/opencode-sample-ext/out/` (leave alone — out of scope). If anything else is modified or staged, **STOP** and ask the user before proceeding.

- [ ] **Step 2: Discard the stale uncommitted manifest sha**

The current local edit only flips `darwin-arm64.sha256` from `bff42212…` to `70dc0551…` but leaves `version: 1.14.18+ide.0`. That is the broken state this plan exists to fix; the cleanest approach is to revert and rebuild from a known-good tag.

Run from `opencode-ide-fork`:
```bash
git checkout -- build/opencode-backend.json
git diff --stat build/opencode-backend.json
```
Expected: second command prints nothing (no diff).

- [ ] **Step 3: Check whether `.vendored/` is tracked**

```bash
git check-ignore -v .vendored/opencode/bin/opencode || echo "TRACKED"
```
- If output starts with a `.gitignore:` line → `.vendored/` is ignored; the binary swap in Task 3 is a working-copy-only change and does not need to be committed. Skip Step 4-of-Task-9 ("git add .vendored/").
- If output is `TRACKED` → record this fact in the commit message in Task 9.

- [ ] **Step 4: Confirm parent repo can host a clean `v1.15.13` worktree**

Parent repo currently has staged changes (`AM Makefile` + new `bus/` files). Doing a `git checkout v1.15.13` would either fail (uncommitted edits in the checkout path) or trash the user's WIP. Use `git worktree` instead.

Run from parent repo root (`/Users/pingzi/Developer/work/AIGC/opencode`):
```bash
git worktree list
```
Expected: at minimum the main checkout. No prior `v1.15.13` worktree should exist. If one already exists at the path used in Task 2, either reuse it (verify `git -C <path> describe --exact-match` returns `v1.15.13`) or remove it via `git worktree remove <path>` before proceeding.

- [ ] **Step 5: Commit nothing yet**

This task is read-only + a single `git checkout --`. No commit.

---

## Task 1: Pin the upstream tag

**Files:** none modified. Pure verification.

- [ ] **Step 1: Resolve `v1.15.13` commit metadata**

Run from parent repo (any checkout):
```bash
git rev-parse v1.15.13
git rev-parse --short=9 v1.15.13
git show -s --format='%cI' v1.15.13
node -e "console.log(require('/Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/package.json').version)" 2>/dev/null || git -C /Users/pingzi/Developer/work/AIGC/opencode show v1.15.13:packages/opencode/package.json | node -e "let s='';process.stdin.on('data',d=>s+=d).on('end',()=>console.log(JSON.parse(s).version))"
```
Expected literal output (record these values; Task 4 needs them):
- Full commit: `385cb694419f98103af0e8fc6187ddcbcbb6eecb`
- Short commit: `385cb6944`
- Commit time (ISO 8601 UTC): `2026-05-30T23:40:45Z`
- `package.json` version at that tag: `1.15.13`

If any value disagrees, **STOP** — the tag has been moved or the plan is being executed against a different repo state. Re-run `git fetch --tags` and retry; if still inconsistent, escalate.

- [ ] **Step 2: Decide on the manifest `version` string**

Default: `1.15.13+ide.0` — preserves the `+ide.N` convention introduced by the original bundling plan.

Override condition: if the engineer or user knows of fork-side backend patches applied **on top of** upstream `v1.15.13` (none exist as of plan-authoring time), bump the suffix (`+ide.1`, `+ide.2`, …).

Record the chosen version string. Used verbatim in Task 4.

---

## Task 2: Build the `darwin-arm64` backend binary from `v1.15.13`

**Files:**
- Create: `/tmp/opencode-v1.15.13` (ephemeral worktree; removed in Task 9).
- Produces: `<worktree>/packages/opencode/dist/opencode-darwin-arm64/bin/opencode`.

- [ ] **Step 1: Create a clean worktree pinned to v1.15.13**

Run from parent repo root:
```bash
git worktree add /tmp/opencode-v1.15.13 v1.15.13
git -C /tmp/opencode-v1.15.13 describe --exact-match
```
Expected: second command prints `v1.15.13`. If it prints anything else, the worktree creation silently used a different ref — delete and retry.

- [ ] **Step 2: Install dependencies in the worktree**

Run from the worktree:
```bash
cd /tmp/opencode-v1.15.13
bun install
```
Expected: exits 0. Bun will populate `node_modules/` inside the worktree. (If lockfile checksum mismatches, the worktree is on the wrong commit; abort.)

- [ ] **Step 3: Build the darwin-arm64 standalone binary**

The fork's `vendor-opencode-backend` Makefile target invokes:
```bash
bun packages/opencode/script/build.ts --single --skip-install
```
`--single` builds only the current host platform; `--skip-install` skips the post-build npm install step. Run identically from the worktree root:
```bash
cd /tmp/opencode-v1.15.13
bun packages/opencode/script/build.ts --single --skip-install
```
Expected: produces `packages/opencode/dist/opencode-darwin-arm64/bin/opencode`. Verify:
```bash
ls -la packages/opencode/dist/opencode-darwin-arm64/bin/opencode
file packages/opencode/dist/opencode-darwin-arm64/bin/opencode
```
Expected: file exists, executable, `Mach-O 64-bit executable arm64`.

- [ ] **Step 4: Record the new binary's sha256 and size**

```bash
shasum -a 256 /tmp/opencode-v1.15.13/packages/opencode/dist/opencode-darwin-arm64/bin/opencode
stat -f '%z' /tmp/opencode-v1.15.13/packages/opencode/dist/opencode-darwin-arm64/bin/opencode
```
Record both values. The sha is what Task 3 will validate against (after the validator auto-rewrites the manifest). The size goes into Task 4 if it differs from the current manifest value (`101127328`).

- [ ] **Step 5: Smoke-test the binary**

Confirm the new binary actually runs and reports the right version:
```bash
/tmp/opencode-v1.15.13/packages/opencode/dist/opencode-darwin-arm64/bin/opencode --version
```
Expected: prints `1.15.13` (or `1.15.13` with a build suffix). If it prints anything else, the build picked up wrong state — re-verify the worktree is on the tag.

- [ ] **Step 6: Commit nothing yet**

The worktree is ephemeral; the binary is artifact-only.

---

## Task 3: Vendor the binary into the fork with auto sha-rewrite

**Files:**
- Modify: `build/opencode-backend.json` (validator rewrites `platforms.darwin-arm64.sha256` only).
- Replace: `.vendored/opencode/bin/opencode`.
- Overwrite: `.vendored/opencode/VERSION.json`.

The fork's `vendor-opencode-backend` validator (`build/lib/vendor-opencode-backend.js`) reads `entry.src` (defaulted to `../packages/opencode/dist/opencode-darwin-arm64/bin/opencode`, relative to the manifest), so it expects the freshly built binary to be in the parent repo's `dist/`. Our worktree's `dist/` is at `/tmp/opencode-v1.15.13/packages/opencode/dist/`, **not** at the path the manifest expects.

- [ ] **Step 1: Stage the new binary where the validator looks for it**

The path the validator resolves to is `<fork>/../packages/opencode/dist/opencode-darwin-arm64/bin/opencode` (and as a fallback `<fork>/<manifest-relative>` which resolves identically). That target lives in the parent repo's main checkout, which currently has staged changes. Two safe strategies:

(a) **Copy** the worktree's freshly built binary onto the main-checkout dist path, overwriting whatever stale binary lives there:
```bash
mkdir -p /Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/dist/opencode-darwin-arm64/bin
cp /tmp/opencode-v1.15.13/packages/opencode/dist/opencode-darwin-arm64/bin/opencode \
   /Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/dist/opencode-darwin-arm64/bin/opencode
chmod 755 /Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/dist/opencode-darwin-arm64/bin/opencode
shasum -a 256 /Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/dist/opencode-darwin-arm64/bin/opencode
```
Expected: the recorded sha matches Task 2 Step 4.

(b) Alternative if (a) feels invasive: temporarily edit `entry.src` in the manifest to an absolute path, run the validator, revert `entry.src`. Strongly prefer (a) — fewer moving parts.

- [ ] **Step 2: Run the validator DIRECTLY with sha-rewrite enabled (NOT via `make`)**

**Do NOT** run `make vendor-opencode-backend` or `make vendor-opencode-backend-dev`. Per `Makefile:92-95`, that target's first action is `cd $(REPO) && bun packages/opencode/script/build.ts --single --skip-install`, where `REPO := $(abspath $(ROOT)/..)` resolves to the parent's **main checkout** — currently dirty and **not** on tag `v1.15.13`. That rebuild would overwrite the worktree-built binary Step 1 just staged, defeating the entire purpose of the worktree.

Invoke the validator script directly instead. Run from `opencode-ide-fork`:
```bash
OPENCODE_BACKEND_ALLOW_REWRITE=1 node build/lib/vendor-opencode-backend.js --rewrite-sha256
```
The validator will:
1. Read the manifest, find `darwin-arm64.sha256 = bff42212…` (the committed value, restored by Task 0).
2. Hash the source binary at `packages/opencode/dist/opencode-darwin-arm64/bin/opencode` (which Step 1 just overwrote with the v1.15.13 binary).
3. Rewrite the manifest sha to the new value.
4. Copy the binary to `.vendored/opencode/bin/opencode` (mode `0o755`).
5. Write `.vendored/opencode/VERSION.json` with current `manifest.version`, `manifest.commit`, etc.

Expected stdout:
```
[vendor-opencode-backend] manifest sha256 rewritten for darwin-arm64: bff4221276b0b323bd3d0db9f5805f91f47a5573b29b4531e65f22592dd07668 → <NEW_SHA_FROM_TASK_2>
[vendor-opencode-backend] copied ../packages/opencode/dist/opencode-darwin-arm64/bin/opencode → .vendored/opencode/bin/opencode (sha256 OK, version 1.14.18+ide.0)
```
Note the trailing `version 1.14.18+ide.0` — the validator does **not** know about Task 4 yet; this is expected. The version label will be corrected after Task 4 runs the validator a second time.

- [ ] **Step 3: Verify the vendored binary**

```bash
shasum -a 256 .vendored/opencode/bin/opencode
.vendored/opencode/bin/opencode --version
node -e "console.log(JSON.parse(require('fs').readFileSync('build/opencode-backend.json','utf8')).platforms['darwin-arm64'].sha256)"
```
Expected:
- vendored sha == Task 2 sha.
- `--version` prints `1.15.13`.
- manifest sha now == Task 2 sha (rewrite landed).

- [ ] **Step 4: Commit nothing yet** — metadata fields still wrong.

---

## Task 4: Manually update manifest identity fields

**Files:**
- Modify: `build/opencode-backend.json` — five fields the validator does not touch.

The validator script never edits `version`, `commit`, `commitShort`, `builtFrom`, `builtAt`, or `platforms.<plat>.size`. It only touches `sha256` (per `build/lib/vendor-opencode-backend.js` lines 60-77). Edit by hand.

- [ ] **Step 1: Apply the metadata diff**

Open `build/opencode-backend.json`. Apply exactly these field updates (preserving the rest of the file verbatim — same key order, same whitespace, trailing newline):

| Field | From | To |
|---|---|---|
| `version` | `"1.14.18+ide.0"` | `"1.15.13+ide.0"` (or the override chosen in Task 1 Step 2) |
| `commit` | `"e96b9f03a5d087fcb6ba12234a12c51245e859af"` | `"385cb694419f98103af0e8fc6187ddcbcbb6eecb"` |
| `commitShort` | `"e96b9f03a"` | `"385cb6944"` |
| `builtFrom` | `"0.0.0-build/v1.14.18-202605091114"` | `"v1.15.13"` — use the literal tag string. Rationale: the original `0.0.0-build/<tag>-<timestamp>` format encodes a CI-style nightly build identifier; building from a clean tag worktree, the natural value is the tag itself. If the user prefers preserving the legacy timestamped format, use `"0.0.0-build/v1.15.13-202605302340"` (year-month-day-hour-min from the tag's commit time). |
| `builtAt` | `"2026-05-09T11:14:00Z"` | `"2026-05-30T23:40:45Z"` (the tag's commit time from Task 1 Step 1) |

Also, if Task 2 Step 4's recorded size differs from `101127328`:
| `platforms.darwin-arm64.size` | `101127328` | `<new size>` |

- [ ] **Step 2: Validate JSON parses and re-run the validator (no rewrite)**

```bash
node -e "JSON.parse(require('fs').readFileSync('build/opencode-backend.json','utf8'))"
make vendor-opencode-backend-validate-only
```
Expected:
- First command exits 0 silently.
- `vendor-opencode-backend-validate-only` succeeds with output ending in `(sha256 OK, version 1.15.13+ide.0)`. The validator re-copies the binary (idempotent) and rewrites `.vendored/opencode/VERSION.json` with the new version label.

If `vendor-opencode-backend-validate-only` fails with a sha mismatch, the manual edit accidentally clobbered the sha256 line — revert that field to Task 2's sha and re-run.

- [ ] **Step 3: Verify `.vendored/VERSION.json` reflects the new metadata**

```bash
cat .vendored/opencode/VERSION.json
```
Expected: `version: 1.15.13+ide.0`, `commit: 385cb694…`, `commitShort: 385cb6944`, `builtAt: 2026-05-30T23:40:45Z`, plus a `vendoredAt` timestamp matching when Step 2 ran.

- [ ] **Step 4: Commit nothing yet** — verification still pending.

---

## Task 5: Verify integration surface against the new backend

**Files:** read-only inspection of fork code + parent code.

- [ ] **Step 1: Confirm the SSE event whitelist still matches what the backend emits**

The fork's whitelist (in [`opencodeSessionsSSEParser.ts` lines 7-26](file:///Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork/src/vs/workbench/contrib/opencode/common/opencodeSessionsSSEParser.ts#L7-L26)) lists 8 backend event strings:
- `session.created`, `session.updated`, `session.deleted`, `session.idle`, `session.status`
- `file.edited`, `file.watcher.updated`, `message.part.updated`

For each, grep the worktree at `v1.15.13` to confirm the emitter still exists:
```bash
cd /tmp/opencode-v1.15.13
for evt in session.created session.updated session.deleted session.idle session.status file.edited file.watcher.updated message.part.updated; do
  echo "=== $evt ==="
  rg -n "type:\s*\"$evt\"" packages/opencode/src 2>/dev/null | head -3
done
```
Expected: each event has at least one production-code emitter (i.e. not just `test/` or `README.md`). For reference, the expected hit lines as observed in current `dev`:
- `session.status` → `packages/opencode/src/session/status.ts:36`
- `session.idle` → `packages/opencode/src/session/status.ts:44`
- `file.edited` → `packages/opencode/src/file/index.ts:66`
- `file.watcher.updated` → `packages/opencode/src/file/watcher.ts:26`
- `message.part.updated` → multiple `packages/opencode/src/cli/cmd/run*` files
- `session.created`, `session.updated`, `session.deleted` → emitted via `bus.publish` from session lifecycle code (the type lives in the bus schema). The exact file path may differ on `v1.15.13` vs `dev` due to the bus refactor (`cd93533b1 refactor(bus): migrate BusEvent to Effect Schema`). Acceptable as long as the string literal `"session.created"` (etc.) appears in `packages/opencode/src/` non-test code.

If any event has **zero non-test hits** at the tag, **STOP** — the backend has stopped emitting an event the fork relies on, and the upgrade needs a code-side adjustment (out of scope for this plan).

- [ ] **Step 2: Confirm the HTTP route surface still exists**

```bash
cd /tmp/opencode-v1.15.13
rg -n '"/session/status"|"/session"|"/event"' packages/opencode/src/server | head -10
```
Expected hits include at minimum:
- `packages/opencode/src/server/routes/instance/httpapi/groups/event.ts` — `/event`
- `packages/opencode/src/server/routes/instance/httpapi/groups/session.ts` — `/session`
- `packages/opencode/src/server/shared/workspace-routing.ts` — `/session/status`

If any of those endpoints have been renamed at `v1.15.13`, **STOP** and document the rename — fork code in `opencodeSessionsService.ts` would need updates outside this plan's scope.

- [ ] **Step 3: Smoke `--help` and `serve --help`**

```bash
.vendored/opencode/bin/opencode --help | head -5
.vendored/opencode/bin/opencode serve --help | head -20
```
Expected: both exit 0, `serve --help` lists at minimum `--port`, `--hostname` (or whatever flags the fork's `opencodeServeManager` invokes). Cross-reference fork's invocation in [opencodeServeManager.ts](file:///Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork/src/vs/workbench/contrib/opencode/electron-main/opencodeServeManager.ts) — search for `args.push(` or `spawn(` near the `serve` invocation and confirm every flag passed to the binary is still recognized by the new binary's `--help` output.

- [ ] **Step 4: Commit nothing yet.**

---

## Task 6: Run fork unit tests + typecheck

**Files:** none modified. Pure verification.

- [ ] **Step 1: Typecheck**

Run from `opencode-ide-fork`:
```bash
make typecheck
```
Expected: `tsc --noEmit` exits 0. The bundle bump should not affect TypeScript (no `.d.ts` changes), so any new errors are likely pre-existing — capture the output and confirm none reference files touched by this plan. If new errors surface in `opencodeSessions*` files, the plan needs scope expansion.

- [ ] **Step 2: Run the OpenCode browser-side unit tests**

The fork's tests live under `src/vs/workbench/contrib/opencode/test/`. They run via the VSCode browser unit-test harness (`test/unit/browser/index.js`), invoked by:
```bash
npm run test-browser-no-install -- --run src/vs/workbench/contrib/opencode/test/browser/opencodeSessionsSSEParser.test.ts \
                                       src/vs/workbench/contrib/opencode/test/browser/opencodeSessionsService.test.ts
```
(If `--run` argument syntax is unsupported by the harness, run `npm run test-browser-no-install` without filters and inspect output for the OpenCode-related tests' results — slower but accurate.)

Expected: all OpenCode `test/browser/` tests pass. The most safety-critical ones for this plan:
- `opencodeSessionsSSEParser.test.ts` — covers the event whitelist parsing.
- `opencodeSessionsService.test.ts` — covers HTTP API calls.

If they were previously passing on `1.14.18+ide.0` and now fail on `1.15.13+ide.0`, that's a real regression — capture failing output and reconsider the upgrade (likely an SSE event payload shape changed).

- [ ] **Step 3: Run the electron-main vendor-related tests if applicable**

```bash
npm run test-node -- --grep "opencodeServeManager"
```
(If `--grep` is not supported, just `npm run test-node` and inspect.) Expected: vendor-resolution tests in `test/electron-main/opencodeServeManager.test.ts` and `test/electron-main/spaProxy.test.ts` pass — these exercise the bundled-first resolution logic added by commits `373a530c29e` and `29071af089b`, which is directly affected by Tasks 3–4.

- [ ] **Step 4: Commit nothing yet.**

---

## Task 7: Packaged-build dry run (optional but recommended)

**Files:** none committed. Produces `VSCode-darwin-arm64/OpenCode IDE.app` (in parent repo's build output directory per Makefile).

This task is recommended for any backend bump because the bundled binary path inside the `.app` differs from the dev-launch path (`make run` reads `.vendored/`, packaged build copies it into `Contents/Resources/app/...`). Skipping this task means manual QA in Task 8 can only use `make run`, which does not exercise the codesigning + entitlement path added by commit `872bf5589ae`.

- [ ] **Step 1: Build the `.app` (decomposed; DO NOT use `make build`)**

Per `Makefile:132-137`, `make build` invokes `make vendor-opencode-backend`, which Task 3 already established re-runs the parent-main-checkout rebuild and will overwrite the worktree binary with whatever the parent's dirty HEAD produces — re-introducing the exact problem Task 3 fixed.

Decompose `make build` into its three independent steps, replacing the rebuild step with `vendor-opencode-backend-validate-only` (Makefile line 102; runs the validator without the prefix `bun … build.ts` rebuild). Run from `opencode-ide-fork`:
```bash
make compile
make vendor-opencode-backend-validate-only
bash -lc 'source $HOME/.nvm/nvm.sh && nvm use 22 && NODE_OPTIONS=--max-old-space-size=8192 npx gulp vscode-darwin-arm64'
test -d /Users/pingzi/Developer/work/AIGC/opencode/VSCode-darwin-arm64/"OpenCode IDE.app" && \
  echo ">> Built: $(pwd)/../VSCode-darwin-arm64/OpenCode IDE.app"
```
The three commands mirror what `make build`'s recipe does, minus the binary rebuild that conflicts with Task 2's worktree build. `vendor-opencode-backend-validate-only` re-hashes the dist binary (still the v1.15.13 binary that Task 3 staged), confirms the sha matches the manifest (now correct after Task 3 + Task 4), and re-copies it into `.vendored/`. Then gulp packages the IDE as usual.

Expected:
- `make compile` exits 0.
- `make vendor-opencode-backend-validate-only` prints `(sha256 OK, version 1.15.13+ide.0)`.
- `gulp vscode-darwin-arm64` exits 0, producing `/Users/pingzi/Developer/work/AIGC/opencode/VSCode-darwin-arm64/OpenCode IDE.app/`.
- The final `test -d` line confirms the bundle path exists.

If `gulp vscode-darwin-arm64` rejects because it expects the full `make build` flow, fall back to a one-time Makefile inline override:
```bash
make build OPENCODE_BACKEND_DEV_REWRITE=0
```
plus a pre-step that ensures `packages/opencode/dist/opencode-darwin-arm64/bin/opencode` still equals Task 2's sha **immediately before** `make build` runs (because the prefix rebuild step will silently overwrite it before validator runs). The decomposed approach above is strictly preferred — the fallback exists only as a documented escape hatch.

- [ ] **Step 2: Verify the vendored binary inside the .app**

```bash
APP="/Users/pingzi/Developer/work/AIGC/opencode/VSCode-darwin-arm64/OpenCode IDE.app"
find "$APP" -name opencode -type f | head -5
shasum -a 256 "$APP/Contents/Resources/app/.vendored/opencode/bin/opencode" 2>/dev/null || \
  shasum -a 256 $(find "$APP" -name opencode -type f -path '*/vendored/*' | head -1)
```
Expected: at least one `opencode` binary inside the .app; its sha == Task 2 sha. (Exact relative path inside the .app varies — the discovery via `find` above handles both layouts.)

- [ ] **Step 3: Verify codesigning succeeded (per the hardened-runtime commit)**

```bash
codesign -dvv "$APP/Contents/Resources/app/.vendored/opencode/bin/opencode" 2>&1 | head -10
```
Expected: signed identity present, hardened-runtime flag set. If codesigning failed silently during `gulp vscode-darwin-arm64`, this step catches it. If unsigned, the binary may still run but Gatekeeper will refuse to launch the .app on a clean machine — note as a known issue but do not block the upgrade.

- [ ] **Step 4: Commit nothing yet.**

---

## Task 8: Manual QA pass

**Files:** none modified. Pure runtime verification.

This is the **gate** for declaring the upgrade complete. End-to-end usage of the IDE with the new backend.

- [ ] **Step 1: Launch dev mode**

```bash
make run
```
The script `scripts/code.sh` launches the dev build with hot-reload. Wait for the workbench to be ready (window title shows "OpenCode IDE" or equivalent).

- [ ] **Step 2: Verify the backend started under the new binary**

In the running IDE, open Output panel → select the "OpenCode" channel (or whichever channel `opencodeServeManager` logs to). Expected log entries:
- A line indicating the bundled binary path was preferred: `using bundled opencode at .../vendored/opencode/bin/opencode` (or similar — exact wording from `electron-main/opencodeServeManager.ts`).
- A line indicating the server started: e.g. `opencode serve listening on http://127.0.0.1:<port>`.

In a separate terminal, hit the version endpoint (the actual auth scheme depends on `spaProxy`; the simplest is `curl` against the listening port if no password gate):
```bash
# Find the port from the Output log; example assumes 4096
curl -s http://127.0.0.1:<port>/_/info 2>/dev/null | head -3
```
If a `/version` or `/_/info`-style endpoint exists in 1.15.13, expect it to report `1.15.13` (or the bundled `manifest.version`). If no such endpoint exists, accept the Output-channel log line as confirmation.

- [ ] **Step 3: Exercise the sessions sidebar (the fork's primary integration)**

In the IDE workbench, open the OpenCode sidebar (View → OpenCode, or the sidebar icon). Verify:
1. **Session list loads.** Existing sessions appear under their date groups (Today / Yesterday / This week / Older). No "Backend not running" error banner.
2. **Click a session.** It opens. Status indicator (busy/idle/retry) renders correctly.
3. **Create a new session** (whichever palette command or button the sidebar offers). It appears in the list. The `session.created` SSE event is what drives this — if the list does not auto-update, the SSE pipe is broken.
4. **Trigger an agent edit** in the new session (e.g. ask it to edit a file). Confirm in the Explorer that the edited file gets the agent-modified badge added by commit `b7d9d72c61c`. This exercises `file.edited` + `message.part.updated` SSE end-to-end.
5. **Click the modified file.** Expected: editor auto-reveals to the last hunk + badge transitions to `viewed` (per agent-edit-decorations plan).
6. **Delete a session.** It disappears from the list (driven by `session.deleted`).

If any of (1)–(6) fails in a way that did not fail on `1.14.18+ide.0`, the upgrade introduced a regression — capture the failure mode and rollback (see Task 9 Step 5).

- [ ] **Step 4: Exercise file-watcher trigger**

Outside the IDE, touch a file in the workspace:
```bash
touch /Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork/AGENTS.md
```
Verify in the OpenCode sidebar / decorations that `file.watcher.updated` reaches the frontend (typically observable as a re-render or a debug log).

- [ ] **Step 5: Stop the IDE cleanly**

Quit the IDE via the application menu (not `kill -9`). Verify the spawned `opencode serve` child process exits within a few seconds:
```bash
pgrep -fl 'opencode serve'
```
Expected: no surviving processes after 5 seconds.

- [ ] **Step 6: Commit nothing yet** — QA result still being recorded.

---

## Task 9: Commit and clean up

**Files:**
- Commit: `build/opencode-backend.json`, `.omo/plans/opencode-ide-fork-backend-upgrade-v1.15.13.md`, plus `.vendored/opencode/bin/opencode` + `.vendored/opencode/VERSION.json` **only if** Task 0 Step 3 showed they are tracked.
- Remove: `/tmp/opencode-v1.15.13` worktree.

- [ ] **Step 1: Review the final diff**

```bash
git -C /Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork status --short
git -C /Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork diff build/opencode-backend.json
```
Expected status: at most three or four touched paths:
1. `build/opencode-backend.json` (modified) — six field changes.
2. `.omo/plans/opencode-ide-fork-backend-upgrade-v1.15.13.md` (new).
3. `.vendored/opencode/bin/opencode` (modified — only if tracked).
4. `.vendored/opencode/VERSION.json` (modified — only if tracked).

Untracked `samples/opencode-sample-ext/out/` should remain untracked (unrelated, leave alone).

If any unexpected file appears modified (e.g. accidental `src/...` edit), **STOP** and revert that file before committing.

- [ ] **Step 2: Stage and commit**

```bash
git -C /Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork add \
    build/opencode-backend.json \
    .omo/plans/opencode-ide-fork-backend-upgrade-v1.15.13.md
# If Task 0 Step 3 showed .vendored/ is tracked, also:
# git add .vendored/opencode/bin/opencode .vendored/opencode/VERSION.json
git -C /Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork commit -m "build(opencode): bump bundled backend to v1.15.13

Rebuild from upstream tag v1.15.13 (commit 385cb6944, 2026-05-30T23:40:45Z).
Replaces stale 1.14.18+ide.0 bundle (built 2026-05-09).

Integration surface verified compatible: all 8 SSE event types still emitted
(session.created/updated/deleted/idle/status, file.edited, file.watcher.updated,
message.part.updated); all HTTP routes (/session, /session/status, /event) still
exposed. No fork-side code changes required.

darwin-arm64 only; other platforms remain CI-filled."
```
**Do NOT** push or open a PR — that is a separate, explicit user action.

- [ ] **Step 3: Remove the worktree**

```bash
cd /Users/pingzi/Developer/work/AIGC/opencode
git worktree remove /tmp/opencode-v1.15.13
git worktree list
```
Expected: worktree no longer listed; `/tmp/opencode-v1.15.13` directory is gone.

- [ ] **Step 4: Restore the parent repo's stale dist binary state (best-effort)**

Task 3 Step 1 overwrote `/Users/pingzi/Developer/work/AIGC/opencode/packages/opencode/dist/opencode-darwin-arm64/bin/opencode`. That path is in `.gitignore` (verify: `git -C /Users/pingzi/Developer/work/AIGC/opencode check-ignore packages/opencode/dist/opencode-darwin-arm64/bin/opencode`), so no commit-level damage. But the user's working `dist/` is now a `v1.15.13` build instead of whatever the user originally had — note this in the final summary so they can rebuild from their working state if needed.

- [ ] **Step 5: Rollback procedure (only if Task 8 failed)**

If manual QA revealed a regression that must be rolled back:
```bash
# In opencode-ide-fork:
git checkout HEAD~1 -- build/opencode-backend.json
make vendor-opencode-backend-validate-only  # will fail with sha mismatch — that's the symptom
# Recover the original 1.14.18 binary from anywhere — likely options:
# (a) git stash pop / re-checkout the last known-good .vendored/ if tracked.
# (b) Rebuild from v1.14.18 tag using a worktree, repeat Tasks 2–4 with the old tag.
git -C /Users/pingzi/Developer/work/AIGC/opencode/opencode-ide-fork reset --hard HEAD~1
```
Document the regression in a follow-up issue. The plan stays archived under `.omo/plans/` for reference.

- [ ] **Step 6: Final summary to user**

Report:
- Old backend version → new backend version.
- New sha256, file size.
- Tests run + result.
- QA scenarios exercised in Task 8 + result.
- Whether other platforms still need CI fills (yes — they remain `null` per non-goal).
- Any deviation from the plan (e.g. metadata field overrides chosen in Task 4).

---

## Acceptance Criteria

The upgrade is **DONE** when ALL of:

1. `build/opencode-backend.json` reports `version: 1.15.13+ide.0` (or chosen override), `commit: 385cb694419f98103af0e8fc6187ddcbcbb6eecb`, and `platforms.darwin-arm64.sha256` matches the sha of the binary built from the worktree at `v1.15.13`.
2. `.vendored/opencode/bin/opencode --version` prints `1.15.13`.
3. `make vendor-opencode-backend-validate-only` exits 0 (no sha mismatch, no rewrite needed).
4. `make typecheck` exits 0 with no new errors introduced.
5. The OpenCode `test/browser/*.test.ts` suite passes (`opencodeSessionsSSEParser.test.ts`, `opencodeSessionsService.test.ts` at minimum).
6. The OpenCode `test/electron-main/*.test.ts` suite passes (`opencodeServeManager.test.ts`, `spaProxy.test.ts`).
7. `make run`-launched IDE successfully: loads sessions sidebar, creates/deletes sessions, receives `file.edited`/`message.part.updated` events, agent-edit decorations render and clear.
8. The upgrade is committed as a single conventional commit `build(opencode): bump bundled backend to v1.15.13`.
9. The ephemeral worktree at `/tmp/opencode-v1.15.13` is removed.
10. Other platforms (`darwin-x64`, `linux-x64`, `linux-arm64`, `win32-x64`) remain `null` in the manifest — CI handles those out of band.
