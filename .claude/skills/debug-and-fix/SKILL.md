---
name: debug-and-fix
description: Systematic debugging discipline — Reproduce → Probe → Examine → Fix. Use when the root cause is still unknown, when a previous fix attempt failed, or when you are about to guess. Enforces evidence discipline — facts vs. hypotheses vs. confirmed root cause — and forbids proposing a fix without evidence. Not for a straightforward error, stack trace, or test failure whose cause is likely obvious — the `debugger` subagent is faster. Not for building a repro loop for a flaky, non-reproducible, or bisection-bound bug — that is the `diagnose` skill; come back here once the loop exists.
---

# Debug and Fix

A systematic discipline for finding and fixing bugs. This is a mindset and a method, not a
language guide — it applies to any codebase, any stack, any kind of defect.

## Why a workflow at all

A bug shows up, and you start poking around: checking a likely spot, trying a change, checking
another spot, trying another change. An hour later you're no closer — and you're not even sure
what you've ruled out. That is what debugging without a plan looks like.

A workflow fixes three things. It ensures you **gather every essential detail**, it **splits the
work into distinct steps** so you can focus on one at a time (and often finish faster), and it
gives you **confidence the bug is genuinely fixed** rather than hidden.

## Prime directives

These hold for every bug, in every phase.

1. **Every bug has a cause.** Computers are deterministic, so bugs cannot be truly random events.
   The reason may be complicated and separated from the symptom by several layers of indirection,
   but a connection must exist. Your job is to trace it.
2. **You are responsible for this bug.** Don't blame the user, the compiler, or someone else's
   code. A third-party system that many people have tested and used is *less* likely to be broken
   than code written for this specific project. Assume it's your (or your team's) fault and step up.
3. **If a bug was sighted, it's probably real.** Don't push back because the description is thin
   or because the functionality "surely can't be broken."
4. **You must start with reproduction.** You cannot effectively investigate anything you cannot
   trigger. Reproduce first, reproduce constantly, reproduce last to confirm the fix.
5. **Don't jump to a fix.** A fix proposed before the root cause is confirmed is a guess. A bug
   that disappears by accident — because adding log statements changed the timing, for example —
   has not been fixed. Never ship that on purpose. Understand the root cause and resolve it properly.
6. **Fix only one bug at a time.** The change you commit should contain only what is necessary to
   address this specific problem.

## Evidence discipline — the core of the method

Separate what is *known* from what is *suspected*, continuously and out loud.

A bug's symptoms must be recorded as an objective description of what was observed, free of
theories about why — theories stated as observations bias the investigation and hide the actual
cause. The same rule applies to your own notes and to anything you tell a colleague: always
distinguish your theories from your facts.

**Maintain a visible ledger throughout the session.** Label every statement as exactly one of:

| Label | Meaning | Promotion rule |
|-------|---------|----------------|
| **FACT** | Directly observed — in the debugger, in output, in a log, in the data, in version history. | State it together with *how* it was observed. |
| **HYPOTHESIS** | A theory not yet tested. | Becomes FACT or RULED OUT only through a stated test. Never the basis for a fix. |
| **RULED OUT** | Tested and disproved, or a system eliminated via a shortcut. | Record *why*, so it is never re-investigated. |
| **ROOT CAUSE** | The factor that, if eliminated, would prevent the bug from occurring — confirmed. | Must pass the root-cause gate below. |

Write every hypothesis in this three-question form *before* testing it:

1. What is the hypothesis?
2. How are you going to test it?
3. Once you've proven or disproven it, what can you learn?

**Explain your reasoning at every step.** Before applying a strategy, state which phase you're in,
which strategy you're choosing, and why that strategy fits the evidence you have.

**The root-cause gate.** Two standards are acceptable, in order of preference:

- *Ideal* — you fully understand the bug: exactly how it came to be, how it triggers its symptoms,
  and therefore what the root cause is.
- *Acceptable when full understanding isn't affordable* — the root cause is the spot where you can
  make changes that fix the bug, and there are no obvious underlying areas that could be responsible.

