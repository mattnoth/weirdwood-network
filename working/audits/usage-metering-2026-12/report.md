# Usage-metering audit — where Weirwood paces agent work blind

**Date:** 2026-12-05 · **Kind:** read-only audit (no scripts, graph files or prompts changed) · **Model:** Sonnet 5.5
**Concept:** `working/papers/usage-metered-agent-work.md` · **Reference implementation:** Quire build fleet (`~/source/quire-app/scripts/fleet/`)

**Meter reading at audit start** (`mcp__ccd_session_mgmt__get_usage`, 2026-12-05 ~17:52 local): 5h **6%** (resets 22:30Z) · weekly all-models **30%** · weekly Fable **43%** (both reset 2026-12-07 10:00Z) · extra usage $0.15 / $20 · this session's context 42% of 400k.

---

## 0. Summary

Weirwood has **no usage reading anywhere in its tooling**. Every `claude -p` launcher already writes `--output-format stream-json`, and so already receives the `rate_limit_event` that carries the meter. But each one looks only for `status == "rejected"`, which means a wall has already been hit, and ignores the rest. Pacing is done with fixed sleeps (1200 s / 3600 s / 300 s / 30 s), plus a hard-coded "+3600 s" when a reset time is unknown or ignored. Budgeting is done in dollars recorded after the fact. Interactive sessions, where most current work happens (enrichment dips, mint gates, subagent fan-outs), use the "sequential near spend caps" judgment call and a "Recommended model" line. No track estimate or actual is recorded in points.

Quire fixes this in three small pieces, all portable:
1. **Parse** `rate_limit_info.unifiedWindows.{five_hour,seven_day}.{utilization,resetsAt}` from every call into the ledger (`launcher.ts:280-306`).
2. **Gate starts** on caps. No new unit starts when the last reading is above the five-hour or seven-day cap. Sleep until that window's `resetsAt`, or until one full window after the reading if no reset time came (`context.ts:293-335`).
3. **Budget in points** (1 point = 1% of the weekly meter). Each feature declares `budget_points`; cut-list units stop starting at 80%, and nothing new starts past 100% (`features.ts:33,112`; ADR-0009 point 9; `fleet-plan.md` "Points").

Ranked list: §2. Draft usage line: §4. Backfill data: §3.

---

## 1. How the meter reaches Weirwood today

| Source | Has the meter? | Weirwood uses it? |
|---|---|---|
| `claude -p --output-format stream-json` → `rate_limit_event` | Yes. Current CLI (2.1.292, the version Quire parses) carries `unifiedWindows` | Only `status=="rejected"` + `resetsAt` on the wall itself |
| `claude -p --output-format json` (single envelope) | **No** rate-limit events | Used by `edge-reify-backfill.py:570`, `stage4-tail-classifier.py:565`, `plate4-wiki-cluster.py:460`, which can only *guess* a wall from stderr |
| Interactive session → `mcp__ccd_session_mgmt__get_usage` | Yes: 5h, weekly, **per-model weekly**, extra usage, own context | Never called by any skill, command or convention (memory `project_usage_visibility` notes the gap) |
| Stored stream logs on disk | Partly. See §3 | Not read by `pace.py` |

---

## 2. Ranked inventory

The ranking weighs how often the site will run in upcoming work, multiplied by how much damage blind pacing does there, divided by effort. Effort: **S** = under 1 h, one file · **M** = half a day, a few files plus tests · **L** = multi-file change with tests and a smoke run.

### Rank 1: track / continue-prompt / worklog conventions (interactive work, every session)

