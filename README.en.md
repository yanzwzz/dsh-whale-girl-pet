# 🐋 dsh-whale-girl-pet — DeepSeek-chan Desktop Pet

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/platform-DeepSeek%20Harness%20Web-8A2BE2">
  <img alt="version" src="https://img.shields.io/npm/v/dsh-whale-girl-pet?label=npm&color=blue">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-orange">
  <img alt="assets" src="https://img.shields.io/badge/assets-46%2B%20animations-ff69b4">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/yanzwzz/dsh-whale-girl-pet/main/assets/preview/preview-idle.gif" width="150" alt="idle">
  <img src="https://raw.githubusercontent.com/yanzwzz/dsh-whale-girl-pet/main/assets/preview/preview-work.gif" width="150" alt="working">
  <img src="https://raw.githubusercontent.com/yanzwzz/dsh-whale-girl-pet/main/assets/preview/preview-done.gif" width="150" alt="celebrating">
</p>

> A chibi blue-haired whale-girl maid ("DeepSeek-chan") living in the bottom-right corner of your [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) Web UI. She types along while you work, slacks off when you do, celebrates when tasks finish — and can report today's token usage & cost, check tomorrow's weather, or eat a "TOKEN" fish snack.

---

## ✨ Features

### 🖥️ Work chain (accompanies your agent)
| Moment | Animation |
|--------|-----------|
| 🟢 Start | "Start working": summons a floating desk → types standing |
| 🔄 Working loop | "Working hard / Slacking / Thinking / Caught slacking", rotates every 10.5s |
| 🎉 Finish | "End of work": stretch → victory "V" |
| 😤 Click while busy | "Interrupted at work": startled → annoyed → back to typing |
| ⏰ Long task | "Checking watch": sighs at the clock (threshold configurable) |

### 📊 Per-task completion bubble
Multi-line report at the end of every task, with the cost split into **cache hit / cache miss / output**:
```
Task done!
Duration 2m35s
Tokens 1.2M
Cost ≈¥3.21
· cache hit ≈¥0.28
· cache miss ≈¥0.02
· output ≈¥2.91
```
- Estimated from official DeepSeek pricing, priced **per usage event by its own timestamp**, so a task spanning a price change or a peak/off-peak boundary still adds up
- Peak/off-peak: weekdays 9:00-12:00 / 14:00-18:00 Beijing time are peak (2x the off-peak price); **weekends and Chinese public holidays are off-peak all day** (`CN_STATUTORY_HOLIDAYS` in `lib/usage.js`, extended yearly from the State Council notice)
- **Flash series repriced from 2026-09-10 12:00 Beijing**: off-peak 0.02 / 1 / 4 CNY per million tokens, peak 2x; pro unchanged
- Cache writes are billed at the cache-miss price (matching `prompt_cache_miss_tokens`)
- Includes subagent sessions

### 📈 Usage dashboard · cost by time (📊 button)
The fourth button beside the pet opens a **hand-written inline SVG dashboard (zero chart dependencies)** that answers "when did the money go?".

**Two views × two metrics**

| | Today by hour | Last N days |
|---|---|---|
| X axis | Each **Beijing hour** of today so far | The last N **Beijing days** (N configurable 1–30) |
| Y axis | Cost / tokens for that hour | Cost / tokens for that day |
| Toggle | "cost ↔ tokens", plus a "⟳" refresh | same |

**How to read it**

- **Stacked bars**: each bar splits into cache hit (blue) / cache miss (orange) / output (purple) → see at a glance whether a period was input-heavy or output-heavy
- **Structured scale**: 4 Y-axis ticks + gridlines; value labels only on the tallest few bars plus the current one (all bars when ≤12 in token view)
- **Peak band**: peak-rate hours (rate ×2) get an orange background band, so bar colour is free to encode the three buckets
- **Current period** is outlined
- Hover any bar for a full tooltip: cost, tokens, per-bucket amounts, calls, peak/off-peak

**Summary cards (5)**

`Last 24h` · `Today` · **`Average`** · `Input` · `Output`

- **Average** reads "avg per hour ¥0.14 / avg per day ¥6.84" and follows the current view and metric; it averages exactly the bars on screen
- **Cache hit rate** uses the prompt-side formula `cacheRead / (input + cacheWrite + cacheRead)`
- Each card carries a sub-line with tokens, call count or output cost

**Placing the panel**

- Default size **720×480**, default position **centered in the viewport** (shrinks to `viewport − 24` on small windows)
- **Drag the header** to move it, **drag the bottom-right corner** to resize (from 300×200)
- Position and size persist in `localStorage`; **double-click the header** to reset to the default size and centered position
- The stored layout is versioned, so changing the defaults invalidates old memory instead of being shadowed by it

**Where the numbers come from**

- **Live**: the host folds `ctx.on('session/event')` incrementally — O(1) per event, no polling, no disk writes
- **History**: at boot the plugin backfills persisted sessions via `sessionPersistence` (so this morning survives a restart); the panel footer reports how many sessions/events were scanned
- **Deduplication**: both paths share a per-session seen-seq set plus a call identity (`message.id` / seq), so order never double-counts; retries are billed as two calls
- A failed backfill only degrades to "this run only" and says so in the panel footer
- Read-only endpoint: `GET /api/whale-pet/usage` (optional `?hours=1..24&days=1..30`), `no-store`, ~10 KB

**Robustness**: the portal container is validated by `portalContainer()` (falls back to inline rendering, avoiding React `#200`, which would otherwise take down the whole `shell.overlay` entry), and the dashboard sits inside an error boundary.

### 💰 Balance & today's usage (💰 button)
Account balance + today's tokens + today's cost (peak/off-peak split, plus the hit/miss/output breakdown), via the official balance API.

> **Account sign-in works too**: with `DEEPSEEK_API_KEY` set it uses the official `api.deepseek.com/user/balance` endpoint (unchanged); with **no key, or a key that fails (401/network error), it falls back to the DSH-signed-in DeepSeek account** through `ctx.deepseekAccount.getBalance()` (topped-up + granted wallet balances). So DSH with account sign-in and no API key still shows a balance; when neither path works the bubble says both key and account are missing.

> **"Today's cost" is an internal estimate that includes subagent sessions and pre-restart history**: it comes from the time-bucketed ledger (live folding across **all** sessions plus an on-demand back-scan of persisted sessions), not from "whatever sessions happen to be live". So subagent spend and anything already spent earlier today before a restart are both counted.

### 💴 Session cost pill (under the composer)
A cost pill next to the shipped token-usage pill shows the session's running cost; click it for the **cache hit / cache miss / output** breakdown, the peak vs off-peak totals, the priced-call count, and a live peak/off-peak badge. It shares one pricing kernel (`lib/usage.js`) and the `whalePetCost` projection with the task bubble and the balance button.

> **The amount includes sub-sessions.** DSH's `whalePetCost` projection folds **this session's own log only**, and a subagent is a separate session, so the projection alone would miss it. The host half walks the session tree (`parentSession` lineage from `sessionPersistence`), sums every descendant, and serves it over `GET /api/whale-pet/subtree-cost`; the pill adds it to the total and the detail dialog lists a "Sub-sessions" row.

> Since DSH **0.1.6-alpha.2** the shipped composer dock is a horizontal flex row (shipped stats pill + **context-occupancy meter** + this cost pill, `gap:12px`). The cost entry is declared as an ordinary inline flex item: the dock owns the gap and the vertical centering. On older DSH builds it degrades to its own centered row instead of overlapping the shipped row.

### 💴 Turn cost pill (each reply's action row)
Next to the shipped "Usage X tok" pill, a "Cost ≈¥x.xx" pill shows **this turn's** cache-hit / cache-miss / output amounts plus its peak/off-peak split, read from the same `whalePetCost` projection (`byTurn`). Subagents dispatched during that turn are attributed to it by their session's creation time (and listed as a "Sub-sessions" row too).

### ☁️ Tomorrow's weather (☁️ button)
Tomorrow-first forecast; supports Chinese city names / auto-locate; **WWO codes mapped to Chinese locally** (wttr.in returns WWO three-digit codes: 113 clear, 116 partly cloudy, 122 overcast).

> The host half calls wttr.in with Node's `fetch` — **no shell involved**, so Windows / Linux / macOS behave identically and no network sandbox policy is needed (since 0.3.6).

### 🍪 Feeding
Eats a "TOKEN" fish snack (30s cooldown). Click / double-click / drag each have dedicated animations.

### 😴 Sleep system
Auto-sleeps after 5 idle minutes (fall asleep → sleeping loop → woken up).

### 🕐 Time-aware
- 8:00–10:00 groggy · 12:00 lunch box (once/day) · 23:00–3:00 dozing off

### ⚙️ Settings panel (DSH Settings → Pet Config)
Pomodoro (interval adjustable) · late-night care · random chatter · **roam toggle** · **button group (left / right / off)** · **two bubble switches (notices / work output)** · **dashboard history backfill** · **dashboard window days** · long-task threshold · weather city. All live, persisted to `settings.yaml`.