Anything weaker than one of these is still a HYPOTHESIS. Say so plainly.

## The four phases

Run them iteratively, not as a one-way march. The numbering suggests an order but does not mandate
one — except that you always start by reproducing. You enter the cycle by accepting responsibility,
and you leave it from **Reproduce**, not from Fix: you are done only when you can no longer make
the bug happen.

```
   Accept responsibility ──┐        ┌──→ Success!
                           ↓        │
                       1. Reproduce ┘
                        ↑         ↘
                   4. Fix           2. Probe
                        ↖         ↙
                        3. Examine
```

In practice you will also loop between **Probe** and **Examine** in short iterations, and drop back
to **Reproduce** at any time.

### Phase 1 — Reproduce

**Goal:** make the bug happen on demand, fast enough to iterate on.
**Strategies 1–3** → [phase-1-reproduce.md](reference/phase-1-reproduce.md)

*Exit gate:* you can trigger the bug reliably enough to study, and you know which steps are
essential to it. If you genuinely cannot reproduce it, send it back to the QA team or original
reporter — do not guess at a fix.

> **Handoff — when reproduction is the hard part.** If two or three attempts leave you without a
> reliable trigger — the bug is flaky, only appears in an environment you can't drive, or needs
> bisection to even locate — stop here and switch to the `diagnose` skill, whose Phase 1 is
> entirely about manufacturing a fast deterministic signal and carries the stack-specific seams
> (test filters, `WebApplicationFactory`, EF Core command logging, replaying a captured event).
> **Come back to Phase 2 here once you have a loop you believe in.** Those two skills are
> complements: `diagnose` builds the signal, this skill works it.

### Phase 2 — Probe

**Goal:** find an **entry point** — anything connecting the bug's symptoms to the program's
sources, because those sources are the only places you can fix the bug. Probing means covering a
large amount of ground quickly to find a spot worth digging into. Keep an open mind: the entry
point may be in code, assets, configuration, or documentation.
**Strategies 4–12** → [phase-2-probe.md](reference/phase-2-probe.md)

*Exit gate:* you have a specific spot in the sources that plausibly relates to the symptoms — and
you can say why it's plausible.

### Phase 3 — Examine

**Goal:** study that entry point in detail until you reach the root cause. This phase is
detail-focused where probing was broad. Expect to chase the bug across assets, code, and
configuration, and to bounce back to Probe whenever a new question opens up.
**Strategies 13–23** → [phase-3-examine.md](reference/phase-3-examine.md)

*Exit gate:* the root-cause gate above.

### Phase 4 — Fix

**Goal:** eliminate the root cause, then verify by returning to Phase 1.
**Strategies 24–30** → [phase-4-fix.md](reference/phase-4-fix.md)

*Exit gate:* the verification protocol in the fix reference — reproduce several times, undo the
change and confirm the bug returns, reapply it, and test the change in isolation — plus all three
of:

- **A regression test exists at a correct seam**, written *before* the fix and watched to fail.
  A correct seam exercises the real bug pattern as it occurs at the call site; a test that can't
  replicate the chain that triggered the bug gives false confidence. **If no correct seam exists,
  that itself is the finding** — say so explicitly and name what structural problem blocks it.
  A fix carrying neither the test nor that finding is not done
  ([`rules/testing.md`](../../rules/testing.md), [`rules/checklist.md`](../../rules/checklist.md)).
- **All debug instrumentation is removed.** Tag every probe you add with a unique searchable
  prefix — `[DEBUG-a4f2]` — so cleanup is a single search and nothing survives into the diff.
  Anything you deliberately keep (strategy 8) must be switched off by default and called out.
- **Someone other than you confirms it.** **Whoever debugged the bug never closes it themselves.**
  Running as an agent, you do not close it either: hand the fix back to the user with the ledger
  and the causal chain, and run `/code-review` on the diff. Confirmation by the original reporter,
  in their environment, is still the standard to aim for.

## Choosing a strategy