| Site | Now | Proposed metered gate | Effort |
|---|---|---|---|
| `progress/continue-prompts/README.md:13` (manifest table) and each live prompt, e.g. `2026-07-19-dunk-egg-event-wiring.md:6,48` | A "Recommended Model" column/line is the only budget signal. Line 48 says "optional riders **if budget allows**", with no way to tell whether it does | Add a **Usage** column/line (draft in §4) carrying an estimate in 5h % and weekly points, the binding model window, and a stop-at point. Riders get explicit gates: "run riders only if weekly < X% and track spend < Y pts" | S |
| `worklog.md` session-entry template (CLAUDE.md rule 7) | Session entries record what changed. Cost appears only ad hoc ("~$51", "$63/~10.5h") | Each entry ends with the **result form** of the usage line: start/end readings and actual Δ as "≤ N pts" | S |
| `working/todos.md`, e.g. Track 6 at `:128`, enrichment items | No estimates. "High priority but not blocking" style | Open Tracks carry an estimate in points so Matt can plan a week the way Quire's plan does ("~18 points on top of this session's 3; meter at 45% this morning") | S, then ongoing |
| Memory `feedback_sequential_near_spend_caps` ("fan-out only with fresh quota") | Whether quota is "fresh" is a human guess | Replace with a rule: **read `get_usage` before any fan-out of ≥3 subagents or any pass over 20 min. Fan out only if 5h < 60% and the binding weekly window < 70%. Otherwise go sequential (batches of 2–3), and re-read between waves.** Keep the existing write-only-your-file / checkpoint disciplines | S |
| `feedback_model_selection_at_session_start` / model-fit policy | Cheapest viable model, chosen on capability alone | Add a window term. The per-model weekly window (today Fable 43% vs all-models 30%) can bind first, so if a per-model window is above the all-models one by >10 pts, prefer the other model when quality allows | S |

**Why first:** the next two live prompts (theories mint gate, D&E event wiring with Sonnet proposers + Haiku verifiers) are interactive fan-outs, not headless fleets. No launcher change touches them; the convention does.

### Rank 2: `/endsession` skill (`.claude/commands/endsession.md`)

| Site | Now | Proposed | Effort |
|---|---|---|---|
| Steps 2 (worklog entry, `:7`), 3 (continue prompts, `:19`), 9 (handoff, `:38`) | No usage step. Cost appears only when someone remembers to compute $ | **New step 1b: "Read the meter."** Call `get_usage`. Write the result form of the usage line into the worklog entry, using the start reading if the session took one (step 0 of `/continue` should take it, see below), otherwise "start: not read". Step 3/9: every new or refreshed continue prompt gets the **plan form** of the usage line, estimated from the nearest calibrated kind of work (§3 table) | S |
| `.claude/commands/continue.md` | Loads a prompt and starts | **Step 0: read the meter**, echo it, and compare with the prompt's estimate. If the estimate would push the binding window over its cap, say so before starting (Matt decides; agents don't silently defer) | S |
| Context fill (`get_usage.context`) | Not used. Handoffs happen when someone notices | At ~70% context, write the checkpoint/handoff before auto-compact (92%) rather than after | S |

### Rank 3: one shared stream parser that records the meter (all `claude -p` launchers)

Every launcher re-implements wall detection, mostly by copy-paste from `extract.sh`. Port Quire's `noteRateLimit` once as `scripts/_ratelimit.py` (a ~60-line module), and have every Python worker import it. The bash workers go through a `python3 scripts/_ratelimit.py <log>` call.

