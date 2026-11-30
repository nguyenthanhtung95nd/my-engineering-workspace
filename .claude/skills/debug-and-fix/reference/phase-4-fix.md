# Phase 4 — Fix (Strategies 24–30)

Your role shifts here: from finding the problem to building the solution. The goal is to eliminate
the bug and all of its symptoms in a way that is robust, maintainable, and stable.

**If you can't remove the bug, go back to the earlier phases and learn more about it.** An
unsuccessful fix is usually a sign that the root cause isn't actually confirmed.

---

## What makes a great fix

| Attribute | Meaning |
|---|---|
| **Minimal** | Changes the sources as little as possible. |
| **Complete** | Removes the root cause, eliminating **all** of the symptoms. |
| **Permanent** | Keeps the bug from returning, and prevents similar mistakes. |
| **Clear** | The team can understand why and how it solves the root cause. Where it can't be obvious, document it and link the documentation from the code. |
| **Tested** | You and QA have confirmed the other attributes hold. |
| **Timely** | Users don't wait an unreasonable time for it. |

> **These conflict, and timeliness conflicts with the rest most often.** If the bug drives users
> away before you ship, the eventual quality of the solution is irrelevant. **But still pursue the
> lasting fix afterward**, or you'll be back here on a related bug shortly.

**Fix only one bug at a time.** A commit should contain only what this problem requires — otherwise
nobody can understand it, and nobody can revert it cleanly if it has side effects.

**Make it future-proof.** Will it hold under different data volumes or shapes, different user
populations, and the features you already know are coming?

### Why a sustainable fix is sometimes out of reach

Five constraints. Any combination may mean the ideal solution isn't available — **in which case it
is legitimate to address the symptoms and schedule the real fix.**

1. **Time pressure** — an imminent release, or multiple people blocked.
2. **Limited control** — you can only change one side of an interface, or the cause is in data or a
   system you don't own.
3. **Scale of change** — the correct fix requires restructuring far out of proportion to the bug.
4. **Missing expertise** — the area needs knowledge nobody available has, and with older code the
   people who had it may be gone.
5. **Technical constraints** — the fix needs resources the target environment doesn't have.

### Make it revertible

A clean, minimal change is easier to roll back than a sprawling one. You will need to revert if the
fix doesn't work, and also **if its side effects cause more trouble than the original symptoms.**

> **There's a second reason to keep it revertible: temporarily undoing it is how you prove it was
> actually responsible for the improvement.**

### Address the real root cause

Debugging is strongly associated with code, so that's where people expect the fault. **But bugs also
come from broken assets, misconfiguration, specifications, and team processes.** Make sure your fix
targets whichever it actually was.

**Ensure the remedy corrects only this bug.** If it has wider implications, get agreement from the
affected areas and tell everyone who will be surprised when behavior changes — which also gives them
a chance to contribute.

---

## The verification protocol

The exit gate for the whole workflow. Do all of it.

1. **Run the reproduction several times.**
2. **Undo the change and confirm the bug returns.**
3. **Reapply it** and confirm it goes away again.
4. **Test it in isolation.** Revert your other local modifications so only the fix remains, then
   test again. **This proves the fix doesn't depend on some incidental change you made along the
   way.**
5. **If there are multiple causes, untangle them one at a time.** Code and data can both contribute
   to one symptom, and both need correcting. **Commit them separately** so each is understandable
   and revertible on its own.
6. **Have someone else confirm it** — ideally the reporter, in their environment. Otherwise you risk
   having fixed a related problem, or something that was never broken. If they can't confirm, it
   comes back to you.

**Separately, test for side effects.** This is a *different activity* from verifying the fix, and
you have to ask for it specifically (see strategy 24).

---

## Strategy 24 — Just Fix It

> **How?** Surgically remove the root cause. For anything larger, bring in the people who own the
> affected areas.
>
> **Why?** Cleanly removing the cause makes the system better, gives future work a solid foundation,
> and stops the bug returning unexpectedly.

### Remove the cause