### 🎨 46+ transparent animations

> Safari cannot decode the alpha channel of VP9 WebM and paints transparent areas black.
> Safari uses the matching 260×260 animated WebP asset (which preserves alpha) as the
> visual layer while the WebM remains the playback clock; Chrome, Edge and Firefox keep the
> native WebM alpha path.
All transparent WebM (VP9 alpha), double-buffered crossfade with zero blank frames, unified ground alignment, `prefers-reduced-motion` friendly.

---

## 📦 Install

```sh
dsh plugin --profile web add dsh-whale-girl-pet
# or from a tarball
dsh plugin --profile web add dsh-whale-girl-pet-0.3.0.tgz
```

Restart `dsh web` and refresh the browser — the pet appears bottom-right.

> **⚠️ Restarting `dsh web` is required after any change under `lib/`**: DSH loads a plugin's browser half into memory at boot rather than reading it from disk per request, so refreshing the page alone will not pick up new code (host routes and pricing behave the same way).

> **🧩 Compatibility (0.3.13)**: supports **DSH 0.2.0-rc.1–0.4.x** (`engines.dsh` and DSH `peerDependencies` are `^0.2.0-rc.1 || ^0.3.0-rc.1 || ^0.4.0-alpha.1`; the running 0.4.0-alpha.1 passes the preflight and self-check). DSH 0.3.0 makes WebServer routes require authentication by default; this release also declares `auth: 'required'` explicitly on all seven routes. DSH 0.2.x still uses Connection's `requestRejection`, and `connection` is now in `inject` (fixes [issue #16](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/16)). Host APIs were checked against the 0.3.0-rc.2 source, and the client slot registrations are unchanged; this resolves the DSH 0.3.0 bundle rejection in [issue #22](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/22)/[issue #24](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/24).
>
> **Historical verification (0.3.4)**: verified against **DSH 0.1.7-alpha.1** on an isolated instance (`apply()` activates, `/pet/*` and every `/api/whale-pet/*` route returns 200, and in a real browser the pet renders with both cost pills, correct work/stop animation transitions and zero console errors). What this release adapts is that version changing three service contracts at once.
>
> **✅ Additional verification (0.3.5): DSH 0.2.0-rc.1 needs no code change.** Between 0.1.7-alpha.1 and 0.2.0-rc.1 the services this plugin actually consumes (`dsh-settings`, `dsh-session-projection`, `dsh-jobs`, `dsh-host-webserver`, `dsh-home-paths`, `dsh-session-persistence`, `dsh-shell`, `dsh-sandbox`, `client-locale`, `client-ui-slots`) have **zero source changes** (only README.i18n and package.json churn); the `agent/status` and `session/event` names and the `/plugins/<entryId>/client.js` bundle contract are unchanged; config fields such as `mode`/`headless`/`executablePath` are unchanged. The full self-check (32 checks) passes against the 0.2.0-rc.1 checkout, so this round only realigns the `peerDependencies` DSH range to `^0.2.0-rc.1`.
>
> **⚠️ Three 0.1.7 breaking changes (0.3.2 and older stop working entirely on 0.1.7)**:
> 1. **`dsh-settings`**: `SettingsProvider` became `SettingsForms`, and `ctx.settings.register()` / `ctx.settings.get()` were **removed**;
> 2. **`dsh-jobs`**: **`ctx.jobs.onJobDone()` was removed**, replaced by `ctx.jobs.events.subscribe(filter, listener)` with a `settled` event (carrying the `job` projection and `cause`);
> 3. **`dsh-shell`**: **`run(spec)` became `execute(spec)`**, and `execute()` returns a process handle — the full foreground result needs `await handle.result()`.
>
> Any of them throwing inside `apply()` makes DSH mark the entry **"did not activate"** — the symptom is **the pet disappearing entirely** (the browser half does not mount either). 0.3.3 adapts to all three (settings on the profile-form model with `.volatile()` fields and unwrapped `ctx.fiber.config`; jobs on the event stream with an old-API fallback; shell accepting both `execute()` and `run()`), and **isolates every optional feature's assembly**: a single future API drift now only drops that one feature (with a warn log) instead of removing the pet from the page.
> `package.json` now declares the supported range in both `engines.dsh` and the DSH `peerDependencies` (`^0.2.0-rc.1 || ^0.3.0-rc.1 || ^0.4.0-alpha.1`): `engines.dsh` wins when present, older DSH versions still read the peers. npm/pnpm semver only counts a prerelease as satisfying a range when some comparator names a prerelease of the **same patch**, so each new DSH prerelease line also needs this range refreshed. **From DSH 0.2.0 on, an unsatisfied range is refused**: the runtime runs a compatibility preflight before startup and refuses to load the bundle (`skipping profile bundle`, the pet never appears). Move the range onto the current version line (or grant a temporary exact-version exemption).
> To re-run the compatibility self-check after an upgrade (**the source workspace ships `scripts/`; the npm tarball does not**): `cd D:\deepseek-harness && node --import tsx/esm "<source workspace>\dsh-whale-pet\scripts\verify-dsh-0.1.7.mjs"` (manifest compatibility with the running DSH, settings API shape, `apply()` activation, full `inject` coverage including `connection`, zero skipped features, all seven routes, route `auth: 'required'`, sub-session billing end to end, volatile unwrapping, the `/state` authority flag, the jobs event stream, and the weather/balance paths no longer calling shell).

---

## ⚙️ Configuration

See DSH Settings → "Pet Config" (all options live, written into the profile patch on the next save):

> **Where settings live changed in DSH ≥ 0.1.7**: 0.1.6 and older wrote a `whale-pet:` section in `$DSH_HOME/settings.yaml`; 0.1.7 writes into the **profile patch** (`$DSH_HOME/profiles/<profile>/cordis.patch.yml`) as the `config` of this plugin's entry. On upgrade DSH renames the old `settings.yaml` to `settings.yaml.imported`, and third-party sections are not imported automatically — move them by hand:
>
> ```yaml
> # ~/.dsh/profiles/web/cordis.patch.yml
> - id: pet
>   config:
>     city: 济南
>     roam: false
> ```

| Option | Description | Default |
|--------|-------------|---------|
| Pomodoro | Remind to rest every N minutes | on / 25 min |
| Late-night care | 23:00-05:00 reminder every 20 min | on |
| Random chatter | Random DS memes | on |
| Roam | Disable random wandering | on |
| Button group (☁️💰🍪📊) | Left / right of the pet, or **off** for the whole strip (the pet, cost pills, tab badge and chime keep working; flip it back on any time) | left |
| Notice bubbles | Master switch for the bubbles above her head: completion/failure, welcome-back summary, weather/balance/feed results, pomodoro/late-night care/random chatter. Display only — animations, tab badge and chime are unaffected | on |
| Work-output bubble | The typing bubble showing what the agent is doing while it works. Off = animation only; completion notices are unaffected | on |
| Dashboard history backfill | Off = only count this run | on |
| Dashboard window days | Days kept in the daily trend | 7 |
| Long-task threshold | Warn after N minutes | 10 min |
| Weather city | Empty = auto-locate | — |
| Cost display: session pill | The "cost ≈¥x.xx" pill below the composer (switch off when dsh-cost-meter covers it) | on |
| Cost display: turn pill | Per-turn cost on each reply's action row | on |
| Cost display: bubble cost | Cost + three buckets in the task-complete bubble (time/tokens stay) | on |
| Cost display: 💰 button | Balance + today's cost bubble (overlaps cost-meter's balance/today) | on |
| Cost display: 📊 dashboard | Hourly/daily cost dashboard | on |
| Size | Pet size in px; type a number or drag the edit frame; the ☁️💰🍪📊 buttons scale with it (12–72px, still the original 38px at the default size) | 260 (40–400) |
| Position X / Y | Pixel coordinates of the pet's **box top-left** from the viewport top-left; both filled = pinned position, empty / "reset to corner" = follow the corner below and stay responsive | unset (follows the corner) |
| Default corner | Which corner to hug while no pinned position is set (bottom-right / bottom-left) | bottom-right |
| Hide pet | Collapses the pet body and puts her **peeking from the browser edge** instead (`assets/thumb/peek-edge.png`; her size still follows the Size setting, and the edge follows the corner setting — with a pinned position the nearer edge wins). **Dragging her to the left/right screen edge also hides her into that peek** (the side is detected and **she stops at the height you released**, both remembered so a restart neither flips sides nor drops her back to the bottom). Playback pauses, no roaming, no click response, and **clicking her brings her back**; the ☁️💰🍪📊 buttons, cost pills, tab badge and chime keep working, and **notification bubbles keep appearing** (completion/failure, the welcome-back summary, and weather/balance/feed results all pop on the inner side — only the "working" typing bubble stays hidden; with the Notice bubbles switch off, none of them appear) | shown |