The 30 strategies are a toolbox, not a sequence. Pick by what you currently lack.

| What you're missing | Reach for |
|---|---|
| A reliable trigger | 1 Reproduce the Bug Yourself |
| Fast iteration | 2 Shorten the Feedback Loop · 3 Automate the Reproduction |
| Any starting point at all | 4 Try Shortcuts · 11 Search in All Files |
| Outside knowledge | 5 Search the Internet · 10 Ask Colleagues for Help |
| "It worked before" | 6 Check Version Histories |
| Live visibility | 7 Attach the Debugger by Default · 13 Step Through the Code |
| The program to tell you itself | 8 Instrument the Program · 21 Debug with Print Statements |
| Determinism (the bug looks "random") | 9 Remove Randomness |
| A crash you can't catch live | 12 Collect Crash Dumps |
| Understanding of the logic | 14 Read the Code |
| Where the data goes wrong | 15 Follow the Data |
| A culprit you've been assuming is innocent | 16 Question Everything |
| Proof for a theory | 17 Experiment |
| To stop losing your place | 18 Keep a Debugging Log |
| Visibility no existing tool gives | 19 Build Your Own Tools · 22 Use Off-the-Shelf Tools |
| Less noise, or something to hand to support | 20 Build a Minimal Repro |
| A fresh perspective | 23 Talk It Through |

**Know when to change strategy.** Time-box shortcuts to about an hour. Move on after two or three
of them, or as soon as your guesses stop being based on experience and start being desperate.
Before asking a colleague, spend at least 20 minutes investigating yourself — but if you've been
completely stuck that whole time, reach out. It is better to risk asking too early and often than
asking too late or not at all.

## Common root causes

Check these categories as you work — a non-exhaustive starting point: **bad data · bad references ·
bad logic · edge cases · floating-point inaccuracies · stale code or assets · wrong timing or order
· unclear or bad requirements · user experience issues.** Details and the symptoms of each are in
[workflow-and-root-causes.md](reference/workflow-and-root-causes.md).

## Anti-patterns

- **Fixing without reproducing.** Fixing the bug correctly then becomes more luck than anything else.
- **Shipping an accidental fix.** Log statements that make a bug vanish changed the timing or the
  memory layout; they did not fix anything. Treat it as a clue, never as a solution.
- **Chasing the unlikely culprit first.** A heavily used third-party library is less likely to be
  broken than your use of it — but equally, never treat *any* code as above suspicion (strategy 16).
- **Endless shortcuts.** Repeatedly guessing without progress keeps you from starting the real
  investigation.
- **Context-switching between leads.** Follow one lead to the end; write new ideas down instead of
  chasing them immediately.
- **Modifying code so much you break the reproduction.** Confirm the bug still reproduces after each
  change.
- **Getting lost in irrelevant details.** Keep an eye on the goal; follow only meaningful leads.
- **Closing your own bug.** It must go back to a neutral party to verify.
- **Stopping at the workaround.** The band-aid isn't going to hold for long.
- **Assigning blame.** It is never helpful; work constructively and improve the system instead.

## Reference files

| File | Contents |
|---|---|
| [workflow-and-root-causes.md](reference/workflow-and-root-causes.md) | The four phases in depth, the nine common root causes, bug-report anatomy, team process |
| [phase-1-reproduce.md](reference/phase-1-reproduce.md) | Strategies 1–3 |
| [phase-2-probe.md](reference/phase-2-probe.md) | Strategies 4–12 |
| [phase-3-examine.md](reference/phase-3-examine.md) | Strategies 13–23 |
| [phase-4-fix.md](reference/phase-4-fix.md) | What makes a great fix, the verification protocol, strategies 24–30 |
| [case-studies.md](reference/case-studies.md) | Real investigations — process, failed attempts, root cause, fix |

## Scope

This skill governs **investigation method only**. It is language- and platform-agnostic by design.
Any code you write as a result still follows the workspace engineering standards in
`.claude/rules/` — error handling, async and cancellation, naming, testing, and safe modification.