Removing the root cause properly prevents recurrence, prevents similar defects, **and sometimes
fixes other problems you hadn't connected.** That requires understanding both the cause and how it
connects to the symptoms.

> A library wrote valid-looking files that other software intermittently rejected. The cause: one
> field name differed from the specification by its capitalization. **Finding it took a long time;
> fixing it took seconds.** Investigation cost and fix cost are unrelated — don't judge either by
> the other.

If the surgical fix would require restructuring or recreating a lot of work, **a stopgap buys time**
(strategies 28 and 30) — but then come back and do it properly.

### Change the sources, not the artifacts

> **The fix must go into the sources.** Automated or manual steps will regenerate artifacts and
> silently discard changes made there — and you may not notice until long after you've forgotten the
> details.

Experimenting in intermediate artifacts is a legitimate way to evaluate a fix quickly (strategy 17).
**Once it works, move it to the source of truth.**

**Be certain before you change anything.** A wrong fix can leave the cause in place or worsen it,
and then all the work has to be undone.

### Know what kind of change you're making

- **A code change** — from a one-line correction to restructuring a subsystem.
- **A missing feature.** Sometimes the correct response to a bug report is a feature. **But this
  shouldn't become routine** — people file features as bugs because it's a faster route to being
  scheduled. Redirect them to the proper channel.

> A setup tool appeared to hang when installing a component. The cause was that another version was
> already present. That turned a bug report into a feature request: detect existing installations and
> either report or remove them. **The developer unblocked the colleague manually first, then
> scheduled the feature.**

- **A data or asset correction** — plus possibly new guidelines, if a conforming asset still fails.
- **A design or architecture change** — when the structure itself produces the defect. Expect
  substantial follow-on work.
- **A specification change** — which may force changes in every system implementing it, plus
  migration of existing data. **The later you find this, the more expensive it gets.**

> A system hit precision limits because positions were stored in a type too small for the distances
> involved. The team rescaled everything — code and all assets — by a constant factor. **Months
> later they had to revert all of it**, because the new scale conflicted with the defaults of
> surrounding tools. The real fix was to keep positions relative to a moving reference point instead.
> **A fix can address the root cause and still be the wrong fix**: that one was complete but not
> minimal, and it broke an implicit contract with everything around it.

- **A process change.** If your workflow made the mistake easy, change the workflow.

**Collaborate when the change is large.** Give helpers the full picture — cause, plan, and their
part — or they can't make decisions. This works when the solution decomposes; **changes that build
on each other require working closely rather than in parallel.** And when the area isn't yours, get
the owner's opinion or let them do it.

### Test for side effects

> **Even a correct, elegant fix can break things.** Other parts may have come to depend on the buggy
> behavior, or on its symptoms as a signal.

After fixing, re-run the reproduction *and* confirm the system still behaves correctly elsewhere.
**Ask QA to test a build containing only your change** — they know the system best and will spot
collateral damage fastest. Tell them what you changed so they know where to look.

**Make comparison easy.** Provide a way to switch between old and new behavior, ideally at runtime.
Where that's impossible, run two instances side by side and perform the same actions in both.

---

## Strategy 25 — Share What You've Learned

> **How?** Share the fix and the reasoning. Then work out how the cause got in.
>
> **Why?** It makes the whole team better at this, and lets you prevent the next instance instead of
> debugging it.

Knowing how the defect entered gives you two things: **you can teach**, so others avoid the same
mistake, and **you can harden the system**, so the mistake becomes impossible — or at least loud.

### Document it

1. **Write a real commit message.** Root cause, symptoms, and solution; the affected components by
   name; the bug identifier. **This is what makes history searchable later** when someone bisects to
   your commit.
2. **Update the bug tracker** with the same substance, rephrased for a less technical audience.
3. **For significant fixes, write a document** and store it with the project documentation —
   enough for someone to solve a similar problem without redoing your work.
4. **Comment the code**, and link the bug report, so the next person to touch that area knows it's
   hazardous.
5. **Tell people.** A stand-up or regular meeting is usually enough; schedule something dedicated for
   a complex fix with wide impact. Show where the cause was, how it produced the symptom, and what
   made it hard.

