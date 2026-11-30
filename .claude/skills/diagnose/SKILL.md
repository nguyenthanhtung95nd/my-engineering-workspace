---
name: diagnose
description: Disciplined diagnosis loop for hard bugs and performance regressions. Use for bugs that are flaky, not reproducible, or require bisection — not for straightforward errors. Reproduce → minimise → hypothesise → instrument → fix → regression-test.
---

# Diagnose

A discipline for hard bugs. Skip phases only when explicitly justified.

> **Scope:** Use this skill for hard bugs — flaky, not reproducible, or performance regressions needing bisection. For straightforward errors and test failures, the `debugger` subagent handles those faster.
>
> **Complement:** this skill is about **manufacturing a fast deterministic signal** when you don't have one. Once the loop exists but the cause is still unknown — or a fix attempt has already failed — the investigation discipline is the `debug-and-fix` skill: evidence ledger, 30 named strategies, and a hard rule against proposing a fix before the root cause is confirmed. Build the loop here, work it there.

When exploring the codebase, use the project's domain glossary to get a clear mental model of the relevant modules, and check ADRs in the area you're touching.

## Phase 1 — Build a feedback loop

**This is the skill.** Everything else is mechanical. If you have a fast, deterministic, agent-runnable pass/fail signal for the bug, you will find the cause — bisection, hypothesis-testing, and instrumentation all just consume that signal. If you don't have one, no amount of staring at code will save you.

Spend disproportionate effort here. **Be aggressive. Be creative. Refuse to give up.**

### Detect your stack first

Scan the project root for indicator files, then use the matching toolchain — it is faster and more deterministic than a generic approach.

| Indicator file | Stack | Preferred loop tools |
|----------------|-------|---------------------|
| `*.csproj` / `*.sln` | .NET | See .NET section below |
| `package.json` | Node / TypeScript | `jest --testNamePattern`, `vitest --reporter=verbose`, `npm test -- --watch` |
| `go.mod` | Go | `go test -run TestName -v -count=1` |
| `requirements.txt` / `pyproject.toml` | Python | `pytest -k test_name -s -x` |
| `Cargo.toml` | Rust | `cargo test test_name -- --nocapture` |

**For .NET — additional seams:**

| Seam | Technique |
|------|-----------|
| Fast unit loop | `dotnet test --filter "FullyQualifiedName~ClassName"` |
| Sub-2s loop on save | `dotnet watch test --filter "..."` |
| Full ASP.NET Core pipeline | `WebApplicationFactory<Program>` + `HttpClient` — no real server needed |
| N+1 / wrong query | `optionsBuilder.EnableSensitiveDataLogging().LogTo(Console.WriteLine)` or set log level `Microsoft.EntityFrameworkCore.Database.Command` → `Information` |
| Real DB required | Testcontainers — spin up a SQL Server / Postgres container inside the test |
| Lambda + SQS | Save raw SQS event JSON from CloudWatch; replay via `Function.FunctionHandler()` in a local xUnit test |

### Ways to construct one — try them in roughly this order

1. **Failing test** at whatever seam reaches the bug — unit, integration, e2e.
2. **Curl / HTTP script** against a running dev server.
3. **CLI invocation** with a fixture input, diffing stdout against a known-good snapshot.
4. **Headless browser script** (Playwright / Puppeteer) — drives the UI, asserts on DOM/console/network.
5. **Replay a captured trace.** Save a real network request / payload / event log to disk; replay it through the code path in isolation.
6. **Throwaway harness.** Spin up a minimal subset of the system (one service, mocked deps) that exercises the bug code path with a single function call.
7. **Property / fuzz loop.** If the bug is "sometimes wrong output", run 1000 random inputs and look for the failure mode.
8. **Bisection harness.** If the bug appeared between two known states (commit, dataset, version), automate "boot at state X, check, repeat" so you can `git bisect run` it.
9. **Differential loop.** Run the same input through old-version vs new-version (or two configs) and diff outputs.
10. **HITL script.** Last resort. If a human must click, drive _them_ with `scripts/hitl-loop.template.ps1` so the loop is still structured. Captured output feeds back to you.

Build the right feedback loop, and the bug is 90% fixed.

### Iterate on the loop itself

Treat the loop as a product. Once you have _a_ loop, ask:

- Can I make it faster? (Cache setup, skip unrelated init, narrow the test scope.)
- Can I make the signal sharper? (Assert on the specific symptom, not "didn't crash".)
- Can I make it more deterministic? (Pin time, seed RNG, isolate filesystem, freeze network.)

A 30-second flaky loop is barely better than no loop. A 2-second deterministic loop is a debugging superpower.

### Non-deterministic bugs

