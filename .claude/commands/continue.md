Resume a specific work track from a continue prompt.

## No argument: priority-based selection

If no argument is given:

1. Read `working/todos.md` and scan for unchecked items (`- [ ]`) that have a `→ continue:` reference on the next line. These are the active work tracks with resumption context.
2. List them in the order they appear in todos.md (which reflects priority — items higher in the file are higher priority).
3. Also list any continue prompts in `progress/continue-prompts/` that are NOT referenced from todos.md (orphaned prompts — may be standalone tasks like backfills).
4. Recommend the highest-priority linked item, but ask the user which one to run.

## With argument: substring match

If an argument is given, find the matching continue prompt file in `progress/continue-prompts/`. Match by substring — e.g., "backfill" should match `2026-04-24-backfill-session-details.md`. If the match is ambiguous, list the candidates and ask. If no match, list all available prompts.

## Execution

Once a continue prompt is selected:
0. **Read the continue prompt file in full** (its **Usage (est)** line is needed in step 1).
1. **Read the meter (start reading).** Call `mcp__ccd_session_mgmt__get_usage` and echo one line: `5h N% · wk N% · <model> wk N% · ctx N%` with the time. Also write that line into the session's draft worklog entry or a scratch file — chat context alone can be lost to auto-compact; each commit's `Usage:` line (CLAUDE.md First Steps 6) differences against it. **Binding weekly** = the higher of weekly all-models and the session model's weekly at read time. Compare with the prompt's **Usage (est)** line: if the estimate would push the binding window over its gate, or 5h ≥ 60% / binding weekly ≥ 70% already, say so before starting — Matt decides; never silently defer or downsize. If no one is there to answer (unattended run), do not start graph-mutating or fan-out work: write a checkpoint saying which gate failed and stop. If the prompt has no usage line, note "not estimated" and proceed.
2. Run the normal session startup steps from CLAUDE.md (read architecture.md, worklog.md, todos.md)
3. Execute the work described in the continue prompt
4. **Before any fan-out (≥3 parallel subagents) or any pass over ~20 min, re-read the meter.** Fan out only if 5h < 60% and the binding weekly window < 70%; otherwise run sequentially in batches of 2–3, say so in chat (one line: which gate, what reading), and re-read between waves. On each re-read, also compare usage so far (from the start reading) against the prompt's "stop & checkpoint at N pts" ceiling, if it has one: at or over it, checkpoint and stop. At ~70% context, write the checkpoint/handoff before auto-compact (92%), not after.
5. Every commit is a checkpoint (CLAUDE.md First Steps 6): `Usage:` line in the commit body + this session's worklog entry updated in the same commit. `/endsession` is optional extra wrap-up.

Argument: $ARGUMENTS