> One team made this a standing agenda item: each fortnight, someone presents the most interesting
> bug they fixed, sometimes letting the room guess the cause first. **It normalizes talking about
> mistakes, and people remember the lesson far better than a written note.**

### Find what produced the cause

> **Assume nobody knowingly introduced it.**

Two categories, with **different remedies**:

- **Ignorance** — they didn't know the right way, or were given wrong information. → **Education.**
- **Oversight** — they knew, but forgot, missed it, or didn't see all the factors. → **Process and
  tooling.**

A third exists: **knowingly accepting risk under deadline pressure.** That's technical debt, and it
should have been recorded as such.

**How to investigate:** examine what the change produced; read the history around the originating
commit (what was the intent, what else changed, was it one change or several?); study the component
itself; compare the documentation against the implementation, **and check whether the requirements
were contradictory or unclear — flawed information cannot produce correct work**; look at the
circumstances, since defects cluster near deadlines, absences, and competing priorities.

**Then talk to people.** Ask what led to it — ideally the person involved, who may well be you.
People often don't remember, so ask specifics: what instructions were they working from, what did
they know about the dependencies. Others may have noticed factors the person didn't. **For
significant defects, run a postmortem** so the partial accounts combine into a whole.

> **Be careful with personal factors.** People under personal strain make more mistakes, but asking
> about it may be inappropriate or legally restricted, and many people don't want to discuss it.
> Tread very carefully.

### Prevent recurrence

**Review everything you added while debugging** and decide what to keep.

> Safety and reliability trade against performance, usability, and sometimes functionality. **Aim
> for a healthy balance**, not maximum instrumentation.

- **Keep cheap checks that prevent failures and produce actionable messages.** They help users and
  cost nothing noticeable.
- **Don't keep anything that repeatedly interrupts or slows the user** with something they can't act
  on.
- **Otherwise, make it switchable** — at startup if the check is cheap enough to gate at runtime, at
  build time if it isn't.

**Turn the automated reproduction into a regression test.** If you built one (strategy 3), this is
nearly free value: it tests the system from the outside rather than trusting its own reporting.
Isolate it properly — move the harness into your test structure and store any fixtures somewhere
permanent.

> **A suite built from previously fixed bugs is a strong foundation**, because every case in it
> encodes a defect that genuinely occurred. Make converting them a habit.

**Add better safeguards than you had.** Now you know the cause, you can target it precisely. Where
prevention isn't possible, **make the failure impossible to ignore** — a loud, immediate, obvious
signal at the point of the mistake, so whoever introduces it next finds out in seconds.

- **If an interface or protocol made the mistake easy, change the interface.** More work now, far
  less later.
- **Change the process** — reviews and branching workflows reduce the rate even though no process is
  perfect.
- **Write or adjust the standards.** Uniform code and uniform asset conventions mean fewer surprises
  and fewer defects. A standard should cover error handling and how defensive the code is expected
  to be.

---

## Strategy 26 — Search for Related Problems

> **How?** Once the cause is fixed, search the sources and the history for the same mistake
> elsewhere.
>
> **Why?** The same defect is often duplicated, literally or conceptually. Fixing them now costs a
> fraction of debugging each one separately later.

These may not have been reported yet — **the bug you just fixed may have been masking them, or they
simply haven't been triggered.** Fixing them preemptively saves everyone the full report-triage-
assign-investigate cycle.

### How a defect ends up in several places

1. **Literal duplication** — copied and pasted, because it looked correct. Same shape, same logic,
   **so a text search finds it.**
2. **Conceptual repetition** — the same misunderstanding applied in different places, with different
   code each time. **Much harder to find.**

   > The social mechanism matters: someone misunderstands a technique and applies it consistently.
   > **If they're respected and experienced, others follow the pattern** — reinforced in reviews,
   > discussions, or explicit guidance. People also copy patterns unconsciously from whatever code
   > they've been reading.

3. **Coincidence** — a difficult technology or an interface that invites misuse produces the same
   error independently, with no shared style to search for.