> **Adjusting position and size** ([issue #10](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/10)): under "Pet Config → Pet & Appearance → Position & Size" you can type the numbers and hit **Apply**, or hit **Drag to adjust position & size** — the settings panel closes itself and a dashed edit frame appears around the pet: drag the frame to move, drag a corner to resize (square, opposite corner pinned), with a toolbar showing `size · X · Y` live. **Save** writes the settings (effective immediately, kept across refresh/restart); **Cancel** or **Esc** reverts. The toolbar buttons are plain **text** with inline styles — `✓`/`✗` are missing from some font stacks (the buttons would render blank), and inline styles keep the labels visible even if the injected CSS has not taken effect.
>
> Units: X/Y are the viewport pixel coordinates of the **visible box's top-left** (not the pet's centre, and without the feet-alignment offset), so "where the frame is = the number you typed = where the pet is". "Use current position" fills in the pet's present coordinates; when a stored coordinate falls outside a shrunken window the pet is clamped back into view (it never leaves the screen) and the next Apply stores the clamped value. To change only the size without pinning the position, **leave the X/Y fields untouched** and hit Apply — the pet keeps following the corner and resizing with the window.

> **Coexisting with dsh-cost-meter**: the two plugins overlap on session cost, today's cost, balance and peak/off-peak hours (cost-meter additionally has budgets, coding-plan quotas and price sync, which we do not). Since 0.3.6 **every place we display cost has its own switch** (last five rows, all on by default). Switching one off only hides that surface — the cost projection, the hourly ledger and all `/api/whale-pet/*` routes keep counting, and it can be switched back at any time. Our session projection key is also `whalePetCost` now, so it no longer collides with their `costUsage` ([issue #1](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/1)).

---

## 🎞️ Animation catalog (46+)

- **Idle/random**: breathing idle, look-around, humming, stretch, Rubik's cube, desk tap, squat, yawn, toy car, bubbles, maid curtsey, startled, jump-grab, 360° spin, snack theft, gaming tantrum, tail slap, doze-jolt, token theft, sneeze, bubble tea, sweeping, blank sign, "Not a fat whale" sign, gaming…
- **Work**: start working, working hard, slacking, thinking, caught slacking, end of work, interrupted, watch check
- **Sleep**: fall asleep, sleeping loop, wake up
- **Time-aware**: groggy, lunch box, dozing
- **Buttons**: weather, wallet, fish snack, watch sigh
- **Interaction**: click responses ×3, drag, head pat (double-click)

> The laptop carries a whale-silhouette logo; work-chain animations are generated in one session for consistency.

---

## 📝 Changelog

### 0.3.13
- **🧩 DSH 0.4.0-alpha.1 compatibility**: appended `|| ^0.4.0-alpha.1` to `engines.dsh` and the five DSH `peerDependencies`; no runtime logic changed. The upgrade guides for `v0.3.0-rc.4` (13 items) and `v0.4.0-alpha.1` (11 items) have no matching break. The DSH compatibility preflight, all 175 `npm test` checks, and `scripts/verify-dsh-0.1.7.mjs` pass; on a live 0.4.0-alpha.1 profile the host `pet` entry and all four client slot occupants are active.

### 0.3.12
- **🧩 DSH 0.3.0 compatibility**: `engines.dsh` and DSH `peerDependencies` are now `^0.2.0-rc.1 || ^0.3.0-rc.1` (covering 0.2.x and 0.3.0-rc.1+; the running 0.3.0-rc.2 passes the preflight), and the `react` peer is `^18.2.0 || ^19.0.0`. Fixes [issue #22](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/22) and [issue #24](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/24), where upgrading to DSH 0.3.0 caused the bundle to be rejected as `incompatible-version` and the pet to disappear. Host APIs (settings, session projections, sessions/sessionPersistence, jobs, events, agents, webServer, and the rest) and the client slot contract were checked against the 0.3.0-rc.2 source.
- **🔒 Host-route auth fix ([issue #16](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/16))**: `inject` now includes `connection`, so `connection.requestRejection` is actually resolved on DSH 0.2.x (previously `ctx.get('connection')` was always undefined in the plugin's isolate and the guard was always null). All seven routes also declare `auth: 'required'`; DSH 0.3.0+ enforces it in the WebServer through the authentication-token provider. `SECURITY.md`, type declarations and the self-check script were updated; `scripts/verify-dsh-0.1.7.mjs` now asserts manifest compatibility, `connection` in `inject`, and route `auth` declarations.
- **🧪 Tests**: all 175 `npm test` checks pass; the self-check passes.

### 0.3.11
- **🎛️ Three-state button group + two bubble switches (from [PR #15](https://github.com/yanzwzz/dsh-whale-girl-pet/pull/15), thanks @lengqiuqiuqiu)**: `buttonSide` grows from `left/right` to `left/right/off` (same field, existing configs keep working; invalid values normalise to `left`). With `off`, the whole ☁️💰🍪📊 stack is not rendered while the pet, cost pills, tab badge and chime keep working. The head bubble is split into **`bubbleNotice`** (completion/failure, welcome-back summary, weather/balance/feed results, pomodoro and the like) and **`bubbleWork`** (the typing work-output bubble), both default on. The three display switches now subscribe to the settings snapshot for immediate effect (no re-render when unchanged), collapse in-flight bubbles/dashboard on turn-off, and resume typing when turned back on while the agent is working.
- **💰 Balance works with account sign-in too**: when no `DEEPSEEK_API_KEY` is configured (or the key fails with 401/network), `/api/whale-balance` falls back to the DSH-signed-in account's Platform wallets via `ctx.deepseekAccount.getBalance()` (topped-up + granted). A working key keeps the exact old behaviour; when neither path works the bubble mentions both.
- **🔒 Host-route authentication (security fix)**: every route (`/api/whale-*`, `/api/whale-balance`, `/pet/*`) now starts with `ctx.connection.requestRejection(req)` — DSH Connection's Host/Origin fence blocks DNS rebinding and cross-site requests, and the browser login cookie authenticates the caller (401/403). Previously these routes lived outside DSH's authentication (balance/usage readable and settings writable without a token). The settings POST additionally requires `application/json` (415) and a valid ops shape (400); `SECURITY.md` documents the model. *(Corrected in 0.3.12: `connection` was missing from `inject`, so this guard never resolved on DSH 0.2.x; see 0.3.12 / issue #16.)*
- **🧰 Also**: `lib/types/index.d.ts` now lists every Config field (`posX/posY/hidden/bubbleNotice/bubbleWork/cost*/notify*`) and uses the `whalePetCost` name; the Chinese README settings overview now matches the three-state button group and bubble switches; **175 tests pass** (4 account-balance route tests, 5 shaping tests, 4 authentication/settings-POST tests).

### 0.3.10
- **Fixes [issue #11](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/11): the background-task bubble pasted the whole command line.** DSH's `tool-pwsh` / `tool-bash` register background jobs with `label: args.command`, and the old code spliced that straight into the bubble — a 357-character command filled the screen.
  - **The bubble is now "kind + duration"**: `[ PowerShell 命令 · 用时 3 秒 ] 搞定啦～`, and the command text never enters the bubble. Kinds map over the four DSH registers (`bash` → "Shell 命令", `pwsh` → "PowerShell 命令", `pty-send` → "终端命令", `workflow` → "工作流"). An **unknown kind** (the plugin subscribes with `owners: 'all'`, so other plugins' jobs arrive too) is only shown when its label is ≤24 characters after whitespace collapsing, otherwise it falls back to "后台任务" — length decides, with no attempt to guess "does this look like a command"; with no start/finish timestamps only the kind is shown, so there is no "用时 0 秒".
  - **Non-zero exits are no longer swallowed**: DSH marks a failed command as `completed` too (`processOutcome()` in `tool-pwsh/background.ts`: everything that was not killed becomes `{ status: 'completed', detail: 'exit code: N' }`), so an `exit 9` command used to report "搞定啦～" as well. It now shows `[ Shell 命令 · 用时 9 秒 ] 退出了：exit code: 9` and is pushed as a failure (failure bubble colours and chime); `exit code: 0` still says "搞定啦～", and sandbox notes in `detail` are preserved.
  - **Subagent / workflow bubbles**: brackets switched to ASCII; a workflow name (user-supplied free text) is capped at 36 characters instead of being dropped entirely.
- **🚫 Missing `「」` glyphs**: in some font stacks U+300C / U+300D have no glyph and render as boxes. Six host bubble strings plus four user-visible strings in the browser half (the "正在调用…" typing bubble, and the position & size / use-current-position / bubble-cost notes in the settings panel) now use ASCII `[ ]`; source comments are untouched.
- **🔬 Tests**: **160 cases pass** (`npm test`). `test/host-routes.test.mjs` gains a `jobs` event-stream stub and the `ctx.get('jobs')` branch — that path had **zero coverage** (the fake ctx returned `undefined` for `ctx.get('jobs')`), which is exactly how issue #11 slipped through. New assertions: no 40-character slice of the command may appear in a bubble, `label: null` must not render `null`, a non-zero exit must be `ok:false`, `message`/`title` must not contain U+300C/U+300D, and `cause: 'teardown'` must still be ignored.
- **🧪 Test scaffolding**: new `scripts/dsh-resolve.mjs` (resolves the host-provided deps — `@deepseek-ai/*` and `zod` — from the DSH installation/checkout when running `node --test`), `package.json` gains `scripts.test`; the run instructions in `scripts/verify-dsh-0.1.7.mjs` now include the second `--import`, without which a workspace with no `node_modules` fails at `ERR_MODULE_NOT_FOUND: zod`.

### 0.3.9
- **Fixes [issue #10](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/10): `size` / `position` had no effect and no UI anywhere.** Both fields exist in the host schema and are volatile, but the client `Pet` read them from the **empty** client-side `config` argument (that DSH pipeline was never wired), so they always fell back to `|| 260` / `'bottom-right'`. And since 0.2.x a plugin's configuration belongs on the Plugins page (`plugins.bundle.config` / `plugins.row.config`, registered by the plugin itself) — there is no fallback renderer that turns volatile fields into a form, so the `size` / `position` exemption in `test/notify.test.mjs` ("handled by the native DSH form") no longer held and the two fields fell through the crack: the host had values, the mirror had descriptors, nothing drew them.
  - **Numeric fields in the panel**: "Pet Config → Pet & Appearance" gains a Position & Size block — size (px, 40–400) and position X/Y (viewport px) can be typed and applied with **Apply**; "Use current position" fills the pet's present coordinates; "Default corner" adds bottom-right / bottom-left (the `position` field is reachable for the first time); "Reset to corner" `unset`s the pinned position and goes back to the responsive corner.
  - **Visual editing**: "Drag to adjust position & size" **closes the settings panel** and puts a dashed edit frame around the pet — drag the frame to move, drag a corner to resize (square, opposite corner pinned, clamped to 40–400 and to the viewport), with the toolbar showing `size · X · Y` live. **Save** writes the settings (effective immediately, kept across refresh/restart); **Cancel** or **Esc** reverts. The toolbar buttons are plain **text** with inline styles (`✓`/`✗` are missing from some font stacks and would render as blank buttons; inline styles keep the labels visible even if the injected CSS has not taken effect). While editing the pet does not roam and ignores its own click/drag handlers (the frame owns the position), and the ☁️💰🍪📊 stack plus bubbles are hidden so they cannot cover the handles.
  - **Units**: `posX` / `posY` are the viewport pixel coordinates of the **visible box's top-left**; both fields must be present for the "pinned pixel position" mode (the stage then drops the feet-alignment offset, so "where the frame is = the number = where the pet is"), and if either is missing the pet falls back to the `position` corner, positioned by CSS and responsive to the window. The Y ceiling is "feet line exactly on the viewport bottom", which equals the coordinate the corner mode resolves to — so switching between the two modes never makes the pet jump.
  - **Wiring**: the client gains `usePetGeometry()` (subscribes only to `size` / `position` / `posX` / `posY` so the 800 ms poll no longer re-renders the whole `Pet`), plus the module-level `petGeometry` (measured box, used to prefill the panel and seed the edit session) and `petEditor` (the edit session — panel and pet are separate slot components, so a module-level singleton is the only channel). Saving goes through the existing `POST /api/whale-pet/settings`; **no new host route**. When settings are not writable (remote web) the whole block is disabled with an explanation.
  - **The ☁️💰🍪📊 stack scales with the pet size**: the buttons used to be hard-coded at 38px, so at a 400px pet they looked tiny and at a 40px pet they were nearly as big as the pet itself. Every geometric value (diameter, gap, offsets, emoji font size, shadow, border) now derives from `--wb-unit = pet size × 38/260`, clamped to 12–72px: at 260px it reproduces the old layout pixel for pixel (38/8/60/-52/17), at 400px it is 58px, at 40px it is 12px (the emoji font keeps an 8px readability floor). Bubbles and the edit-frame toolbar are **deliberately not scaled** — they are reading/operating surfaces and would become unreadable.
  - **New "Hide pet" switch** (third point of issue #10): Settings → "Pet & Appearance" → Hide pet. She does **not** vanish — she moves to the **browser edge and peeks around it** (`assets/thumb/peek-edge.png`, served by the existing `/pet/thumb/<file>` route, **no new route**): the image's left edge is exactly the cut the wall made in the original art, so pinning it to the left edge reads as "peeking in from the screen edge", and the right edge mirrors it. Her size still follows the Size setting (same scaling as the button stack) and the buttons slide to the inner side next to her. **Clicking her brings her back** (writes `hidden=false`) — no need to reopen the settings panel.
    - Which edge: the "Default corner" setting (bottom-left → left edge, bottom-right → right edge); with a pinned pixel position the nearer edge wins.
    - **Drag-to-edge auto-hide**: drop her within `24px` of the left or right screen edge and she stores `hidden=true` and collapses into that edge peek. The test uses the pointer's x on release (the pet stays centred on the pointer while dragged, so "pointer at the edge" means "pet pushed into the edge"). **Her vertical position follows where you let go** — she no longer always sits at the bottom, and the clamp keeps the whole image inside the viewport. **`position` and `posY` are written in the same call** — `hidden` is persisted, and after a restart the client can only learn which side and which height to peek from those two fields; writing `hidden` alone would mean "dragged to the top-left, restarts peeking at the bottom-right". Both side and height prefer the session first: side = **session drag position** → pinned pixel position → corner setting; height = **session drop point** → the stored Y (`hasPosY`, a Y without an X is allowed) → bottom.
    - While hidden: both video buffers pause (invisible and no CPU burn; the random chain stops because no `ended` events arrive), no roaming, no click/double-click/drag response. **Kept**: the ☁️💰🍪📊 buttons (and the 📊 dashboard modal), both cost pills, the favicon badge and the chime — none of them live in the pet's layer (the pills are separately registered slot components, the badge/chime are standalone modules). Unhiding calls `play()` on the front buffer so the animation continues where it left off.
    - **Notification bubbles keep appearing**: task completion/failure, the welcome-back summary, and the weather/balance/feed results all pop as usual. The only thing still suppressed is the "working" typing bubble — it describes a pet that is busy at her desk, which makes no sense while she is peeking around the screen edge.
    - **Drag along the edge = height only; drag inward = she comes out**: while she is peeking, dragging that image has two intents — **dragging up/down** only repositions her along the edge (**she stays hidden**, and the new height is stored on release so it survives a restart); **only dragging inward, past `40px` (`PEEK_PULL_OUT_DISTANCE`), pulls her out**, after which she follows your pointer. The threshold is measured along the inward axis (rightward counts for a left-edge peek, leftward for a right-edge peek), so nudging her up and down along the edge can never accidentally reveal her. The pull-out drop point is stored in the session position too, and the click that follows is suppressed so the setting is not written twice.
      - **Two safety nets, both learned the hard way**: ① the coordinates written straight into the DOM (and the committed ratio) are **clamped into the viewport** — direct style writes bypass the render-time clamp, and without it the pet could be dragged outside the browser window, where it can neither be clicked nor dragged back; ② a `pointermove` with **no button held (`buttons === 0`) is treated as "the gesture already ended" and self-heals** — releasing the pointer *outside* the browser window can drop the `pointerup`, and a stuck gesture makes the pet follow the cursor on a mere hover. The videos also forward `lostpointercapture` as a release.
    - **While peeking, bubbles step inward**: a bubble is 170–240px wide, but her head centre only sits `size × .2225` from the edge (about 58px at 260px) — centring it there puts half the bubble off-screen (reported as "the bubble is covered"). It now follows the same rule as the button stack: anchored from behind her (image width = `size × .445`) plus 6px inward, with the centring shift zeroed, so the whole bubble stays visible.
    - **Why the stage uses `opacity:0` rather than `display:none`**: the stage box has to stay in place so the button stack keeps its layout anchor, and `opacity` applies to the whole subtree (including the videos inside the stage's shadow root). The hidden stage also gets `pointer-events:none` — the root sits at `z-index:40`, so an invisible-but-hit-testable box would block the UI underneath. While peeking, the root's position comes from the `is-peek-left/right` CSS classes, because inline styles would win over them.
    - Differs from switching the `pet` row off on the Plugins page, which takes the cost pills, the dashboard, the settings panel, the host routes and the cost projection down with it (they all belong to the same loader row) — exactly why the reporter could not hide the pet while keeping the cost display.
  - Asset provenance and processing: the source is an AI-generated "peeking" pose. **The shipped asset comes from the green-screen revision** (background and wall are pure green, `G≈156-169`, `G−max(R,B)≈85`), so the pipeline is short and stable: crop past the wall's black edge (x≈422-426) → scale to the target height → **soft chroma key** (green excess `G−max(R,B)` ≤8 fully opaque, ≥55 fully transparent, linear in between, which yields an anti-aliased edge) → **despill** (clamp the green channel to `max(R,B)+6` on foreground pixels) → **keep the largest connected component only** (this is what drops the watermark in the bottom-right corner and any wall-line remnant) → crop to the alpha bounding box → write an RGBA PNG (316×712, 382 KB, 1395 semi-transparent edge pixels, 0 residual green pixels).
    - The two earlier attempts, kept as a lesson: that art was **fake-transparent** (the checkerboard was baked into the pixels) with a wall on the left, so it had to be flood-filled. Version 1 tested "bright + neutral" for background, but the pet's **facial skin is nearly pure white** (`(255,250,248)`) and only a touch warmer than the background; because the wall cut her face open at the left edge, skin and background were connected — the fill leaked through the face and erased forehead, cheeks and chin ("you cut off the face" feedback). Version 2 added "warm means skin" protection and a two-pass fill: the face survived, but neutral-white areas such as her collar could still be nicked and light residues tended to survive at the edges. **Switching to the green-screen source made all of it disappear**: the key criterion (green dominance) never collides with her palette (blue / white / skin).
  - Tests: new `test/pet-geometry.test.mjs` (7 cases running the **real** pure functions extracted from `lib/client.js`: clamping, custom-position detection, frame drag, corner resize, and the "corner ↔ custom does not jump" invariant); `test/notify.test.mjs` drops the `size` / `position` exemption (that strong invariant now catches "added a config field but no entry point"); `test/client-bundle.test.mjs` gains editor wiring invariants (frame bound to `--dsh-pet-size`, corner handles with `touch-action:none`, three exits — save / cancel / Esc —, toolbar buttons that must be text with inline styles, failed save keeps editing, button stack hidden while editing) plus edge-peek asset/wiring invariants (the PNG must be RGBA with real alpha, portrait, served by the existing route, left/right pinning with mirroring, buttons stepping aside); `test/host-routes.test.mjs` asserts `posX`/`posY` are volatile without a default and that `set`/`unset` ops pass through untouched.

### 0.3.8
- **New: three task-completion notices + a grouped settings panel** (they only fire while the tab is in the background; in the foreground the pet bubble is already in front of you — and **all three share one gate: they appear only at the "everything has finished" beat**, so subagents and background jobs that settle mid-batch neither light the badge, nor accumulate into the summary, nor ring).
  - **Tab badge**: at that final beat the favicon gets a red counter dot and the title gets an `(N) ` prefix (`N` counts how many batches finished while you were away); both are cleared when you return to the tab. DSH's `DocumentTitle` rewrites `document.title` wholesale whenever the session title or panel changes, so a `MutationObserver` records that external write as the new baseline and re-applies the count. The favicon is swapped by compositing a badge onto the original `link[rel~="icon"]` image in a canvas, with the original href kept for restore (DSH ships separate light/dark SVGs, so each link is handled individually).
  - **Welcome-back summary bubble**: only the completions that arrive at that final beat are accumulated, and everything in the period is treated as **one task** — the numbers are summed and reported in a single pet bubble laid out exactly like the ordinary completion bubble (duration / tokens / cost plus the cache-hit / cache-miss / output breakdown). It **no longer counts how many tasks finished**. The figures come from the `durSec` / `tokens` / `costCny` / `costHitCny` / `costMissCny` / `costOutCny` fields the host attaches to `done` events (the same single `computeTaskUsage` call that feeds the bubble), so nothing parses the Chinese bubble text, and the cost breakdown follows the `costInBubble` switch. When that beat only carries a background job or subagent event — no numeric fields — the bubble falls back to showing its own text instead of a meaningless "用时 0秒".
  - **Chime**: synthesised on the fly with WebAudio by default — **a four-note phrase**: a rising C-major arpeggio on success (G5-C6-E6-G6) and a falling A-minor figure on failure (A4-F4-D4-A3), with adjacent notes deliberately overlapping so it reads as one phrase rather than four beeps — and **with no audio asset added**. The autoplay policy requires unlocking first: the code creates and `resume()`s an `AudioContext` on the first `pointerdown` / `keydown` / `touchstart` and stays silent when it cannot. Volume runs **0–100** (default 60; 0 is silent); each note peaks at 0.75–0.95 with a hold segment covering 40% of its length, and the whole phrase passes through a `DynamicsCompressor` so the overlapping notes cannot clip — which is why 100 now sounds loud instead of merely audible. **When it rings is fixed to "once everything has finished"** — there is no option: the gate reads the authoritative `running` flag the host recomputes on every poll, so subagents and background jobs finishing mid-batch stay quiet and only the final completion rings. **Custom sounds are supported**: pick a local audio file (≤1MB) in the settings panel; the client decodes it with `decodeAudioData` and plays it through the same `AudioContext` and compressor output as the synthesised tones. The file lives in localStorage (per browser), and when the format cannot be decoded the previous setting is rolled back and the synthesised chime is used instead — a custom sound can never leave you with silence.
  - **Why multiple tabs do not ring repeatedly**: all three notices are driven by whichever tab wins the `done` event, and the host's event queue is drained on read (`queue.splice(0, queue.length)` in `/api/whale-pet/state`), so exactly one tab ever sees a given completion.
  - **Settings panel regrouped**: the former 17 flat rows are now four pages — Completion notices / Timing & care / Pet & appearance / Cost & dashboards — plus the three new toggles and the volume field. **Wide controls such as the file picker use a stacked row** (label and hint on top, control on its own full-width line) and button text carries `white-space: nowrap`, so labels never break mid-word.
  - Tests: new `test/notify.test.mjs` (15 cases) with a strong invariant — every writable `Config` field must be findable in the settings panel (`size` / `position` are owned by DSH's native form and exempt), so a new option can never ship without its switch; plus assertions that the synthesised chime really is four notes (rising on success, falling on failure), that every peak is ≥0.7 and routed through the compressor, that wide controls use the stacked row, and that the welcome-back bubble no longer counts tasks and matches the ordinary bubble's layout. The wiring assertion in `test/host-routes.test.mjs` was updated to follow `computeTaskUsage` being computed once and reused for both the bubble and the structured summary.
- **Fixed: the completion bubble carried no duration or cost for any task that spawned a subagent.** DSH emits `agent/status` for **every** agent (payload `{ agent, status }`), and the host never filtered `payload.agent` — a subagent settling also sent `idle`, which zeroed the task window and consumed the 4-second cooldown, so the real end of the turn could no longer compute usage and fell back to the plain "这一轮任务已经搞定啦～" text (which is also why the welcome-back summary showed no money). The batch boundary now hangs off the agent registry's aggregate fact `anyAgentRunning(ctx)`: the first agent to run opens the window, and only the **last** one closing it ends the batch. Subagents can no longer end a batch early, missed edge events (host restarted mid-task, plugin mounted late) no longer matter, and the boundary shares the exact `running` value the client's notification gate reads from the same response.
  - Regression tests: `test/host-routes.test.mjs` gains a "a subagent settling mid-batch still has to produce usage at the end" case and drives the agents stub for the end-to-end case; `test/notify.test.mjs` now asserts the batch boundary no longer depends on the `agent/status` edge.
- **Mirroring is now a per-animation whitelist**: horizontal mirroring applies **only to `螃蟹走路` (crab walk) while it walks right**; every other animation — including the sign-holding clips whose frames contain text — plays the original footage.
  - The old implementation was "an ancestor sets `--dsh-pet-flip:-1`, the video inside the shadow reads it", whose granularity was **the whole facing state**: once the pet had turned, every animation played afterwards was mirrored — text on the sign clips rendered backwards, and the outgoing frame still fading out at the moment of the flip was mirrored along with it (both buffers share the same variable).
  - Mirroring now lands on an **`.is-flipped` class on the individual video buffer**: `shouldMirror(name, dir)` requires both "facing right" and "listed in `MIRRORED_WHEN_RIGHT`" (currently just `['螃蟹走路']`; add a name to that array to allow another clip). `el.dataset.anim` records what each buffer is currently playing, and the class is recomputed both when an animation is switched in (`switchTo`) and when the facing changes — so animations outside the whitelist, and the fading-out old frame, are never flipped along.
  - `facing` itself still only flips when `东张西望` finishes and still decides the roaming direction; walking left is never mirrored (the character's native orientation is the left-facing one) — only the rightward crab walk is.
  - Known trade-off (a deliberate choice): `原地漂浮踏步` is not on the whitelist, so it is **not** mirrored when walking right and its pose may not match the direction of travel. Add it to `MIRRORED_WHEN_RIGHT` if that looks wrong.
  - The invariants in `test/client-bundle.test.mjs` were rewritten accordingly: no falling back to ancestor-variable mirroring, the whitelist must contain only the crab walk, `shouldMirror` must require both conditions, and `is-flipped` may only be applied at two sites, both through `shouldMirror`.

### 0.3.7
- **Identical to 0.3.6 apart from the version number.** 0.3.6 was pushed to npm's staging area with `npm stage publish`, but the approval step kept returning 404 from the registry (the account has 2FA disabled, so `npm stage approve` can never satisfy the proof-of-presence check), and the staged record then blocks a direct publish of the same version (`409 Cannot publish over previously staged version "0.3.6"`). So 0.3.7 is published directly — there is no code difference from 0.3.6, and the GitHub 0.3.6 release plus its tgz remain available.

### 0.3.6
- **Fixed: dragging the pet does nothing on touchscreens** ([issue #4](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/4)). `.dsh-pet-video` was missing `touch-action:none`: dragging uses Pointer Events (`pointerdown` only records the origin and calls `setPointerCapture`, `pointermove` past 5px starts the drag, `pointerup` finishes it), and on touch the browser first reads the press as a pan/zoom gesture and fires `pointercancel` — which our `onPointerCancel` maps to the drag-finishing handler, so the drag ended before it began. Desktop has no such gesture interception, which is why only touchscreens were affected. The dashboard header and resize handle already declared it; only the pet body was missing. Added an invariant to `test/client-bundle.test.mjs` (the video must declare `touch-action:none`, dragging must still use all four Pointer Events handlers, `setPointerCapture` must stay).
- **Fixed: weather / balance queries always failed on Linux and macOS** ([issue #2](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/2)). Both were **Windows PowerShell scripts** executed through `ctx.get('shell')`, while DSH's shell service on other platforms is `bash -c` — the first line (`[Console]::OutputEncoding`) already failed. They now use the host's Node `fetch` directly (the host runs on Node, `engines` requires ≥22.19): identical on every platform, real HTTP statuses on failure, and **no loosened sandbox policy for network any more** (`runShell()` / `resolvePolicy()` removed).
  - Shaping moved into the zero-dependency pure modules [`lib/weather.js`](lib/weather.js) and [`lib/balance.js`](lib/balance.js). The fields returned to the browser half are byte-for-byte the same, so the client is untouched.
  - Also fixed a **real defect** found while porting: wttr.in returns **WWO** codes (113 clear, 116 partly cloudy, 122 overcast), but the old table was WMO, whose `>= 95 → ⛈️/雷雨` branch swallowed every three-digit code — the icon was permanently ⛈️ and the description permanently "雷雨" (the reporter's own live output, `"icon":"⛈️","tomorrowDesc":"雷雨"`, carries that fingerprint). Codes ≥ 100 now use `WWO_TABLE` (the 48 standard codes plus the observed 149 haze); codes < 100 keep the WMO table.
  - Auto-locate no longer fails the whole query when reverse geocoding fails: it falls back to wttr's own area name and then to "当前位置".
  - Added [`test/weather.test.mjs`](test/weather.test.mjs) and [`test/balance.test.mjs`](test/balance.test.mjs); section 7 of `scripts/verify-dsh-0.1.7.mjs` changed from "must call `shell.execute`" to "**must never call the shell**", and now asserts the failure text carries no bash/PowerShell syntax errors.
- **Fixed: the pet's animations were registered as an MPRIS player by KDE's plasma-browser-integration, hijacking the global media keys** ([issue #3](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/3)). That extension (a Firefox add-on plus native host, **no Plasma desktop required**) scans the document with a `MutationObserver` and registers `<video>`/`<audio>` elements that are playing and at least 8s long as MPRIS players. The pet's looping animations are exactly that, so `playerctl` showed the pet (`xesam:title 待机呼吸休闲`, `xesam:url …/pet/thumb/待机呼吸休闲.webm`) — and because MPRIS service names are globally unique, players such as NetEase Cloud Music could no longer register at all.
  - The two animation `<video>` elements now live in the `.dsh-pet-stage`'s **shadow root** (`mode: 'closed'`): shadow nodes are invisible to document-level scans (observers do not cross the boundary, `querySelectorAll` does not descend), and media events are not composed, so MPRIS never sees the pet. `closed` makes `element.shadowRoot` return `null` as well (even a shadow-aware scan gets nothing); the reference lives in a module-level `WeakMap` keyed by the stage element, because a shadow root can never be removed while StrictMode runs effects twice — so the same root is reused and `replaceChildren` keeps its contents to one style plus two videos.
  - **Facing mirroring now bridges through a CSS custom property**: inside the shadow, descendant selectors such as `.dsh-pet-root[data-facing="right"] .dsh-pet-video` no longer match, and `:host-context()` was never implemented in Firefox or Safari (and has been removed from the spec). An ancestor now sets `--dsh-pet-flip:-1` and the shadow rule reads `transform:scaleX(var(--dsh-pet-flip,1))` — custom properties inherit across the shadow boundary.
  - **Interaction switched to native listeners forwarding to the latest closure**: React's synthetic events delegate at the root container and match props along the light-DOM ancestor chain, but pointer/click events escaping the shadow are retargeted to the host (`.dsh-pet-stage`) — props can never match. Both videos are now created imperatively with native `addEventListener` calls forwarding to a `handlersRef` refreshed every render (no stale first-render closure; `setPointerCapture` still sees the video as `currentTarget`).
  - Styles remain a **single source**: the same CSS text is injected into `document.head` and into the shadow. The playback logic (`switchTo`'s `src`/`load()`/`classList`/`play()`/`pause()`/`onended`) always operated on element references and was **not touched at all**.
  - `test/client-bundle.test.mjs` gained static invariants: `attachShadow` plus `mode:'closed'` required, no `h('video'` allowed, `replaceChildren`/`WeakMap` required, **`:host-context` forbidden**, `--dsh-pet-flip` bridging required, events must go through `handlersRef`, and the shadow effect must be declared **before** the `switchTo` effect (wrong order leaves the first frame blank).
- **Fixed: the session projection key collided with dsh-cost-meter** ([issue #1](https://github.com/yanzwzz/dsh-whale-girl-pet/issues/1)). DSH's `sessionProjections` treats the key as a **global namespace**: registering the same key at two different `stateVersion`s throws (`is already registered at stateVersion 9; refusing to share it with stateVersion 2`). Both plugins used `costUsage` — back on 0.2.0 that meant **the whole loader entry failed to activate and the pet vanished**; since 0.3.3 every feature is wrapped in `safe()`, so the pet survives, but our cost pill would read **the other plugin's** `costUsage` projection (different shape → wrong numbers or errors). The key is now the prefixed **`whalePetCost`** ([`lib/cost-projection.js`](lib/cost-projection.js)), with both `useProjection()` call sites in the browser half renamed to match.
- **Added: per-surface cost-display switches** (for when another metering plugin such as [dsh-cost-meter](https://www.npmjs.com/package/dsh-cost-meter) already covers the same ground). We show cost in five places; each one is now independently switchable and on by default, under Settings → Pet config → Cost display, taking effect immediately:
  - `costPillSession` — the "cost ≈¥x.xx" pill below the composer
  - `costPillTurn` — the per-turn cost pill on each reply's action row
  - `costInBubble` — the cost and three-bucket lines inside the task-complete bubble (time and token usage stay; it routes through `taskSummaryLines(…, { withCost: false })`)
  - `costBalanceButton` — the 💰 button (balance plus today's cost); with it off the host stops computing today's usage too and the response carries the balance only
  - `costDashboard` — the 📊 hourly/daily cost dashboard (button and its popover go together)
  - **Switching one off only hides that surface**: the cost projection, the hourly ledger and every route keep counting, so it can be flipped back at any time.
  - Implementation adds a **module-level settings snapshot** (`publishPetSettings` / `usePetSettings`): the two cost pills are separate slot components and cannot see the pet's internal `settingsRef`, so `apply()` seeds the snapshot synchronously from the client config (no first-paint flash), calibrates it against `/api/whale-pet/settings`, and the pet publishes the settings it polls — volatile settings never remount the plugin, so pushing is the only way to keep them live.
  - New tests cover the `withCost` branch of `taskSummaryLines`, the defaults of all five schema keys, the balance response dropping `usage` when `costBalanceButton` is off, and client invariants (each surface checks its own switch, the early return sits after every hook, and all five labels exist in the settings panel).
- **Added a host-half integration test** [`test/host-routes.test.mjs`](test/host-routes.test.mjs) (10 tests): a fake ctx that **really runs `apply()`**, collects the routes it registers, and drives them with a stubbed `fetch` — covering the route list, weather lookup (city taken from settings), failure copy, the balance 401 path, the cost-display switches, **`apply()` surviving a projection-key collision with zero skipped features**, and **the host and browser projection keys agreeing** (a mismatch silently breaks the cost pill). This layer closes a gap hit during development: a module-level weather function read `resolveConfig` from `applyInner`'s closure — unit tests were green while the real route returned 502 (`resolveConfig is not defined`); `scripts/verify-dsh-0.1.7.mjs` now also asserts that no JS-level error ever appears in the failure text.

### 0.3.5
- **Fixed: Chinese public holidays were billed at peak, overstating cost by up to 2x.** The official rule is "peak = 01:00-04:00 and 06:00-10:00 UTC, Monday through Friday (09:00-12:00 and 14:00-18:00 Beijing), **excluding Chinese public holidays**; weekends and Chinese public holidays are off-peak in full", but `isPeakBeijing()` only had the weekend check — so long holidays such as Spring Festival or National Day that fall on weekdays were priced at peak. With the 2026-09-10 card, 1M cache-miss input + 1M output was reported as **10 CNY instead of the actual 5 CNY**.
- Added `CN_STATUTORY_HOLIDAYS` to [`lib/usage.js`](lib/usage.js), recording all **33 holiday dates** from the State Council's 2026 notice (国办发明电〔2025〕7 号). The browser half mirrors the same table in `lib/client.js`'s `isPeakNow()` (it cannot import host modules, so the table is duplicated with cross-referencing comments).
- **Make-up work weekend days stay off-peak.** The official rule judges weekdays by UTC Monday–Friday, so the 2026 make-up Saturdays/Sundays (01-04, 02-14, 02-28, 05-09, 09-20, 10-10) remain calendar weekends — the pricing page says "including weekends ... in full" — and are deliberately not listed.
- Added [`test/holiday-peak.test.mjs`](test/holiday-peak.test.mjs) (10 tests): holidays off-peak all day, make-up weekend days off-peak, adjacent normal workdays unaffected, Beijing cross-midnight date split, non-finite timestamps, a **timestamp-by-timestamp cross-check between the host and client implementations** (all of 2026 plus early 2027, ~4700 instants including the 09:00/12:00/14:00/18:00 boundary minutes), and an end-to-end assertion that a holiday costs 5 CNY versus 10 CNY on a workday.
- **Maintenance**: the table is extended yearly (the 2027 notice is expected around November 2026). A missing year can only misclassify a holiday as peak (too high), never understate. The dashboard band and cost-dialog copy now state that weekends and public holidays are off-peak all day.

### 0.3.4
- **Fixed: while the Agent works the pet can get stuck in the random (idle) state — the same symptom as "clicking stop never reaches the pet".** Two layers:
  1. **A client state-machine hole (the main cause)**: in `handleEnded`, the busy path only listed "start work / click / drag"; **every other one-shot animation fell through to the random chain (`pickNext()`)**. `busyRef.current` was already `true` at that point, so a later `mood:'working'` was swallowed by `if (!busyRef.current)` — the pet roams randomly forever while the Agent's status never changes again (`agent/status` is **edge-triggered**: it only reports changes). Interleaved agents (a subagent's running/idle pair) or an interrupted wake/notice animation are the easiest ways in. Now any non-work-chain animation that ends while busy returns straight to the work rotation.
  2. **No level-triggered fact (structural)**: state came only from edge events, so one missed event meant permanent desync. `GET /api/whale-pet/state` now carries a **`running`** boolean recomputed from the Agent registry on every poll; the client reconciles every 800ms, so a dropped event is corrected automatically and a `busy` flag that drifted away from the animation chain is pulled back into the work rotation.
- **Completed the wind-down order**: on an interrupt/stop the pet now plays **"work finished" first** (sit → stand) and only then enters the random idle chain. `applyMood('idle')` used to jump straight to idle, skipping that state entirely; it now plays only when actually leaving the busy state (a pet that was already idle does not replay it), and a completion bubble in the same batch no longer restarts the same animation (`playNotice` only shows the bubble when the animation is already playing).
- Note: **DSH itself also needs time to converge after you press stop** before the Agent reports idle (measured ~16s, during which DSH's own composer still shows "stop generating"). The pet follows that fact faithfully; what this release fixes is the pet failing to catch up once the fact *has* changed.
- The self-check script grew to **32 checks** (a new assertion that `/state` carries `running`).

### 0.3.3
- **Adapted to DSH 0.1.7-alpha.1 (three breaking changes that take 0.3.2 down entirely on 0.1.7)**:
  - **`dsh-settings`**: `SettingsProvider` → `SettingsForms`; `ctx.settings.register()` / `get()` removed;
  - **`dsh-jobs`**: `ctx.jobs.onJobDone()` removed, replaced by `ctx.jobs.events.subscribe(filter, listener)` with a `settled` event (`job` projection / `cause`);
  - **`dsh-shell`**: `run(spec)` → `execute(spec)`, where `execute()` returns a process handle and the foreground result needs `await handle.result()`.

  Any one of them throwing inside `apply()` makes DSH mark the entry **"did not activate"** — the symptom is **the pet disappearing entirely** (the browser half does not mount either); that is exactly what happened when the first pass of 0.3.3 fixed only settings and missed jobs/shell. Now:
  - every `Config` field is marked `.volatile()` (0.1.7 only surfaces volatile fields in the settings form, and only those can be written by `mutate()`);
  - values are read from `ctx.fiber.config` with volatile references **recursively unwrapped** (note: volatility is per field, the reference only has `.get()`, writing goes through `Symbol.for('cosmokit.volatile.write')` — there is no `.set()`);
  - writes are addressed by the **profile entry id** of this plugin row (`entryIdOf()` reads it from the loader entry, falling back to `pet`) instead of a hard-coded `whale-pet`;
  - job notices prefer `jobs.events.subscribe({ owners: 'all' })` and only report a `settled` event with `cause !== 'teardown'`; older DSH falls back to `onJobDone`;
  - shell goes through a new `runShell()` that accepts both `execute()+result()` and the legacy `run()`;
  - **every optional feature's assembly is isolated** (`safe(ctx, label, fn)` plus an outer guard on `apply`): a future single-API drift now only drops that one feature with a warn log instead of removing the pet;
  - `peerDependencies` moved to `^0.1.7-alpha.1`.
- **Fixed: internal totals excluded subagent sessions.** DSH's `whalePetCost` projection folds **this session's own log only**, and a subagent is a separate session, so both cost pills silently missed its spend. Now:
  - the ledger (`lib/usage-ledger.js`) keeps a per-session total (`sessionCost(id)`, adjusted in lockstep with the time buckets and under the same replace semantics);
  - `lib/subtree.js` (pure logic) builds the session tree from `parentSession` lineage and sums every descendant; persisted headers fill in subagents no longer live;
  - a new read-only endpoint `GET /api/whale-pet/subtree-cost?session=<id>` feeds the pills: the session pill adds the descendant total, the turn pill attributes subagents to the turn their session was created in, and both dialogs list a "Sub-sessions" row.
- **Fixed: the balance + today's-usage button (💰).** Besides the routes coming back, "today's cost" now reads the **time-bucketed ledger** instead of "sessions that happen to be live": it covers every session (subagents included) with a back-scan of persisted logs, so spend from earlier today is no longer lost after a restart; if the ledger is unusable it falls back to the old live-only path. Flipping `dashboardHistory` from off to on now also triggers the scan on demand.
- **Fixed: the dashboard / cost panel background turned translucent (see-through).** DSH 0.1.7 changed `--dsw-specific-menu` from `rgba(248,249,250,.94)` into a **translucent** fill (light `.58`, dark `rgba(48,49,54,.5)`) and its styling guide requires that "an elevated surface using this fill applies `backdrop-filter: var(--dsw-menu-backdrop-filter)` in the same rule" (the shipped `stat-dialog.module.css` does exactly that). The pet's two panels took only the color and no filter, so they became see-through. They now use the **opaque** layer surface `--dsw-alias-bg-layer-2` that the shipped `Modal` content uses (with the same `--dsw-elevation-prominent`), falling back to the equally opaque `--dsw-alias-bg-module-platform` in case the token drifts again. Measured: panel `rgb(255,255,255)` light / `rgb(44,44,46)` dark, inner stat cards `rgb(245,246,247)` / `rgb(53,54,56)` so the layering survives, `backdrop-filter: none`.
- Tests 76 → **88**: new `test/subtree.test.mjs` (session tree, descendant enumeration, cycle defence, per-turn attribution, per-session ledger totals, and a "today's usage includes sub-sessions" regression).
- New `scripts/verify-dsh-0.1.7.mjs`: **30** compatibility checks run against the **real** `dsh-settings` source (API shape, `apply()` activation, a full-`inject` coverage assertion, a zero-skipped-features assertion, all seven routes, sub-session billing end to end, volatile unwrapping, the jobs event stream, shell `execute()/result()`) — reusable for the next DSH upgrade.
- New `.research/pet-diag-probe.mjs` (a diagnostic probe in the workspace): boots the profile on isolated port 3099, prints `did not activate` / `TypeError` lines from the startup output, exchanges the token for a cookie and hits every pet route — this is what pinpointed `jobs.onJobDone is not a function`.

### 0.3.2
- **Fixed: the session cost pill was crooked under DSH 0.1.6-alpha.2.** That release wrapped the composer dock in a horizontal flex row (`InputBar.module.css`: `.dock{display:flex;align-items:center;justify-content:center;gap:12px}`) and moved the context-occupancy meter into it, while this plugin's cost entry still used the old overlay positioning (`width:100%` + `max-width` + `margin:-20px auto 0` + `padding` + `justify-content:flex-end`). Inside a horizontal flex row the negative margin lifts the whole entry by 20px and `width:100%` squeezes the shipped stats/context entries sharing the row — that is the misalignment. It is now an ordinary inline flex item (`display:inline-flex;flex:none;align-items:center`) so the shipped dock owns the gap and the centering.
- **Compatibility aligned with DSH 0.1.6-alpha.2**: the DSH entries in `peerDependencies` moved from `^0.1.0-rc.6` to `^0.1.6-alpha.2` (under semver's prerelease rule the old range does **not** satisfy 0.1.6-alpha.2, so `pnpm install` reported unmet peers); the README now documents the compatibility contract. The host half was verified live (`/api/whale-pet/usage` answers normally) and the `whalePetCost` projection, the `sessionPersistence` back-scan, all four slot registrations and the shipped APIs show no breaking change; the turn pill's metrics still match the shipped `TurnUsagePanel` rule for rule.
- Unit tests 75 → **76**: a composer-dock contract regression (the cost entry must not carry `width:100%` / `margin:-20px` / `--dsh-chat-content-width` / `--dsh-composer-side-clearance` again).
- **Fixed `scripts/sync-install.ps1`: this machine carries two installed copies** — `~/.dsh/profiles/node_modules/dsh-whale-girl-pet` (root level) and `~/.dsh/profiles/web/node_modules/dsh-whale-girl-pet` (**the one the web profile actually loads**). Syncing only one produces the "I restarted but nothing changed" symptom (which is what happened first here, costing one pointless restart). The script now syncs **every** existing copy, verifies each byte-for-byte afterwards, and prints which copy the profile loads.

### 0.3.1
- **Fixed: double-clicking the header no longer reset the panel** (a 0.3.0 regression). It looked like "double-click does nothing, but closing and reopening the panel recenters it": the reset called `place({})`, and that empty object was taken as a **size override** while the position still came from the in-memory layout — so the stored memory was cleared but the panel did not move. The reset now clears the in-memory layout first, then re-places against an empty layout and recenters immediately.
- **New `scripts/sync-install.ps1` (dev-only)**: syncs the working tree into the installed profile copy, verifies it, and reports whether the running `dsh web` process needs a restart. The profile holds a **copy**, not a symlink, so a forgotten sync produces the confusing "I restarted but nothing changed" symptom (we hit that once while finishing 0.3.0).
- Unit tests 73 → **75**: two reset-semantics regressions (positive: a cleared layout recenters; negative: placing with a stale layout keeps the old position) plus a jsdom end-to-end pass (drag → double-click reset → drag again → reset again, confirming idempotence).

### 0.3.0
- **New usage dashboard (📊 button)**: a cost-by-time panel next to the pet
  - `Today by hour` (Beijing hours) / `Last 7 days` (Beijing days), with a `cost ↔ tokens` toggle
  - **Stacked three-bucket bars** (cache hit / miss / output) + **4 Y-axis ticks and gridlines**, orange background bands for peak hours, current period outlined
  - Five summary cards: last 24h / today / **average** (per hour or per day, following the view and metric) / input / output, plus **cache hit rate** (prompt-side) and call count
  - Default **720×480, centered**; drag the header to move, drag the corner to resize, double-click the header to reset; position/size persist in `localStorage` with a version tag
  - Live folding plus a **boot-time backfill of persisted sessions** (so this morning survives a restart), deduplicated across both paths; new read-only endpoint `GET /api/whale-pet/usage`
- **New `lib/usage-ledger.js`**: the time-bucketed ledger (Beijing hour/day buckets, call-identity dedup, replace semantics, retention window), zero dependencies
- **New settings**: `dashboard history backfill`, `dashboard window days`
- **Robustness**: the portal container is validated by `portalContainer()` (avoids React `#200`, which used to take down the whole `shell.overlay` entry and make the pet disappear); the dashboard is wrapped in an error boundary
- Unit tests grew from 32 to **73**: ledger folding, dashboard layout/memory/version migration, chart and canvas structure

### 0.2.0
- **Session cost pill**: under the composer, next to the shipped token-usage pill; click for the cache-hit / cache-miss / output breakdown, peak vs off-peak totals, priced-call count, and a live peak/off-peak badge.
- **Turn cost pill**: in each reply's action row, next to the shipped "Usage X tok" pill; opens this turn's three-bucket cost and peak/off-peak split.
- **Accounting fixes for DSH 0.1.5**: reads `assistant/message.usage` plus usage embedded in `assistant/message` / `assistant/attempt` streams; retries are billed as two calls; weekends are off-peak all day.
- **Pricing update**: flash series repriced from 2026-09-10 12:00 Beijing (off-peak 0.02 / 1 / 4 CNY per million tokens, peak 2x); a session spanning a price change is billed per event timestamp.
- Usage/pricing moved into `lib/usage.js` (zero-dependency) and `lib/cost-projection.js`, with 32 unit tests.

<details>
<summary>Earlier releases (0.1.x)</summary>

- **0.1.6**: adapt to the DSH 0.1.2-alpha.4 Session API (`snapshotEvents` instead of the `events` getter), fixing costs/usage always reading zero.
- **0.1.5**: withdraw 0.1.4 and revert to 0.1.2; drop the dependency on the `dsh-settings` `settingsNamespace` export.
- **0.1.3**: weekends billed off-peak all day (2026-08-23 rule).
- **0.1.2**: weather/balance queries needed a loosened sandbox policy for network access.

</details>

---

## 🧩 Project layout

```
dsh-whale-girl-pet/
├── lib/
│   ├── index.js            host half: /pet asset route, /api/whale-* endpoints, settings namespace, projections
│   ├── usage.js            pricing & usage kernel (rate table, event fold, three buckets) ★single source of truth
│   ├── usage-ledger.js     time-bucketed ledger (Beijing hour/day buckets, dedup, retention) — dashboard data
│   ├── cost-projection.js  whalePetCost session projection (cost pills read this)
│   ├── client.js           browser half: pet, bubbles, button stack, dashboard panel & layout, settings section
│   └── types/              TypeScript declarations (types only)
├── assets/thumb/           360×360 WebM + 260×260 Safari WebP animations (shipped)
├── assets/preview/         README previews / donation QR
├── test/                   unit tests (node --test, not published)
└── cordis.patch.yml        bundle patch that mounts the plugin row into the DSH config tree
```

**One pricing kernel**: `lib/usage.js`. The task bubble, the balance button, both cost pills and the dashboard all price through it, so their amounts can never disagree.

---

## 🛠️ Development

```sh
npm test                          # 175 tests; scripts/dsh-resolve.mjs supplies the host-provided deps
```

- The browser bundle is a **hand-written** `window.__ModuleLoader__.load({ id, factory })` file with no build step: edit `lib/client.js` and restart `dsh web`.
- To check which bundle the page actually runs, print `localStorage.getItem('dsh-whale-pet.dashboard-layout')` (it carries a version tag).
- Pricing changes belong with `test/usage.test.mjs` / `test/usage-ledger.test.mjs`; layout changes with `test/dashboard-layout.test.mjs`, which extracts the layout factory **from `client.js` itself** and runs it in a `vm`, so it tests the shipped code rather than a copy.
- **Host-route authentication**: all seven routes are registered with `auth: 'required'`. On DSH 0.3.0+ the WebServer enforces that policy before dispatching the handler, using the authentication-token provider and Connection's Host/Origin fence (DNS rebinding and cross-site requests are refused, and anonymous calls get 401/403/503). On DSH 0.2.x, which predates the route field, each handler first calls `ctx.connection.requestRejection(req)`; `connection` is in `inject` since 0.3.12, so the guard actually resolves (issue #16). `POST /api/whale-pet/settings` additionally requires `application/json` (415 otherwise), a 64 KiB body cap and an ops-shape check before DSH settings validates paths and values against the schema.

---

## 📄 License

[MIT](./LICENSE)

---

## 🪙 Feed DeepSeek a Token

Enjoy this pet? Feed her a Token to say thanks (completely voluntary, no features affected)～

<img src="https://raw.githubusercontent.com/yanzwzz/dsh-whale-girl-pet/main/assets/preview/qr-donate.png" width="180" alt="Feed a Token">

---

## 🎞️ Making new animations

For creating new animation videos, please refer to [dsh-pet](https://github.com/PC2005-cloud/dsh-pet).