| Site (file:line) | Now | Proposed | Effort |
|---|---|---|---|
| `scripts/stage4-haiku-run.py:354-400, 424` | Stream-json. Captures `rejected` + `resetsAt`, but ignores `utilization` even though May logs carry it (§3) | Use the shared parser and record the last `fiveHour`/`sevenDay` utilization + reset per chunk | S once the module exists |
| `scripts/dunk-egg-pass1-extraction.py:200, 208` | Stream-json. **Substring** test `'"status":"rejected"' in raw`. Usage comes from the `result` event only | Field parse (`info["status"]`, never a substring: the paper's `overageStatus:"rejected"` vs `status:"allowed"` pitfall). Add `five_hour_util`, `seven_day_util`, `*_resets_at` to the telemetry row | S |
| `working/fire-and-blood/fire-and-blood-extraction.py:321, 329` | Same substring test, same gap | Same | S |
| `scripts/stage4.sh:401-405` (+ python eval `:406-428`) | `grep -q '"status":"rejected"'` substring, then a python field parse | Replace both with the shared parser | S |
| `scripts/extract.sh:573-627`, `scripts/wiki-pass2.sh:697-701`, `scripts/run-extraction-all.sh:329-340`, `scripts/run-extraction-wave.sh:154-182` (no wall detection at all) | Substring grep or nothing | Shared parser (when/if these tracks are reopened; Pass 1 and wiki Pass 2 are done) | S each, **defer until reused** |
| `scripts/stage4-haiku-residual-resolve.py:457` | Stream-json, cost only, **no wall detection** | Shared parser | S, defer until reused |
| `scripts/edge-reify-backfill.py:570`, `scripts/stage4-tail-classifier.py:565`, `scripts/plate4-wiki-cluster.py:460` | `--output-format json`: **cannot see the meter or a positive wall** | Switch to `stream-json --verbose` and the shared parser; this also retires the silent-exit-1 guess (rank 6) | M each, defer until reused |
| `scripts/worker-template.py:47-56` (the documented contract) | Says to detect a wall from the `result` error event | Rewrite the contract: record utilization per unit; wall = `rate_limit_event.rate_limit_info.status == "rejected"` (field), reset = its `resetsAt` | S |

### Rank 4: `scripts/longrun.sh` + `scripts/weirwood-run.sh`, the supervisor every READY track runs under

| Site | Now | Proposed | Effort |
|---|---|---|---|
| `longrun.sh:48` `LONGRUN_SLEEP_BETWEEN=1200` → `:133-139` sleep after exit 10 | Fixed 20-min throttle "to share the 5h cap" | **Cap gate replaces the throttle.** Before each relaunch, read the last telemetry row's utilization for the track (`working/telemetry/<track>.jsonl`). Over `LONGRUN_CAPS=0.8,0.7` (5h, 7d) → sleep until that window's `resetsAt` (else reading + window length; Quire's `capResetsAt`). Under the caps → relaunch after a small breather (e.g. 30 s). Keep `SLEEP_BETWEEN` only as an optional floor | M |
| `longrun.sh:49` `LONGRUN_WALL_SLEEP=3600` → `:125-131` | Sleeps 1 h after exit 2, then tries again even if the wall lasts 4 more hours ("a 5 h wall costs 5 wakeup cycles", `edge-reify-run-forever.sh:34`) | Sleep until `<track>.next-eligible` (which the worker must write from `resetsAt`, see rank 5) + 60 s buffer. Keep 3600 only as the fallback when the file is missing or stale | S |
| `longrun.sh:50-51` crash sleep 300 s / 5 strikes | Crash handling | **Keep as is.** It is a quality/crash path, not usage. Paper §5.6: quality halts never auto-resume on usage logic | n/a |
| New: track budget | None. A run goes until the queue drains or a wall stops it | `LONGRUN_BUDGET_POINTS=N`: sum the per-unit seven-day Δ (an upper bound) from telemetry; stop starting at 100%, and at 80% stop units tagged cuttable. This mirrors Quire's `features.ts`. Weirwood tracks have no cut lists yet, so 100% → exit 0 with a "budget reached" log line | M |
| `weirwood-run.sh:60-91` track registry | `TRACK_DESC` text only | Add `TRACK_BUDGET+=()` (points) alongside `TRACK_CMD`, printed by `weirwood run list` and passed as `LONGRUN_BUDGET_POINTS` | S |

### Rank 5: `next-eligible` writers that discard the real reset time (small, and they are bugs)

| Site | Now | Proposed | Effort |
|---|---|---|---|
| `scripts/dunk-egg-pass1-extraction.py:270-272` `_write_next_eligible()` | Writes **now + 3600**, though the stream it just read carries `resetsAt`. The current file `working/telemetry/dunk-egg-pass1.next-eligible` = 1784437820 is that guess | Pass the parsed `resetsAt` and fall back to +3600 only when it is absent | S |
| `working/fire-and-blood/fire-and-blood-extraction.py:382-384` | Same +3600 | Same | S |
| `scripts/worker-template.py:193-204` | Default `+3600` when `reset_ts` is None, and the template never parses it | Same; template passes the parsed reset | S |
| `scripts/stage4.sh:476-479` | **Correct:** writes `resets_at_ts` to `next-eligible.txt` | Keep (the model for the others) | n/a |

### Rank 6: wall-detection heuristics that guess instead of read

| Site | Now | Proposed | Effort |
|---|---|---|---|
| `scripts/edge-reify-backfill.py:509-529` `_is_rate_limit_error` | **Silent exit-1 ⇒ wall** (added after 324 events were wrongly ledgered done). Safe but blind: a real bug burns WALL_SLEEP cycles | With stream-json (rank 3) a wall is a positive signal. Silent exit-1 with no `rejected` event → crash path | M (with rank 3) |
| `scripts/plate4-wiki-cluster.py:101-104` | Verbatim copy of the same heuristic | Same | M, defer until reused |
| `scripts/stage4-tail-classifier.py:94-96, 1867` (exit 42 after N fully-failed batches) | Infers a wall from "every row `classify_failed`" | Positive signal from stream; wrapper archived, so **defer until reused** | M |
| `scripts/wiki-pass2.sh:725-734` | Halts the whole wave on a wall and waits for a human | Write `next-eligible` + exit 2 under longrun | S, defer until reused |

### Rank 7: legacy fixed-sleep wrappers (retire rather than retrofit)

| Site | Now | Proposed | Effort |
|---|---|---|---|
| `scripts/stage4.sh:20-24` `STAGE4_SLEEP_BETWEEN=1200` (600 "burst", 3600+ "conservative"), `:484-492` the sleep | Fixed throttle; the three settings are a human estimate of headroom. **The comment at `:490` says "default 5400 = 90 min", contradicting the 1200 in code** | Stage 4 bulk is finished. Don't retrofit: mark `STAGE4_SLEEP_BETWEEN` **retired** in its memory (`project_stage4_sleep_defaults`); any future Stage 4 run goes through longrun.sh with the cap gate | S (docs) |
| `scripts/stage4.sh:480-482` 30 s retry on non-zero exit | Crash retry | Keep (crash path) | n/a |
| `scripts/stage4-run-forever.sh:47, 90-106, 111, 115` | Loops `stage4.sh run`. **Does** pre-sleep to `next-eligible.txt` + 60 s, which is good, then a fixed 5 s breather | Already reset-aware; it lacks a utilization gate. Retire to a longrun.sh call-through (todos Track 6 "longrun.sh migration"). Update memory `project_stage4_run_forever_wrapper` to "legacy" | S |
| `scripts/edge-reify-run-forever.sh:51, 156-173, 212` | 3600 s wall sleep in 60 s chunks with a stop-file check; fixed inter-run sleep | Migrate to longrun.sh once `edge-reify-backfill.py` emits exit 10 (already noted at `weirwood-run.sh:60-65`). The stop-file checked in chunks is worth porting into longrun.sh | M |
| `scripts/wiki-prose-identity-composer.py:133, 1278` `--sleep 3.0` between Haiku calls | Per-call throttle | **Keep.** This is request spacing, not budget. Optionally add the cap gate if it is ever run in bulk | n/a |

### Rank 8: `scripts/pace.py` + `working/telemetry/*.jsonl`, the ledger and report

| Site | Now | Proposed | Effort |
|---|---|---|---|
| Ledger schema `pace.py:27-43` (`LEDGER_KEYS` ~`:76-93`) | Dollars, tokens, seconds, `rate_limited`; no meter fields | Add `five_hour_util`, `seven_day_util`, `five_hour_resets_at`, `seven_day_resets_at` (nullable, so old rows stay valid), plus `model_window` (which per-model weekly window the model draws from) | S |
| `cmd_report` `pace.py:823-858` "RECOMMENDED LONGRUN_SLEEP_BETWEEN" = max(600, 2× median chapter) | Derives a sleep from unit **duration**, a proxy for usage | Report **points per unit** by (track, model, unit_type) from seven-day Δ where present, else from $ ÷ point-price (flagged "converted"). Print the cap-gate settings instead of a sleep | M |
| `cmd_backfill` | Reads stats CSVs / timing / run-summary only. **Misses**: the stage4-haiku mission's 60 per-batch `results/*.json` (ledger has **1** row because `run-summary.json` was overwritten by the last 1-batch run) and every stored stream log's `rate_limit_event`s | Add a stream-log scanner (`working/missions/*/run-logs/*.jsonl`, `working/dunk-egg-pass1/logs/*.json`, `working/fire-and-blood/logs/*.json`) for utilization readings; add the per-batch results reader | M |
| New: `estimates.jsonl` | None | One row per Track: `{track, session, est_5h_pct, est_weekly_pts, model, actual_weekly_pts_upper, actual_5h_pct_upper, readings: [...]}`. `pace.py report --calibration` prints est÷actual by kind of work (the "×3 rule", measured) | M |

### Not in scope / keep in dollars

- **Chat-UI spend cap** `DAILY_SPEND_CAP_USD = $50/day` (`web/netlify/edge-functions/chat.ts:44`, worklog Active Decisions). That is an **API-key** budget on the deployed alpha, not the plan meter. Dollars are the correct unit there; leave it.
- `MAX_TOOL_ITERATIONS` (agent.ts): a per-turn quality/cost bound on the API key. Out of scope.

---

## 3. What usage data exists for backfilling estimate/actual pairs

**The short answer:** dollars, tokens and seconds for 11 tracks; **five-hour utilization for one mission only, and only above the 90% warning threshold; no seven-day (weekly) readings anywhere.** The CLI versions Weirwood ran in April–July did not emit `unifiedWindows`. Of the stored logs, the May Haiku logs carry `rate_limit_info.utilization` only on `allowed_warning` events; the July D&E and F&B logs carry `status:"allowed"` with no utilization, plus 3 warnings at 0.90–0.92 in F&B. So historical **weekly points can only be backfilled by converting dollars**, at Quire's ~$12 per point (list price, current models). That conversion is approximate: the model generations and prices differ.

| Track (telemetry file) | Units | Recorded $ | Worker-hours | Models | Dates | ≈ weekly pts (converted $÷12) |
|---|---|---|---|---|---|---|
| pass1-agot / acok / affc / asos / adwd | 339 | $225 | 27.8 h | Opus | 2026-04-24 → 05-06 | ~19 |
| wiki-pass2-core / secondary | 74 | $123 | 6.2 h | Opus | 04-26 → 05-01 | ~10 |
| stage4-v1-bulk-sonnet | 62 (4 crash) | $189 | 21.4 h | Sonnet | 05-15 → 05-18 | ~16 |
| stage4-haiku | **1 row** (60 batch results on disk unread) | $0.45 recorded | — | Haiku 4.5 | 05-19 → 05-22 | backfill gap |
| fire-and-blood | 43 | $88 | 6.2 h | Opus 4.8 | 07-07 → 07-09 | ~7 |
| dunk-egg-pass1 | 29 (1 wall, 1 crash) | $64 | 3.9 h | Opus 4.8 | 06-23 → 07-19 | ~5 |
| **Total ledgered** | | **~$690** | | | | **~57** |

**Walls** (`*.walls.jsonl`, 8 events, all `five_hour`): each records `cumulative_elapsed_s` / `cumulative_cost_usd` per worker at the wall (e.g. 2,102 s / $5.60; 1,163 s / $2.51). That gives a five-hour ceiling per worker, though concurrency and other sessions confound it.

**The one real calibration point.** In `working/missions/2026-05-19-stage4-haiku/run-logs/batch-0020-chunk-0{0..5}.jsonl`, the five-hour meter moved 0.90 → 0.98 over ~$2.9 of Haiku 4.5 spend at concurrency 4. That is roughly **≥ $0.37 of Haiku per five-hour point**. It is a lower bound on $/point, because other sessions moved the meter too. Batches 0164/0165/0173/0174 and 0031/0032 trace 0.91 → 1.00 → `rejected` (resets 07:10Z and 12:10Z on 05-22).

**Pairs that can be reconstructed:** estimates exist only as prose in session details and worklog archives (e.g. S200 "35-unit bulk ≈ $63/~10.5h" vs F&B actual $88/6.2 h; Pass-2 stage-1 "$2.58/bucket, ~2-3× budget"). Pairing those with the table above gives a handful of **$-denominated** est/actual pairs. Convert both sides with the same $/point factor, so the ratio survives the conversion even though the absolute point count is approximate. Recommendation: backfill those ~5 pairs into `estimates.jsonl` flagged `"basis": "usd-converted"`, then start collecting real readings with this session's baseline.

---

## 4. Draft standard "usage line"

One line, two forms. The **plan** form goes in continue prompts, the manifest table and todos Tracks; the **result** form goes in the worklog session entry. Points = % of the weekly all-models meter unless a model window is named.

**Plan form (continue prompt, under "Recommended model"):**
```
**Usage (est):** ~1.5 weekly pts (binds: Fable weekly) · ~12% of 5h · ctx ~60% · gate: start only if 5h < 60% and Fable-wk < 70% · stop & checkpoint at 2.0 pts · calibration: enrichment-dip (n=0, ×3 rule)
```

**Result form (worklog entry, last line):**
```
**Usage:** start 5h 6% · wk 30% · Fable 43% (2026-12-05 17:52) → end 5h 14% · wk 31% · Fable 45% (19:40) = ≤1 wk pt / ≤2 Fable pts / ≤8% 5h (shared meter: upper bound) · est was 1.5 → ratio ≤0.7 · ctx peak 48%
```

Rules for the line:
1. **Read, don't guess.** Both readings come from `get_usage` (interactive) or the ledger's last utilization row (headless). A missing reading is written `not read`, never estimated.
2. **Always "≤".** The meter is shared, so actuals are upper bounds unless the session ran alone.
3. **Name the binding window.** Whichever window (5h, weekly all, weekly per-model) would cross its cap first.
4. **Gate ≠ stop.** The gate is checked before *starting* fan-outs/passes; the stop is a budget ceiling for the Track. Quality halts (drift, tripwire) are separate and never resume automatically.
5. **Calibration tag.** Name the kind of work (Pass-1 unit, enrichment dip, mint gate, harvest drain, deploy) so `pace.py report --calibration` can group it.
6. Dollars are optional, in a trailing parenthesis, for reports only.

The manifest table in `progress/continue-prompts/README.md` gets one more column, **Usage est**, holding the plan form's first two numbers (e.g. "~1.5 pts / ~12% 5h").

---

## 5. Suggested sequence (if Matt greenlights)

1. **Conventions** (ranks 1–2): the usage line in the continue-prompt README, `/continue` step 0, `/endsession` step 1b, and the fan-out gate rule replacing the "fresh quota" memory. Docs-only. Apply first, so the D&E event-wiring Track becomes the first metered Track.
2. **`scripts/_ratelimit.py` + ledger fields + next-eligible fixes** (ranks 3, 5, 8-schema): one script-builder session with tests (the `tests/test_pace.py` pattern).
3. **longrun.sh cap gate + budget** (rank 4), smoke-tested with fake workers the way Quire's F2 dry run stopped at a 0.1-point budget.
4. **Retire the legacy wrappers / Stage 4 sleep memories** (rank 7) and **backfill/calibration** (rank 8) as cleanup.

Everything marked "defer until reused" belongs to finished Passes; retrofit only when a Track reopens them.