4. **A dependency change** — a shared component changed, and not every dependent was updated. **If
   several things depend on it and only some were revised, the others now carry the defect.**

**Make these loud by design.** Version-stamp data and messages so a consumer can detect
incompatibility and say so precisely. For code, **a changed contract should break the build** — that
turns an invisible problem into a list of places to fix.

> **Avoid changes to shared components that compile silently:** changing a parameter's meaning
> without changing its type; changing its type to something compatible enough to convert silently;
> or tightening preconditions without checking them at the entry point.

### Use the history

The blame view tells you which change last touched the faulty line.

1. **Check what else that commit changed.** It may contain the same error elsewhere — and the
   instances may look nothing alike while doing the same wrong thing.
2. **Read the commit's intent, then search the history for similar intent.** If the cause related to
   a particular capability, other commits adding that capability elsewhere are prime suspects.
3. **Filter history by that author** — if they made this mistake once, they may have made it
   consistently.
4. **Follow the tracker** from the commit to related tasks and reports; comments may already
   describe other occurrences.
5. **Check for duplicated files** across locations, where a change has to be applied to each copy.

### Search the sources

**Choose fragments carefully** — specific enough to be meaningful, generic enough to appear
elsewhere, and free of literal values that are unique to one site. The structural part of a
construct is usually the right target: a comparison with the wrong boundary, a call with a
particular argument pattern.

- **Search comments too**, for the same reasoning repeated.
- **Search for shared references** — the dependency, the endpoint, the asset, the identifier.
- **Find every call site of the function involved.** Your IDE's reference search beats text search
  here, especially with polymorphism. **Evaluate each one against the fixed cause:** does it make the
  same assumption? Could it fail the same way? Does the same fix apply?
- **Examine the whole containing system.** Similar logic tends to be expressed similarly by the same
  author, and **a system that has failed repeatedly is suspect as a whole.** Scan for similar names
  and similar shapes — comparable indentation and control flow often means comparable logic.

### Change in bulk, carefully

> **You are preventing hypothetical problems, not fixing observed ones.** If you break something, it
> will look like you introduced a defect for no reason.

> **You are also skipping most of the workflow.** At minimum, **try to reproduce the bug at each new
> site** — which should be easy, since you know the cause and how it manifests. Then you can verify
> each fix rather than assuming it.

**Don't cast too wide a net.** Be convinced the pattern is genuinely the same and would genuinely
cause problems. Understand each site individually before changing it.

> **"How did this ever work?"** You will ask this often. The answer is usually mundane: the code
> hasn't executed in years; people assumed the behavior was intentional; or — **worst — several
> people noticed and each assumed someone else had reported it.**

**Tell QA what you changed** so they can focus there, while continuing broader testing. Note their
difficulty: **there's no bug report with reproduction steps to verify against.**

> **This is an ideal code review.** Have colleagues review every site, using your original fix as the
> reference for what correct looks like.

---

## Strategy 27 — Fix Early

> **How?** Fix bugs as soon as your schedule allows.
>
> **Why?** Recent context makes it dramatically easier. And **the longer a bug remains, the more
> behavior comes to depend on it.**

### Prioritize sensibly

You can't fix everything immediately, so **the team needs an explicit procedure** for reporting,
prioritizing, and assigning.

Critical bugs that block people come first. For the rest, weigh more than severity:

- **Reputation.** Visible defects undermine confidence in the whole product, and the resulting
  reports and complaints consume real effort.
- **Drag on the team.** Testers hit the same bug repeatedly and may file duplicates.
- **Accumulating dependency.** Given time, parts of the system will come to rely on the broken
  behavior — and then break when you fix it.

Also weigh the cost of interruption: switching tasks has a real price in context and setup.

### Context is the multiplier

Having worked in the area recently, you already know the architecture, the component interactions,
and which sources feed which behavior. You know the workflow, the tools, and who the experts are.
**And your machine is already set up** — the repository, the environment, the hardware.

> You may be able to guess the cause from the symptom alone (strategy 4). Even for a large fix, that
> context compounds.