The goal is not a clean repro but a **higher reproduction rate**. Loop the trigger 100×, parallelise, add stress, narrow timing windows, inject sleeps. A 50%-flake bug is debuggable; 1% is not — keep raising the rate until it's debuggable.

If after 3 attempts the rate stays below ~10%, treat this as "cannot build a loop" and fall through to the section below.

### When you genuinely cannot build a loop

Stop and say so explicitly. List what you tried. Ask the user for: (a) access to whatever environment reproduces it, (b) a captured artifact (HAR file, structured log export, Application Insights trace, SQS DLQ message body, core dump, screen recording with timestamps), or (c) permission to add temporary production instrumentation. Do **not** proceed to hypothesise without a loop.

Do not proceed to Phase 2 until you have a loop you believe in.

## Phase 2 — Reproduce

Run the loop. Watch the bug appear.

Confirm:

- [ ] The loop produces the failure mode the **user** described — not a different failure that happens to be nearby. Wrong bug = wrong fix.
- [ ] The failure is reproducible across multiple runs (or, for non-deterministic bugs, reproducible at a high enough rate to debug against — ≥ 10%, see Phase 1).
- [ ] You have captured the exact symptom (error message, wrong output, slow timing) so later phases can verify the fix actually addresses it.

Do not proceed until you reproduce the bug.

## Phase 3 — Hypothesise

Generate **3–5 ranked hypotheses** before testing any of them. Single-hypothesis generation anchors on the first plausible idea.

Each hypothesis must be **falsifiable**: state the prediction it makes.

> Format: "If <X> is the cause, then <changing Y> will make the bug disappear / <changing Z> will make it worse."

If you cannot state the prediction, the hypothesis is a vibe — discard or sharpen it.

**Show the ranked list to the user before testing.** They often have domain knowledge that re-ranks instantly ("we just deployed a change to #3"), or know hypotheses they've already ruled out. Cheap checkpoint, big time saver. Don't block on it — proceed with your ranking if the user is AFK.

**If all 3–5 hypotheses die and you have no new ones, the loop has done its job and the investigation hasn't.** Switch to `debug-and-fix` — its strategies 13–23 (follow the data, question everything, experiment, build your own tools) are a toolbox for exactly this state, and its evidence ledger stops you re-testing what you already ruled out. Keep running this loop as the signal while you work there.

## Phase 4 — Instrument

Each probe must map to a specific prediction from Phase 3. **Change one variable at a time.**

Tool preference:

1. **Debugger / REPL inspection** if the env supports it. One breakpoint beats ten logs.
2. **Targeted logs** at the boundaries that distinguish hypotheses.
3. Never "log everything and grep".

**Tag every debug log** with a unique prefix, e.g. `[DEBUG-a4f2]`. Cleanup at the end becomes a single grep. Untagged logs survive; tagged logs die.

**Perf branch.** For performance regressions, logs are usually wrong. Instead: establish a baseline measurement (timing harness — `Stopwatch`/`BenchmarkDotNet` in .NET, `performance.now()` in JS, `time.perf_counter()` in Python — or a profiler / query plan), then bisect. Measure first, fix second.

## Phase 5 — Fix + regression test

Write the regression test **before the fix** — but only if there is a **correct seam** for it.

A correct seam is one where the test exercises the **real bug pattern** as it occurs at the call site. If the only available seam is too shallow (single-caller test when the bug needs multiple callers, unit test that can't replicate the chain that triggered the bug), a regression test there gives false confidence.

**If no correct seam exists, that itself is the finding.** Note it. The codebase architecture is preventing the bug from being locked down. Flag this for the next phase.

If a correct seam exists:

1. Turn the minimised repro into a failing test at that seam.
2. Watch it fail.
3. Apply the fix.
4. Watch it pass.
5. Re-run the Phase 1 feedback loop against the original (un-minimised) scenario.

## Phase 6 — Cleanup + post-mortem

Required before declaring done:

- [ ] Original repro no longer reproduces (re-run the Phase 1 loop)
- [ ] Regression test passes (or absence of seam is documented)
- [ ] All `[DEBUG-...]` instrumentation removed (`grep` the prefix)
- [ ] Throwaway prototypes deleted (or moved to a clearly-marked debug location)
- [ ] The hypothesis that turned out correct is stated in the commit / PR message — so the next debugger learns

**Then ask: what would have prevented this bug?** If the answer involves architectural change (no good test seam, tangled callers, hidden coupling), hand off to the `/improve-codebase-architecture` skill with the following:

- **Defect pattern**: what structural problem allowed this bug to exist (e.g. "no test seam at service boundary", "hidden coupling between X and Y")
- **Affected files**: paths of the modules involved
- **Root cause**: the hypothesis that proved correct
- **Suggested seam**: where an interface should be introduced to prevent recurrence

Make the recommendation **after** the fix is in, not before — you have more information now than when you started.
