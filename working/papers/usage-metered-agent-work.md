# Budgeting Agent Work in Plan-Usage Points: From Blind Pacing to Metered Fleets

*Concept paper draft, 2026-12-05. Matt Noth. Companion to the unreleased Weirwood Network paper.*

## Abstract

Long-running LLM agent work has three budgets: money, rate-limit windows and context. When agents run on a subscription plan, the constraint that actually stops the work is the plan's usage windows (a rolling five-hour limit and a weekly limit), not the dollar cost. Two of my projects are a case study in what changes once agents can read those windows. **Weirwood Network** is an ASOIAF knowledge graph built with Claude Code agents. It paced bulk LLM passes blind, using fixed sleeps, crash-and-retry supervisors and dollar estimates recorded after the fact. **Quire** is a desktop writing app built by a script-run agent fleet that began as a port of Weirwood's batch tooling. It reads the plan meter from every agent call and budgets features in **points**, where 1 point is 1% of the weekly meter. It starts no work above a usage cap and pauses until the window resets instead of hitting a wall. Interactive agent sessions can now read the same meter, plus how full their own context window is. So the metered discipline can extend from headless fleets to every planned piece of agent work. I propose usage points as the planning unit for agent work: estimated up front, measured with before/after readings, gated by caps, and calibrated over time.

## 1. The problem: the real budget was invisible

A one-person project that uses agents heavily runs into the plan's usage limits long before any dollar figure matters. Weirwood's own telemetry shows how that played out:

- A worker hit the five-hour wall after about **2,100 seconds** of worker time, roughly $4–5.60 of API-equivalent spend.
- First estimates were **low by 2–7×**. The working rule became "multiply first estimates by 3, and assume a 5–7% crash rate and a 5-hour wall per worker."
- Recorded spend was about **$770–830**. Smoke tests and spend gates avoided about **$4,400** of wasted runs.

The agents couldn't see the meter, so every control was either a guess or a reaction after the fact.

## 2. Era 1: blind pacing (Weirwood)

Weirwood's bulk passes covered chapter extraction (339 units on Opus), wiki ingestion (74 buckets) and edge classification (62 batches). They ran as `claude -p` subprocesses under a small toolkit:

| Mechanism | What it did | Blind spot |
|---|---|---|
| `longrun.sh` supervisor | Reran the worker by exit code: 0 done, 2 rate-limit wall (sleep), 10 more work, anything else a crash (give up after 5 in a row) | Learned it hit a wall only by hitting it |
| `STAGE4_SLEEP_BETWEEN` | Fixed sleeps between batches: 1200 s default, 600 s burst, 3600+ s conservative | A constant, not a reading |
| `stage4-run-forever.sh` | Kept retrying overnight until runs got past rate-limit walls | Spent the night waiting on walls |
| "Sequential near spend caps" rule | Fan out only "with fresh quota" | "Fresh" was a human guess |
| `pace.py` ledger | One JSONL row per unit: seconds, tokens, cost, exit reason | Dollars, recorded afterwards |

**Failure modes I learned the hard way.**
- **Treat a wall as real only on a positive signal.** Once a silent exit 1 was read as a wall, and **324 items were wrongly marked done.** The opposite mistake happened too.
- Under `set -e` and `pipefail`, the first wall killed the worker and left orphaned locks.
- A drift check had to halt the run with "do NOT auto-resume". Recovering from a rate limit is safe to automate; recovering from a quality failure is not.

## 3. Era 2: metered fleets (Quire)

Quire's build fleet (ADR-0009) ports Weirwood's supervisor, atomic writes, ledger, output checks and stream printer to TypeScript. It changes the budget model.

**The signal was already in the stream.** With `claude -p --output-format stream-json`, every call emits a `rate_limit_event`. Its `unifiedWindows.five_hour.utilization` and `.seven_day.utilization` give the plan's current share of each window. The runner writes both to the ledger on every call.

**Caps gate the start, not the run.** Two settings, five-hour and seven-day shares, typically `0.8,0.7`. No new unit starts above either one. Units already running finish. Over a cap, the supervisor sleeps until the window's reported reset time and then resumes, instead of stopping to ask the owner.

**Points as the planning unit.** 1 point is 1% of the weekly meter, about $12 at list price. A typical fleet unit costs about $4, a third of a point. Each feature record declares `budget_points`. Once 80% is spent, units on its cut list stop starting, and past 100% nothing new starts. Saying "yes" to a feature means saying yes to its unit list *and* its point budget.