> **A bug assigned to you may turn out to be a misunderstanding.** Addressing it quickly clears the
> confusion — and you should still adjust the implementation so it stops confusing people.

### Prepare for people leaving

Context leaves with people — through reassignment as much as resignation.

- **Put more than one person on every essential system**, so knowledge is shared by default. Where
  that's impossible, keep the team informed through reviews and documentation — **which only works
  if people actually read them.**
- **Discuss architecture and implementation decisions in regular forums**, not just at design time.
- **Rotate ownership** periodically. It slows things briefly and forces genuine understanding —
  along with the small details that never make it into the implementation.
- **Involve several people in designing new systems and large refactors.** Knowing a system's purpose
  and theory of operation is worth a lot even without having written it.

> **Discuss the bus factor explicitly** — how many people's absence would halt the work. It is a
> deliberately light-hearted framing for a serious conversation about concentrated knowledge, and it
> gets the discussion started.

**When someone is leaving, run a real handover.** Review their documentation, map who knows what,
**build a list of topics that must be written down** (ask both the team and the person to contribute
to it), have them write them up, and check the result against the list. Then **assign each topic an
owner** and have them talk it through in person.

### Avoid dependent behavior

> **Dependent behavior** is when something only works *because* the bug is present — compensating for
> it, or treating its output as truth.

- **Logic dependencies** usually resolve when the cause is fixed.
- **Data and assets** built around the broken behavior must be repaired separately.
- **Users' stored data** must be repaired *after* the fix, which is the expensive case.

> **Separate transient data from persistent data.** Changing anything that affects persisted data
> requires a compatibility or migration path — in the system or as a dedicated tool. If the format is
> something users own, you owe them a converter.

> A system accumulated **two layers of input dead-zone processing**, applied in sequence. A developer
> spent days trying to correct the behavior before realizing the fix was to **delete one of them**.
> Sometimes the correct change is subtraction.

**When users come to like a bug** — an accident that turned into a beloved capability — **keeping it
as-is is still a risk.** It depends on conditions you don't control, so unrelated changes can alter
or destroy it unpredictably. If it matters, implement it deliberately (strategy 30).

### Take ownership

- **If you built it, help prioritize it** even when someone else will fix it. You can supply context,
  an estimate, and leads.
- **Watch for reports in your areas** — and listen for complaints. **The first sign of a bug is
  usually someone mentioning the problem out loud.**
- **Claim it explicitly** when you learn of one informally, so it doesn't fall between people.
- **Reserve dedicated time for bug fixing.** Otherwise feature work consumes it entirely. Put it in
  the calendar, work in priority order — and **if you run out of bugs, that's an excellent problem.**

---

## Strategy 28 — Deploy a Quick Fix

> **How?** Revert the change that introduced it, or implement a workaround that suppresses the
> symptoms.
>
> **Why?** Both reduce the impact immediately and let people keep working while you pursue the real
> fix.

> **Fixing bugs properly is essential, but so is not wasting other people's time.** If the real fix
> will take a while, ship a temporary one and keep going.

### Undo the offending change

There was a reason for the change, but it can usually wait. Reintroduce it alongside the proper fix
later.

**Revert through version control** once you've identified the commit (strategy 6). Most systems
automate this. **If it doesn't revert cleanly you must adjust it manually** — and be careful: even
when it builds, the resulting logic may be wrong.

> This is the standard response to a change made just before someone left for the day, the weekend,
> or a holiday. **Reverting and waiting for them is usually far more productive than reverse
> engineering their intent** — unless the change is critical.

> A shared tool gained a feature that cleared a target directory. Deployed, it turned out that when
> the tool wasn't in the expected location, **it cleared the user's documents instead.** The response
> was immediate: revert, rebuild, redistribute, **and warn everyone.** Some data was lost; swift
> action prevented much worse. **No root cause analysis happened first, and that was correct** —
> stopping ongoing damage came before understanding it.

**Reverting manually** lets you be more selective. Removing something newly added is usually
straightforward; you may need to patch up references so things still build.

> **Don't over-repair while reverting.** Making the surrounding code work again can tempt you into
> restoring parts of what you just removed, leaving the change in an ambiguous half-reverted state
> that nobody can reason about.

For data and assets, remove the file or the references. In structured text this is tractable; in
binary formats, **editing by hand will usually corrupt them — replace them with a known-good earlier
version instead.**

### Implement a workaround

A workaround circumvents the behavior without addressing it. It should **either stop the system
triggering the symptom, or stop the symptom reaching the user.**

> **Masking can backfire.** Users file reports about the mask itself — a blocked action, a cryptic
> message. Worse, **new functionality starts depending on the workaround**, making it hard to remove.
> That said, finding a workaround often teaches you how the bug actually works.

**In code:** force the condition that avoids the failure; adjust a threshold or timeout; hardcode a
value the system can't currently produce correctly; **choose a simpler, more defensive
implementation** — a straightforward traversal instead of an optimized structure, serial execution
instead of concurrent. **Where a specific operation reports the failure**, you can suppress that
report and continue; **where an error propagates**, you can contain it locally so it can't terminate
the process.

> **Comment every workaround descriptively**, so the next reader knows what it is and why.

**Restarting is the blunt instrument.** It clears everything downstream of the fault — **unless the
fault has altered state outside the process.** Whether it's acceptable depends entirely on
visibility: imperceptible for a stateless backend handling short requests, glaring for an
interactive session.

**In data and assets:** adjust them to compensate, or replace a faulty one with a working equivalent
that matches its important properties closely enough not to be obvious. **A minimal valid asset** —
empty but well-formed — is often ideal, because it exercises almost no parsing logic.

**In the environment:** only if the environment influences the bug. Change the specification, add
resources, remove or downgrade a conflicting program, or change the physical conditions — **including
thermal ones, since sustained load can trigger throttling that looks exactly like a performance
bug.**

### Communicate the workaround

Sometimes you know how to avoid the bug *as a user* without being able to encode it. **That's still
valuable — tell people.** Document the procedure clearly, publicize that it exists and where to find
it, and ideally walk affected users through it directly.

### Don't stop there

1. **Ship it** so people are unblocked.
2. **Tell people it's temporary**, so they can hold you to it.
3. **Say so explicitly in the commit message.**
4. **File the real fix as a task** and assign it to yourself.
5. **Mark the code with a prominent, searchable marker**, your name, and the reason.

> **Keep looking for the permanent solution.** Otherwise you are building on a foundation you already
> know is unsound, which makes the next bug more likely and harder. **The band-aid will not hold.**

---

## Strategy 29 — Start Over

> **How?** Rewrite the functionality containing the bug. Then compare the two implementations to
> locate the fault in the original.
>
> **Why?** A fresh implementation probably doesn't share the defect — written at a different time,
> with clearer requirements, ideally by someone else.

Viable for systems with recurring defects or unnecessary complexity, which you should be simplifying
anyway.

> **Be careful.** It is easy to underestimate the effort and overestimate your understanding. **You
> almost certainly haven't encountered all the small accommodations that make a long-lived system
> work in reality** — and they're rarely documented anywhere. **This is realistic at the scale of a
> function or a small group of them**, not a subsystem.

### Rewrite it properly

> **Don't refactor.** Leaving the structure intact and changing pieces reproduces the original
> thinking — and often the original defect. Understand the *purpose* and implement it fresh.

- **Choose the simpler approach**, avoiding the mechanisms most likely to have caused the problem.
- **Quality bar:** performance and polish can wait until it's verified. **Reliability and clarity
  cannot.** Use only techniques you understand well and trust.
- **Write tests** for the pieces and the whole, **covering the failure case that started this**.
  This is an excellent candidate for writing tests first, against the specification.
- **Build it incrementally** in small, testable pieces, verifying each — so defects are caught
  immediately after being introduced rather than at the end.
- **Develop it outside the main system** where possible. Faster iteration, and it rules out
  interference from everything else. You may need simple stubs for its dependencies, **which is itself
  a good way to discover what those dependencies really are.**
- **But make it fit.** Same interface, same integration points from the start — otherwise you can't
  substitute it, and you'll never learn whether it fixes the bug.