**Why not dollars.** (1) The plan meter is the constraint that binds. (2) The CLI couldn't price a newly released model: it reported `costBasis: "unknown"` and a figure several times too high. Dollars stay in the ledger for reports. Points drive decisions.

**Results.**
- *First P1 night:* the fleet's share was at most **4 weekly points for 10 merged units plus 8 plan PRs** (about 0.4 points per unit) and 3–4 five-hour points per unit. That was measured with before/after readings while other sessions were also running.
- *Feature s13 (Full history):* **22 of 22 units merged, 3.97 of an 8.9-point budget**, 143 agent calls, $47.64 at list price. That was about five hours of building, including one three-hour cap pause. The five-hour cap tripped at 0.88 against a 0.8 cap, and I lifted it for exactly one run, until a fresh reading came in.
- *Planning by points:* a week's plan was written as "about 18 points on top of this session's 3; the meter was at 45% this morning."

**Measurement pitfalls.**
- **Read the status field, never a substring.** `overageStatus` can say `"rejected"` while `status` says `"allowed"`.
- **The meter is shared.** Other sessions draw on it at the same time, so per-run cost is an *upper bound* ("at most N points").
- A reading without a reset time has to be held as valid for a full window.

## 4. Era 3: every session can read the meter

Claude Code sessions can now read the plan meter and their own context window directly. Here is a real reading from an interactive Weirwood session:

| Window | Used | Resets in |
|---|---|---|
| Five-hour | 3% | 4h 48m |
| Weekly, all models | 30% | 1d 16h |
| Weekly, one model (Fable) | 43% | 1d 16h |
| Extra usage | $0.15 of $20 | — |
| This session's context | 32% of 400k tokens | auto-compacts at 92% |

Before this, only a headless fleet parsing stream events could budget in points. Now the orchestrating session itself can. That matters because a lot of agent work never goes through a fleet runner: design sessions, enrichment tracks, subagent fan-outs, overnight passes started by hand.

**Two new budgets come into view:**
1. **Per-model weekly windows.** A model-specific limit can bind before the all-models one (43% against 30% above). So choosing a model also decides which budget the work draws from.
2. **Context as a budget.** A session can see how close it is to compacting and plan a handoff, instead of finding out after the fact.

## 5. Proposal: usage points as the unit for planned agent work

1. **Estimate in points, not dollars.** Every track or feature carries an estimate in points against the five-hour and weekly windows, for example "~5% of 5h, ~1 weekly point". Dollars are a secondary column for reports.
2. **Take readings at both ends.** Read the meter at the start and end of the session, and before any stop it is told to make. Record the difference as the actual cost, stated as an upper bound when other sessions were running.
3. **Gate before fanning out.** Before a subagent fan-out or a long pass, read the meter and refuse to start above a cap. Pause until the reset; don't crash into the wall.
4. **Calibrate.** Compare estimates with actuals per kind of work. Weirwood's "multiply by 3" was a stand-in for calibration it couldn't do.
5. **Spend the cheapest window first.** Route work by which window has headroom, not only by what the model can do.
6. **Keep quality halts separate from usage pauses.** Pause and resume for rate limits; for drift or a failed tripwire, stop with "do not auto-resume".

## 6. Open questions and future work

- **Attribution on a shared meter.** Can concurrent sessions tag their consumption, or is "at most N points" the best achievable?
- **Estimate accuracy over time.** Does calibration bring Weirwood's 2–7× error down to something you can plan with?
- **Audit and retrofit Weirwood.** Replace the fixed sleeps, the run-forever wrapper and the "fresh quota" judgment calls with metered gates, and backfill estimate/actual pairs for past tracks where readings exist.
- **Context-aware handoff.** Use context fill as a trigger to hand off before compaction loses detail.

## Appendix: evidence pointers

- Weirwood: `scripts/longrun.sh`, `scripts/pace.py`, `scripts/stage4-haiku-run.py`, `scripts/stage4-run-forever.sh`, `working/telemetry/*.jsonl`. Measured costs are summarized in Quire's `build-plans/weirwood-survey.md`.
- Quire: `docs/adr/0009-build-fleet.md` (point 9: budget by plan usage windows), `docs/work/fleet-plan.md` ("Points"), `docs/work/fleet-design.md` (run notes, smoke test, the usage-caps gotcha), `scripts/fleet/launcher.ts` (`unifiedWindows` parsing), `scripts/fleet/features.ts` (`budget_points`, cut at 80%), `scripts/fleet/ledger.ts`.