- **Don't have the original author write it.** A different person is less likely to repeat the same
  mistake. For the hardest parts, pair.
- **Get it reviewed thoroughly**, and tell the reviewer it's a fix for something important.

### Clean room vs. dirty room

**Clean room** — you work only from a specification, without reading the original:

| Element | Contents |
|---|---|
| **Valid inputs** | Types and ranges — **including everything that reaches it indirectly**: configuration, shared state, external readings. |
| **Valid outputs** | Types and ranges for everything leaving it, including written data and emitted logs. |
| **Failure cases** | What happens for each invalid input, precisely. |
| **Derivation** | How it operates and what the result should be. |

> **The specification must describe the *intended* behavior, not the current one** — otherwise you
> faithfully reimplement the bug.

Complete specifications are rare outside safety-critical work. Assemble what you can from design
documents and user-facing documentation, and talk to people who've worked on it — **but don't let
them write the replacement.**

**Dirty room** — you read the original and keep referring to it. Necessary when nothing is
documented and nobody is left who knows.

> **The discipline is abstraction.** Never copy code. Never read a section and then reproduce it
> line by line — this happens easily unless you consciously resist. **Understand what it does at a
> conceptual level, then write that.**

Practical measures: **keep them physically apart**; consult the original only when genuinely stuck;
and **if you don't understand a construct, learn it rather than imitating it. If you still can't,
don't use it — you cannot judge the correctness of something you don't understand.**

### Test and compare

Integrate it and run the reproduction repeatedly.

- **Still broken, or newly broken?** Either the implementation is wrong or the requirements were.
  You may have to consult the original after all.
- **Fixed?** Decide whether to keep the new version. It may be good enough, or it may lack quality
  and features — in which case **use it as an oracle to fix the original.**
- **Both wrong, identically?** Either the new one shares the defect, or **the fault isn't here at all
  and this component is merely downstream of it.**

**Compare the outputs** and work backward to the divergence. **Provide a switch** — runtime for the
fastest iteration, startup next, build-time only as a last resort. **Rapidly alternating between
implementations makes differences and patterns jump out**, especially visual ones.

> **Beware hidden coupling when running them in sequence.** If the operation transforms its input,
> the second implementation may receive data the first already modified. **Copy the input first.**

**Automate the comparison** where inputs are many and divergences rare, and **make it report where
and how they differ**, not merely that they did — through a log entry, a breakpoint, or an alert.

> **Keep the replacement.** It's valuable if another bug appears in this area, and **an automated
> comparison can run as part of your test suite** to catch future divergence proactively.

### Or just stub it

A **stub** returns known-correct outputs for known inputs and refuses everything else. Hardcode
results you calculated, generated elsewhere, or captured from a working run.

> To rule out a whole dependency — networking, storage, an external service — stub it so it merely
> reports success. **If the problem disappears, the fault is in what you stubbed out.**

**Extend it gradually** to cover more inputs. Either the bug reappears — telling you which input
triggers it — or you end up with a working replacement to compare against.

---

## Strategy 30 — Find a Creative Solution

> **How?** Declare the bug a feature, remove the affected functionality, or consciously decide to
> live with it.
>
> **Why?** These are what remain when you cannot fix it in the time available. Which is realistic
> depends on the effect and on how important the functionality is.

> **Try everything else first.** This is for when you are genuinely out of ideas, not when the fix
> looks tedious.

**The leverage:** users expect the capabilities that are essential to the purpose, plus whatever you
advertised. **Everything else can be changed, delayed, or removed with limited impact.** Touching
the essentials is possible but demands caution, open communication, and a prompt follow-up.

> **None of these is "doing nothing."** Each takes real work to do safely, and each can have
> unexpected effects elsewhere.

### Declare it a feature

Occasionally a defect improves things — an unintended shortcut, an appealing side effect, tolerance
of input you never designed for.

**You can adopt it officially without advertising it.** The immediate benefit is **marking it
internally so nobody else burns time trying to fix it.**

> **But unintended behavior rests on conditions you don't control.** It emerges from dependencies you
> may not even know about, so an unrelated change can alter it unpredictably — and you won't know how
> to restore it. **If it becomes genuinely important, implement it deliberately**, which means
> understanding and fixing the underlying problem after all. For minor conveniences, the
> instability matters less.

**Judge it on two axes:** how *reliable* the behavior is (get real reproduction rates from QA across
platforms) and how *important* it might become (ask the people closest to users — support, and
whoever uses the product daily).

### Remove the functionality

Appropriate when the defect is severe — data loss, a blocked essential capability, a destabilized
system — and cannot be fixed with the available time and people.

> **With unlimited time you could fix any bug.** Reality supplies neither unlimited time nor
> unlimited people, and bug fixing concentrates at the end of a cycle when there's least of both.

> An expensive-to-build cache was added as a pure optimization. Loading it occasionally crashed on
> startup. After extended debugging with no result, the team **disabled it entirely. Because it was
> only an optimization, nothing user-visible was lost.** The deciding question wasn't how hard the
> bug was — it was **what the user loses if this disappears.**

> **If the cause lives elsewhere, removing the symptomatic feature may not help** — and if removal
> breaks something else, keep investigating.

**Watch for dependencies**, technical and logical. Technical ones announce themselves at build time
or, worse, at runtime. **Logical ones are quieter**: a capability that becomes useless without the
one you removed. Fix anything that crashes or breaks essentials; live with the rest temporarily; and
**include the knock-on effects in what you tell users.**

**Disable rather than delete.** Two reasons: **removal is usually temporary**, and re-enabling beats
excavating it from history after the surrounding code has moved on. And **the disabled code
documents itself** — it shows the capability existed and how it worked, which helps whoever builds
the replacement, even if only as a record of what to avoid.

Three ways, with different trade-offs:

| Method | Trade-off |
|---|---|
| **Comment out** | Works at any scope, including declarations. But can be awkward with nested comments, and obscures what's live. |
| **Exclude at build time** | Same reach, visually distinct from comments, and **can be driven by a single switch across many files.** |
| **Disable at runtime** with a constant false condition | **The compiler still parses it, so it keeps compiling** — if a change elsewhere breaks it, the build tells you. Stays readable and navigable in your tools. Limited to executable scope, and needs a provably constant condition to avoid a runtime cost. |

> **Always comment on disabled code** explaining why it's off and what would justify restoring it.

**Consider disabling it selectively instead** — per platform, per region, per user class, or off by
default but enableable on request. **This keeps it testable**: you and QA can exercise it in real
environments, and willing users can try it and report back, while everyone else is unaffected.

### Communicate

**Get agreement from stakeholders before changing the feature set**, even temporarily — anyone
affected, which may include technical leadership, marketing, and management. For core functionality
they will want to weigh every option, including delaying the release.

Present the facts: **does this affect dependent features, what is the timeline for the real fix, and
how will users react?**

> **Agreement also protects you** from carrying the blame alone if something unforeseen follows.

**Document the decision** — what, why, how, who was involved, **and what circumstances would justify
reversing it.** Without this, someone will later try to "fix" a bug that is now a feature, or repair
something deliberately disabled. Store it centrally, tell the team, and **link it from the code**.

**Tell users** when their interaction has to change. Manage expectations: give a date you're
confident about and ideally beat it. **Explain enough that they understand the situation, but not so
much that you invite debugging help or doubts about competence.**

**Track the technical debt** in a shared, explicit list: what it is, how it should be paid off, and
where it lives. **Remove the entry when it's genuinely fixed**, and file the follow-up as a real task.

### Just let it be

Evaluate the bug against the value of what it affects. After investigating you usually know roughly
what a fix costs, which is enough to prioritize honestly. **Triage before a release is normal
practice**, not a failure.

> **Substantial software ships with large numbers of known defects.** Users rarely notice, because
> the ones that are frequent and severe got fixed. Many of the rest are visible only to people who
> stare at the system all day — and users who do notice often can't tell they were unintentional.

**Still record them.** Add them to the known-issues list you publish, so people aren't filing reports
for things you already know about.
