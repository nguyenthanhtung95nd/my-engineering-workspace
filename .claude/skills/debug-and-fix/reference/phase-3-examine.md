# Phase 3 — Examine (Strategies 13–23)

Probing was about narrowing down *where* to look, quickly. Examining is the slower work of studying
that one place until you understand exactly what is going wrong and why.

**Expect to loop.** A close look raises a new question, so you probe for where to look next, then
settle in and examine again. You will also drop back to reproduction when you need to, and jump
ahead to a fix when you think you have one. If none of this reaches the root cause, feed what
you've learned back into the probing strategies and go around again.

---

## Strategy 13 — Step Through the Code

> **How?** Run inside the debugger and use it properly: breakpoints, stepping, the call stack, and
> every piece of state it will show you.
>
> **Why?** You observe execution in a concrete case rather than imagining it. The gap between what
> you believe the code does and what it actually does is where bugs live.

> Even when the root cause isn't in code, the debugger shows you how the fault elsewhere propagates
> through the system.

**Don't let it become your only tool.** When the debugger shows something suspicious, switch
strategies to understand it, then return with that knowledge as input.

### Choose a build you can actually debug

**Use an unoptimized build whenever possible.** Optimization reorders, merges, inlines, and deletes
code. The result is an execution pointer that jumps backward, lines that are never reached, and
breakpoints silently relocated to somewhere you didn't intend — possibly somewhere that never
executes.

**Expect behavior to differ between build configurations.** Development builds often add checks,
diagnostic output, and memory poisoning; release builds let the compiler exploit every assumption
the language permits. This cuts both ways:

- A bug may be **hidden in development builds** — for example, when the runtime fills fresh
  allocations with a known pattern, masking a read of uninitialized memory that would return
  garbage in release.
- A bug may appear **only in optimized builds**, where undefined or unspecified behavior gets
  compiled into something surprising.

> **If changing the build configuration changes the bug, that is a finding, not an obstacle.**
> Record it. It usually points at uninitialized state, undefined behavior, or timing.

### Work the debugger deliberately

**Breakpoints.** Placement guidance is in strategy 7. Note one refinement:

> **Prefer an explicit condition in code over a conditional breakpoint.** Conditional breakpoints
> are easy to get subtly wrong, give no feedback about validity, and on some platforms are so slow
> they make the session unusable. Writing `if (condition) { /* breakpoint here */ }` gives you full
> editing support, reliable triggering, and normal speed — at the cost of a rebuild when the
> condition changes. **Remove it before committing.**

**The call stack** is the single most informative view. It shows where you are, how you got there,
and — by implication — **which control-flow decisions were made along the way**. You can navigate
to any frame and inspect its state.

> **A corrupted stack is still evidence.** It usually indicates stack exhaustion from unbounded
> recursion, or a call through an invalid reference. Read what survives: a partial name or an
> object type often identifies the culprit. Then inch toward the offending call by setting
> breakpoints before the damage occurs.

**Examine the data by category**, because each has a different reliability profile:

| Category | Why it's easy or hard |
|---|---|
| **Locals and parameters** | Easiest — the debugger lists them, and scope is obvious. Parameters need the debugger more, since their values come from outside. |
| **Static / persistent locals** | Same scope, but survive between calls. Easy to see, hard to reason about — prefer avoiding them. |
| **Instance members** | Lifetime is the object's, which may itself be unclear. Any method, and any holder of the reference, can modify them — so tracing *who* changed it is hard. |
| **Globals and singletons** | Reachable and writable from anywhere, at any time. Usually not displayed automatically; you must ask for them by name. |
| **Raw memory regions** | Hardest. Arbitrary interpretation, arbitrary reach via pointer arithmetic. Never shown automatically — use the memory view or cast to a typed view. |

**Other threads.** Inspect each thread's stack. Concurrency causes bugs often enough that a thread
interfering with the code you're watching is always worth ruling out.

**Stepping.** Step *over* to stay at this level, *into* to descend, *out* to finish the current call
and return. Use run-to-cursor to skip ahead. After every step, **re-read the state and reconsider
your next move** — stepping mechanically without evaluating is wasted motion.

### Reason backward from the symptom

Identify precisely what is wrong at the breakpoint: a variable holds the wrong value, execution
reached a place it shouldn't, or the process faulted.

> Then work backward. **If you're inside a branch you shouldn't be, some condition evaluated
> unexpectedly — find it. If a value is wrong, find where it was assigned.** Each step backward is
> a smaller question than the original bug.

**Drop to the instruction level when one source line does several things.** A single line can
compile into many instructions, and stepping by line skips all but the first. When you need to know
*which* operation in a dense line faulted, the instruction view is the only thing that will tell
you.

**Confirm you're debugging the right process.** Launchers, supervisors, and wrappers routinely
start a *different* process than the one you attached to — and command line arguments passed
between them can change behavior completely. If breakpoints never hit, verify this before anything
else. Your OS process tools will show you the real executable and its arguments.

### Learn your debugger's advanced features

Most debuggers offer far more than breakpoints and stepping. The ones that repeatedly pay for
themselves:

- **Attach to a running process** — essential when launching under the debugger changes the bug.
- **Move the execution pointer** to repeat or skip code. Useful when you missed something the first
  time. **This is not reverse execution — effects already applied are not undone**, and skipping
  past required setup will break things in confusing ways.
- **Custom visualizers** for your own data types, so the debugger shows meaning instead of raw
  layout.
- **Expression evaluation** — compute, cast, dereference, and sometimes call functions while
  paused. Far faster than rebuilding to answer a small question.
- **Selectively disable optimization** for one region, when a bug only manifests in release builds
  but optimized code is unreadable.
- **Data breakpoints**, which stop when a specific address changes. **The definitive tool for
  "something is corrupting this value and I can't find what."** They're set per run, since addresses
  change, and typically watch only a small region.

---

## Strategy 14 — Read the Code

> **How?** Go through the code meticulously, expecting anything to break, and ask under what
> circumstances it would produce your symptom.
>
> **Why?** Reading shows you the bigger picture and brings human intuition into the process — you
> can see what *could* happen, not just what did happen this run.

### Execute it in your head

Walk through one line at a time. Remember assignments. Follow calls. Do the arithmetic, or at least
estimate it. **You are acting as the machine, so you must know the language's rules precisely** —
whatever you don't know about, you will skim past.

**Balance depth against coverage.** Skim first for anything obviously wrong; if nothing surfaces,
slow down and validate every statement. **Don't skip a path because you assume it can't fail** —
that assumption is exactly where bugs survive.

**Where to start:** the entry point when you have no idea how the bug arises; the immediate
surroundings of the suspect area when you do.

> **When the flow crosses a boundary** — into another service, another process, another language —
> you have two options. *Follow it*, taking notes so you know where you left off. Or *mock it* and
> assume a specific response, which avoids the detour. **Base any mock on a real observed
> response**, so you're studying a case that can actually occur.

### Readability is a debugging property

You rarely control the readability of code you inherit. But knowing what makes code readable trains
your eye for **where unreadable code tends to hide problems**: inconsistent structure, vague names,
magic values, duplicated logic, silent error handling, and functions doing several things at once.

Two principles cover most of it: **avoid surprises** (make it work like the rest of the codebase,
and no cleverer than the requirements demand) and **choose names that tell the reader whether they
need to look deeper.**

> The original author always finds their own code readable — immediately after writing it. That
> property decays fast, which is why review exists.

### Record what you work out

Note the value each variable holds at each point, the results of calculations, and the path
execution takes.

> **Writing it down stops you re-deriving the same thing every time you revisit a section, and lets
> patterns emerge that you'd never notice holding it all in your head.**

For anything involving numbers across many inputs, **put the inputs and outputs in a table or
spreadsheet.** Patterns and outliers become visible immediately, and you can chart them. Use a
calculator or computation tool to verify formulas independently rather than trusting mental
arithmetic.

### Know your language's hazards

Every language has constructs that do more than they appear to. These categories recur across
almost all of them — identify which apply to yours and treat them as prime suspects:

- **Implicit conversions.** Values silently changing type, losing precision or range in the process.
- **Non-local control flow.** Exceptions and similar mechanisms with no visible exit point, able to
  unwind many frames at once.
- **Dynamic dispatch.** You know the declared type; you may not know which implementation actually
  runs.
- **Operator and accessor overloading.** Syntax that looks like a simple read or assignment but
  executes arbitrary code with arbitrary side effects.
- **Implicit lifecycle hooks.** Construction, destruction, finalization, and cleanup that run
  without an explicit call — easy to miss when reading, and a common source of lifetime bugs.
- **Reference vs. value semantics.** Whether assignment and comparison act on contents or on
  identity. Wrapping or boxing a value can silently flip this.
- **Resource cleanup.** Even with automatic memory management, unmanaged resources — handles,
  connections, locks — leak if not released explicitly.
- **Comparison semantics.** Multiple ways to compare the "same" things, differing on case, culture,
  encoding, or identity. The wrong one fails only for certain inputs.
- **Scope and shadowing.** Names that silently shadow an outer binding, or variables outliving the
  scope you expect.
- **Deferred or late binding.** Closures capturing a variable rather than its value at capture time.
- **Mutable shared defaults.** Default arguments or shared instances that accumulate state across
  calls.
- **Text substitution and metaprogramming.** Code generated or rewritten before compilation, which
  leaves no trace in the source you're reading and can evaluate its arguments more than once.
- **Undefined or unspecified behavior.** Constructs the specification doesn't pin down, where the
  implementation may do something entirely unexpected — especially once optimized.
- **Decay and loss of shape.** Composite values losing their size or type information when passed,
  so size and bounds queries silently answer the wrong question.

> **One function was meant to store four values; it stored one**, because the parameter lost its
> size information at the boundary and a size query returned the size of a reference instead. The
> symptom was missing objects at runtime, and it cost several people multiple days. **The code looks
> correct to anyone who believes the size survived the call.**

**Keep the language reference at hand.** You don't need to have memorized every corner — you need
to recognize that a construct *has* corners, and look it up.

---

## Strategy 15 — Follow the Data

> **How?** Trace the data through its transformations to find where it first becomes wrong. Compare
> good data against bad to reveal the pattern.
>
> **Why?** Tracing bad data back to the moment it went bad leads to the root cause. You stop
> following the logic and start following the values.

**Data here means everything:** the information the system operates on, the assets it needs, the
settings that control it, and the transient results it produces along the way.

**Data is rarely static — it is transformed.** Transformations change representation without losing
information, change it with acceptable loss, or derive something new from several inputs. **Bugs
concentrate in transformations, because transformations are what you wrote.**

### Find the original

Access to the pristine input lets you compare against the output and gives you a starting point. If
it comes from a user, you control it exactly. If the system obtains it elsewhere, you may need to
read the code, step through it, or use tooling to discover what it actually opened and read.

### Recognize bad data

**Two cases, with different causes:**

- **Undesired data** — technically valid but not what was wanted. The *logic* is wrong, or the
  specification was. Hard to pin down, because it may only be wrong for a subset of inputs. Narrow
  it by collecting the inputs that produce it.
- **Corrupt data** — a transformation turned good input into something invalid. This is always an
  implementation defect.

**Signs of corruption:**

- Values outside what the type should permit — a negative size or count, an out-of-range index.
  **Be suspicious of implausibly large values and of unexpected fractional values.**
- **Special floating-point values** — infinities (overflow or division by zero), not-a-number
  (undefined operations), and subnormals. **Not-a-number propagates**: once one enters a
  calculation, most operations downstream produce it too, so its appearance far from the fault is
  normal.
- **Garbled text** — first confirm the encoding. If the encoding is right and it's still garbled,
  the data is corrupt. Structured text formats help here: strict syntax means even small corruption
  becomes visible.
- **References and pointers.** Be immediately suspicious of null — check whether null is even valid
  at that point. Valid addresses are typically aligned, and should sit in a plausible range; values
  near zero or at the extreme of the address space warrant investigation.

> After a port from a 32-bit to a 64-bit architecture, a team noticed **every pointer had zeroes in
> its upper half.** The addresses were being stored in an integer type too small to hold them and
> converted back, silently truncating. **The shape of the value identified the bug — no logic
> analysis required.**

**Observe it** in order of preference: in the debugger's variable or memory view (most flexible,
changes nothing); as the system presents it (screen, log, output file, outbound message); or by
modifying the system to expose it. **Prefer changing configuration over changing code**, since code
changes risk the reproduction.

> **Transient data is harder than persistent data** — it may be optimized for storage, transport,
> or computation rather than inspection. You may need to write a converter, being careful not to
> accidentally fix the bug or introduce another.

**Some formats are meaningless as raw bytes** — images, audio, meshes, compressed blobs. **Write
them to a file and open them in a tool that understands the format.** Copying bytes out of the
debugger into a viewer is a standard and underused move.

### Find where it goes bad

Work **backward from the bad output** or **forward from a point where it's still good.**

**Place breakpoints wherever the data is modified.** At each, check it: continue if still good; if
bad, bisect between the last known-good point and here. This converges quickly.

**Data breakpoints** are ideal when applicable — they stop exactly when the value changes. Their
limits: a small watchable size, and the data must stay at one address, which makes them best for
long-lived storage rather than values that move.

**Where breakpoints are impractical**, log the value at each modification to see how it evolves over
time, or **add verification code that compares against known-good data and alerts on divergence**.
That approach scales to long-running systems and rare corruption.

### Compare good against bad

Comparison exposes systematic differences a single sample hides — a wrong encoding, a wrong format,
a consistent offset or factor. Use a diff tool for text, a format-aware comparison for structured
data, and purpose-built comparison for anything custom if it's worth building.

**Following *good* data is also useful**: it teaches you how the pieces fit together, and reveals
the connections around a bug that doesn't manifest in the data itself.

---

## Strategy 16 — Question Everything

> **How?** Verify every assumption. Analyze systems you don't expect to be at fault. Examine the
> inputs and the environment, not just the code.
>
> **Why?** The cause exists somewhere. If it isn't where you expect, **it is hiding behind an
> assumption** — and assumptions are invisible until you deliberately look at them.

This becomes mandatory once the straightforward options are exhausted.

### The cause must exist

Question the sources, the environment, the inputs, every component. **Apply the duck test**: if a
component behaves wrongly for certain inputs, it has a defect — "the inputs were bad" is not a
defense, because every component should be resilient to the inputs it can actually receive.

Exhaustive search is impractical in any real system, so you still need experience and intuition to
choose where to look (strategy 4). But **the knowledge that a cause necessarily exists is what keeps
you searching after the obvious candidates are gone.**

### Don't trust blindly

Reluctance to suspect code is natural when someone respected wrote it, or when it has run in
production for years. That makes defects *unlikely*, not impossible.

> **Cause and effect are often far apart.** A symptom routinely appears in a completely different
> part of the system from the fault that produced it.

> A post-release crash was captured inside a third-party physics component — baffling, since nobody
> could see how it was reached. A colleague noticed it always happened when the player interacted
> with **one particular object**, which appeared throughout the world, which is why the crash seemed
> to come from everywhere. The object's collision data was misconfigured. **The fault was in an
> asset; the symptom was in a dependency's code.**

> **Code that worked for years can fail today** — not because the bug is new, but because something
> outside it changed and finally exposed it.

### Investigate what you've been taking for granted

**Don't stop at unfamiliar code.** Third-party components have defects too, and they're written
against expectations you may not share. **Even if the code is correct, reading it reveals its
requirements** — you may be passing the wrong shape of data, or calling in the wrong order.

> **But don't get lost in irrelevant detail.** Keep the goal in view and follow only meaningful
> leads. Deep understanding is valuable; acquiring it on a deadline is a different activity from
> fixing this bug.

**Suspect the foundations when the evidence points there.** Standard libraries, data structures,
drivers, platform APIs, and long-trusted internal code are all well-tested rather than perfect —
changelogs exist for a reason. When a data structure looks implicated, **swapping in a simpler
implementation is a fast test**: if the symptom disappears, you've learned a great deal, even
without finding the underlying fault.

> Inspecting the internals of standard primitives pays off more than people expect. A lock
> implementation that records its current owner will tell you exactly which thread is blocking you
> in a deadlock — a question that is otherwise genuinely hard.

**Examine external data and boundaries.** When the flow reaches a file, a configuration source, or
another language, note where you are and investigate both the data and the code's handling of it.

**Check for unintended use.** Users and testers will do things the system was never designed for —
inputs orders of magnitude beyond expectations, operations left running far longer than anticipated,
volumes that exhaust a fixed-size resource.

**Treat every external interaction as a suspect**, because anything external changes independently
of you: users entering unexpected values or sequences; other systems that changed their payloads; a
degraded or lossy transport; and **time itself** — wrong time zones, clock skew, and conditions that
only occur at particular moments. These interactions are also sources of non-determinism
(strategy 9).

**Study the environment.** The OS and its drivers, any runtime or virtualization layer, the hardware
beneath, and the resources around it — storage capacity, quotas, network quality, thermal limits. A
change here can introduce a bug without any change to your code.

### Verify, don't just suspect

> **Questioning everything is worthless without answering the questions.**

Go through each new suspect systematically: debug it if you have the source; instrument it; verify
intermediate results independently; **test the component in isolation** with a minimal case
(strategy 20); swap a suspect component out, or move it to a different machine, and see whether the
symptom follows it.

**Read the documentation's "Known Issues" or "Errata" sections.** They exist, people skip them, and
they sometimes contain your exact bug.

**Try a comparable system on the same hardware.** If it fails too, the fault is environmental. If it
doesn't, the difference between them is a lead.

### Build context before you need it

Understanding how the layers beneath you work means **you notice wrongness earlier, without having
to verify each assumption individually.** Learn the hardware's characteristics, the platform's known
hazards, what else runs alongside your system, the protocols in use, and how your build toolchain
transforms what you wrote.

---

## Strategy 17 — Experiment

> **How?** Form explicit hypotheses and test them one at a time, usually by modifying the system.
>
> **Why?** Testing tells you what actually affects the bug. The results produce insight you cannot
> get by reading alone.

This is reproduction-level experimentation (strategy 1) moved down to the source level, so **it
works best once you know roughly where the bug lives.**

### Explore first

You can change almost anything as long as it still builds. **If you don't understand the code around
the bug, read it first — or replace it with an implementation you do understand.** That is your
first experiment, and it enables all the others.

Experimentation separates **code that causes the bug** from **code the bug merely depends on**.
Remove things, move things, try to make it disappear while the system still works, try to make it
happen more often. Removing non-determinism (strategy 9) is often the highest-value first move.

> **A useful side effect:** concentrating on the failing code usually teaches you a faster way to
> reach it, which shortens every subsequent iteration.

> **When the possibilities are few, test them all.** Some bugs come from a small set of
> configurations — an ordering, a flag combination, a sequence of operations. If there are six
> possibilities and iteration is cheap, enumerate them rather than reasoning about them.

### Structure the hypotheses

For every experiment, answer three questions **before** running it:

1. What is the hypothesis?
2. How will you test it?
3. What will you learn, whether it's confirmed or refuted?

**Where hypotheses come from:**

- **Constructs that habitually go wrong.** Anything that writes an unbounded amount into a fixed
  destination deserves immediate scrutiny of the destination's capacity.
- **Overwhelming complexity.** Code too complex to understand or test can hide anything. If you know
  the requirements, **rewrite it more simply, preserving behavior.** If the simpler version lacks the
  bug, you can converge the two until the defect reappears — and that step is the cause.
- **Boundaries.** Does the iteration really include the first and last element? Does the operation
  handle both ends of the range?
- **Extreme values.** Zero, negatives, the very large, the very small, the empty, the maximum.
- **Conditional logic.** Are the conditions correct, and does each branch do everything it must
  when the others don't run?
- **The environment itself** — platform, device, peer systems. **These can often be tested without
  touching the code at all.**

> **Once you find anything that moves the bug, ideas multiply.** Learning that skipping one function
> makes the symptom vanish establishes that the function contains the fault or is a precondition for
> it.

> **Try the hackiest possible fix.** If a crude change makes the bug go away, you have found
> something causally connected — then go looking for the clean solution with real confidence.

### Test cheaply

**Take shortcuts.** Temporary code does not need to meet your quality bar; it needs to answer one
question fast. Be careful not to introduce new bugs, but don't polish.

Methods roughly by cost:

- **Change a value at runtime** in the debugger, or pin it at build time — does the bug depend on it?
- **Force a branch** always or never to run. If the bug becomes deterministic, you've learned
  something *and* improved your loop.
- **Feed fixed inputs** to a suspect function to see how it responds across the range.
- **Restructure for access** — move the suspect code where you can reach it early and easily.
- **Reimplement a small section** more simply. The difference between versions is informative.
- **Call a different equivalent operation** — a different lookup, a different traversal, a different
  abstraction layer. Each layer has its own hazards.
- **Remove apparently irrelevant code** — comment it out or compile it out rather than deleting.
- **Add observation code** — logging, assertions, or an alternative implementation executed in
  parallel with its results compared programmatically.

> **A worked sequence.** Meshes stopped displaying correctly. Hypothesis: the wrong element count
> was being read. Evidence: the count differed from the authoring tool's by exactly a factor of
> three. *Test 1* — multiply the count by three at render time: fixed. *Test 2* — revert, and
> instead force the correct count at load time: also fixed, proving the fault was upstream of
> rendering. **Neither hack was kept.** Both were evidence, and the real fix went into the exporter
> that wrote the file.

> **A second worked sequence**, showing elimination. A calculation always returned zero.
> *Hypothesis:* the caller computed the element count wrongly → hardcode it → **no change, ruled
> out.** *Hypothesis:* the loop never runs → add output inside it → **confirmed; the loop body never
> executed.** The cause was a stray statement terminator that detached the conditional from its
> block. After fixing it, the code began failing intermittently instead. *Hypothesis:* the loop reads
> out of bounds → instrument it → **it ran one iteration too many.** An inclusive comparison where
> an exclusive one was needed. **Two distinct defects, five cheap tests, no guessing.**

### Restore the code afterward

Experimental code is not release code. **If you found a working fix, keep the dirty version while
you build the clean one**, so you can compare and confirm the clean version is at least as correct.

Two ways to stay revertible: **distinctive searchable markers** on every change, or **a clean
starting state in version control** so everything shows up as a diff. Version control is more
reliable because it can't be forgotten; markers are better when you already have other local changes,
when you need to share a temporary workaround, or when you want **several independent experiments
running without getting mixed up.**

---

## Strategy 18 — Keep a Debugging Log

> **How?** Write down everything you try, everything you rule out, and every idea you're not chasing
> yet.
>
> **Why?** It stops you repeating work and losing your place, and it lets you hand over or ask for
> help with precision.

### Track progress

Record your attempts, **the places you checked and eliminated**, the hypotheses you refuted, and
what you ruled out without a formal test. Name the document after the bug so it's findable later.

> Long investigations blur. After days inside one lead, or after any interruption, you will have
> scrolled past the same code and tried the same variation so many times that it all merges.
> **Records are what let you resume rather than restart.**

They also let you **answer precisely** when a colleague asks what you've tried (strategy 10), and
produce a status report instantly.

**Record as you go, not afterward.** When you start a new lead, write down what you're doing and
what you expect to learn *first*. Add findings as they arrive. Include the date, the component, and
your name if it's shared.

> **Record the conclusion for every idea you finish — including the ones that led nowhere.** "This
> area is not involved, and here's why" is one of the most valuable lines in the document.

**Attach supporting evidence:** screenshots, recordings, copies of inputs and outputs. Inputs let
you re-run a case exactly; outputs let you see what changed after a modification. Where you quote
code, record the file, line, and revision — otherwise it becomes meaningless as the code moves.

**Visualize when structure matters.** Diagrams of flow, dependencies, or interactions expose things
prose hides. For numerical data, emit it in a tabular format and chart it — patterns appear
immediately.

**Summarize the fix when you're done**, including any weaknesses you already know about. Put it
where the bug report is, so the next person finds it.

### Avoid distraction

> **Don't chase a new idea the moment it arrives.** Context switching costs re-focus time and makes
> you forget details of the lead you abandoned. **Follow one lead to the end**, decide what it
> taught you, and only then pick the next.

**Write every idea down instead**, in enough detail that it still makes sense later — a keyword
alone will not.

**Prioritize by expected value: effort to investigate against probability of insight.** Take the
most promising first; leads costing weeks are contingencies, not next steps.

> **A prioritized list is what keeps you from feeling stuck.** When the current lead dies, the next
> one is already chosen — no brainstorming required. It also makes the work shareable the moment
> someone offers to help.

### Tooling and archive

Plain text is portable and diffable; richer formats embed evidence; shared platforms are easiest to
collaborate on and usually track history automatically. **Follow whatever your team already uses** —
and if there is no standard, establishing one is worth more than the choice itself.

> **In this workspace the standard already exists.** Keep the log as
> `scratchpad/{bug-id}-debug-log.md` using the `scratchpad` skill, rather than inventing a new
> location or format. It is the file that survives `/clear` and an interrupted session, it already
> holds the Recovery workflow for resuming mid-investigation, and the FACT / HYPOTHESIS / RULED OUT
> / ROOT CAUSE ledger belongs in it verbatim. **One log per bug, not per session.**

**Keep the archive.** The same and similar bugs recur. Store it centrally, make sure the team knows
it exists, and **link it from the bug report** — that's where anyone will look first. Include the
bug ID, description, and keywords so full-text search finds it.

> After an update, a platform started hanging. Nobody knew why until a user reported which page
> triggered it — at which point the team *remembered having seen it during development*. A circular
> reference between entries sent it into an unbounded loop. **They had already solved this once and
> lost the knowledge.** The fix this time included writing it down.

**Chat history counts as documentation.** It's searchable, and people narrate their work in it
constantly. **If you ask a question publicly and get the answer elsewhere, post the answer back** —
otherwise the next person finds your question with no resolution attached.

---

## Strategy 19 — Build Your Own Tools

> **How?** Build diagnostics tailored to your system — anything from a snippet that validates a data
> structure to a full inspector UI. Then share it.
>
> **Why?** A custom tool can show what general tools cannot, because it understands your domain. It
> can also catch problems automatically, before they become bugs.

### Three shapes

| Type | When | Trade-off |
|---|---|---|
| **Integrated** | Quick wins, and anything most users need | Always available and can use the system's own facilities — but constrained by the host and its device |
| **External** | Larger tools, or specialist ones | Independently changeable and deployable, can run anywhere and in any technology — but needs a communication channel, and is easy to forget exists |
| **Hybrid** | You want external capability without building a separate application | Gets some of both — but ships and versions with the host |

### Build them well

**Match the investment to the stakes.** Spend real effort on tools that find critical defects; spend
minutes on one-offs.

Two principles:

1. **Make new tools cheap to add.** If adding one means solving layout and plumbing from scratch, no
   one will. **Provide templates and defaults** so every tool behaves consistently and predictably.
2. **Make them easy to find.** A tool nobody knows about helps nobody.

**Capabilities worth having:**

- **A verbose mode** that narrates what the system is doing. Often enough to identify a cause
  outright.
- **A dry-run mode** that does everything except the irreversible parts.
- **A way to run in the foreground** for anything that normally detaches — you cannot watch what you
  cannot see.
- **State and progress inspection** — live statistics, queue depths, connection quality, timing
  breakdowns by phase. **Timing breakdowns in particular let non-specialists see the cost of what
  they're doing.**
- **Mode overrides at launch** — disable concurrency, force a specific backend, select an
  alternative implementation.
- **Jump-to-state commands** that put the system directly into the configuration you need, skipping
  the path normally required to reach it. These are the highest-leverage tools you can build, because
  they shorten every future investigation in that area.
- **Alternative visualizations** of internal data that is otherwise invisible.

> **Libraries can provide diagnostics too**, even though they don't own the output: expose an
> interface the host can render, or ship a companion tool that connects to a running instance.

### Promote, document, and ship deliberately

Announce new tools through more than one channel, and **repeat the announcement periodically** so
people remember they exist. Document them well enough that nobody needs you to demonstrate — and
update the documentation when the tool changes.

**At release, decide per tool.** Disabling in public builds is usually sufficient. Weigh it case by
case: a tool may cost performance, expose private data, or confer an unfair advantage — but **a
well-chosen one can also let users diagnose their own problems.**

---

## Strategy 20 — Build a Minimal Repro

> **How?** Reduce the bug to the smallest thing that still triggers it — either by building up from
> nothing or by cutting down from the full system.
>
> **Why?** Removing the noise leaves almost nothing but signal. And because it's small, it builds
> and runs fast, tightening every loop.

Reach for this when the system is too large to reason about, when different areas each seem
implicated, or when you need to hand the problem to someone else.

> **You will almost certainly need one to get external help.** Size, complexity, and confidentiality
> usually prevent sharing the real system, and maintainers will decline a problem that takes a day to
> set up. A minimal repro also **proves the defect is real and is theirs**, not yours.

### Two directions

**Build up from nothing.** Start an empty project on the same platform with the same toolchain —
or better, **start from a working sample of the component you suspect**, so you know your baseline
is correct. Add dependencies, then code, then data, incrementally — checking at each step whether
things still work or the bug has appeared. Bring over only what's strictly required.

**Cut down from what you have.** Confirm the bug reproduces, then remove what you're confident is
irrelevant, in shrinking steps, retesting regularly. **Disable rather than delete** — comment out,
compile out, or move files aside — so you can restore quickly.

> **The moment it stops reproducing, you have found a cause.** Whether it's the root cause remains
> open, but you now know something that affects the bug. Examine what you just removed, and split it
> further.

**A hybrid tells you which half is guilty:** minimal code with real data, or real code with minimal
data. Whichever still reproduces identifies the category.

> A team supporting additional scripts found text rendering incorrectly. Iterating inside the full
> system meant a complete build and deployment per attempt. The developer instead built a tiny
> program containing only the text rendering component and sample strings — and found the cause
> quickly, where the full system had been too slow to work with.

### When the code isn't yours

**The minimal repro becomes the input.** Reduce the data until you have the smallest input that
still triggers the failure. This takes some guesswork, but done systematically it isolates exactly
which construct provokes the bug — and it is the single most useful thing you can send to a
maintainer.

### Share it properly

**Test it on another machine first.** That's what the recipient will do, and if it fails for them
you'll never get help. **It also tells you something either way:** reproducing elsewhere confirms
it's general; failing to reproduce proves something about *your* environment is involved — which is
now your lead.

**Send sources, not binaries.** Binaries are large, often won't run, and are useless to anyone who
needs to modify the case. **Strip confidential material** before sending anything outside. And
describe what you cannot send — hardware, OS, peripherals, concurrent software.

### Keep it as a regression test

Once the bug is fixed, **the minimal repro becomes a test.** This is the cheapest high-value test
you will ever write, because it encodes a defect that actually occurred. It requires a reasonably
clean implementation — which is a further argument for building up from scratch rather than hacking
the original down.

---

## Strategy 21 — Debug with Print Statements

> **How?** Make the system print what it's doing and what it holds. Use a logging library once the
> volume justifies it.
>
> **Why?** The most portable debugging technique there is. **It needs no debugger and works almost
> everywhere** — including the places where nothing else does.

**This shouldn't be your default**, but knowing its trade-offs makes it a strong fallback.

### The costs

1. **It requires a build and deploy cycle** — negligible in some environments, painful in others.
2. **It can change the bug.** Output changes timing and can shift memory layout. **If adding output
   makes the bug disappear, that is a significant clue** pointing at timing or memory (strategy 9) —
   but it also ends this line of inquiry.
3. **It's inflexible.** Every new question costs another edit-build-run cycle. **Anticipate and
   instrument all your likely leads at once** rather than discovering them one at a time.
4. **It can drown you.** Output inside a hot path produces thousands of lines per second. Keep it to
   one or two lines, and don't emit from the innermost loop unless that's the point.

### When to use it anyway

- **No debugger is available or practical** — an unsupported environment, a constrained device, or a
  toolchain where attaching costs more than the bug is worth.
- **The debugger changes the behavior** you're trying to observe.
- **The data is awkward to inspect interactively.** Printing a deeply nested structure is often far
  easier than expanding it by hand, and **gives you control over how it's rendered.**
- **You need to see change over time.** A sequence of values reveals trends and transitions that no
  single breakpoint can. You can also take the output elsewhere to chart and analyze it.

### Do it well

Read the code first (strategy 14) and instrument **exactly where you cannot derive the flow or the
values by reading.**

> **Be liberal.** The cost of one more statement is nothing next to the cost of another build and
> deploy. You can always scroll past output you don't need.

**Three useful tiers:**

1. **A unique marker you can search for** — a short distinctive token that appears nowhere else, so
   you can find every statement you added.
2. **A description of intent** — what this code is about to do, or just decided not to do.
3. **Concrete values** — the actual data, with enough context to interpret it.

**Attach metadata:** source location, severity, and a category per subsystem so people can filter to
their own area. **Also tag every statement with the bug identifier** — it makes your additions
trivial to find when you clean up.

For containers, print elements in a loop; for mappings, print keys with values and sort them for
readability; **for deeply nested structures, write a dedicated serializer** that renders the whole
thing in a structured format.

### Logging as the grown-up version

Real logging adds filtering, routing, severity, and metadata, and **stays enabled in production**.
Use a library once you're doing this regularly — standard output alone means implementing all of
that yourself.

Production logging normally suppresses the detailed levels but keeps warnings and errors, which are
often enough to characterize a failure. Gather logs either by asking users or by uploading
automatically — crash capture systems frequently handle this already (strategy 12).

> **Protect privacy.** Filter sensitive values, or never record them. Depending on jurisdiction even
> identifiers like network addresses may be regulated.

**Where the language allows, make suppressed logging cost nothing** — a construct the compiler can
eliminate entirely when the severity is below the active threshold, so verbose instrumentation can
stay in the source without burdening production.

### Clean up carefully

Review every addition and decide: keep, keep-but-gated, or remove.

> **Keep anything that would help in a real failure** — warnings, errors, and messages containing
> concrete data. **Remove routine progress narration**, which is rarely useful and always noisy. Keep
> verbose output only if it can be disabled by default and costs nothing when off.

> **Removing output is itself a code change.** Save a copy before you strip it, and **re-test the fix
> afterward** — if removal brings the bug back, you'll want to know exactly what you removed.

---

## Strategy 22 — Use Off-the-Shelf Tools

> **How?** Use existing specialized tools to examine the aspect of the system your bug touches.
>
> **Why?** They surface problems you weren't looking for, and make opaque data and systems
> inspectable.

> **The general/specialized distinction.** A general tool hands you raw data and leaves you to
> interpret it. A specialized tool works from the same data but structures it, highlights what
> matters, or interprets it for you. **Reach for one when the investigation has stalled because you
> cannot see the information you need.**

**Mind availability.** Free tools anyone can try; paid tools needing approval, which creates friction;
and expensive ones requiring justification. Licensing can cost more time than the tool saves — factor
that in.

> **Caution:** these tools surface other defects too. Note them and move on; don't let them hijack
> the investigation.

### Categories worth knowing

**Comparison** — diff and merge tools reveal differences invisible to the eye: trailing whitespace,
line-ending mismatches, invisible characters, encoding differences. Some compare directory trees,
images, or binary files.

**Binary inspection** — a hex viewer shows a file exactly as it is, which is the only option when the
format itself is suspect. Disassemblers let you analyze compiled output where no debugger is
available.

**Validation** — schema validators and linters confirm that data conforms to the format you believe
it has. Where a format is loosely defined, a schema makes "valid" checkable.

**Static analysis** — examines code without running it, finding likely defects, unsafe constructs,
and suspicious patterns. **Your compiler's warnings are the first tier of this**: enable them
aggressively while investigating, and once a build is warning-clean, treat warnings as errors.
**Different analyzers find different things**, so running several in CI is worth more than
perfecting one.

**Dynamic analysis** — instruments the running program to detect memory errors, uninitialized reads,
leaks, data races, and undefined behavior. **For whole classes of bug, these find in one run what
would otherwise take days** — particularly in environments with manual memory management or heavy
concurrency.

**Input fuzzing** — drives the system with malformed and unexpected inputs to find crashes and
security defects you would not have thought to try.

**Protocol and network inspection** — proxies and packet analyzers let you see exactly what was sent
and received, which settles arguments about which side is at fault faster than any amount of code
reading. Request tools let you exercise an interface by hand to verify your understanding of it.

**Graphics and specialized hardware tooling** — captures a frame or a workload and shows every
command, intermediate result, and resource. **Often the only way to see inside hardware you cannot
step through**, and validation layers will flag misuse the API otherwise accepts silently.

**Profilers and resource monitors** — where the symptom is time or memory rather than wrongness.

**System tracing** — shows what the process asks of the operating system: files touched, processes
started, network activity. **Invaluable when the bug is in the interaction rather than in either
side.** Related: tools for process inspection, dependency resolution, open handles and locks, and
disk consumption.

**Playgrounds** — isolated environments to test a construct, confirm a behavior, or share a precise
example with someone else, without touching your project.

> A rendering backend produced subtly wrong output. A frame capture confirmed the commands were all
> correct and in order; comparison with a working platform narrowed it to lighting; checking the
> relevant textures showed they differed. To rule out the API and the loading path, the developer
> broke after the data was read into memory, **dumped the raw bytes to a file, and opened it in a
> format-specific viewer** — confirming a processing step that the new platform performed
> incorrectly. **Five steps, each eliminating one layer.**

> **Two rules.** Check what tooling your existing dependencies already ship — it is often the only
> way into a closed component. And **always try the most specialized tool first**: a dedicated
> diagnostic will answer in seconds what a general-purpose one makes you infer.

---

## Strategy 23 — Talk It Through

> **How?** Explain the bug in full detail — to a person, a group, or an inanimate object. Prepare,
> and choose the setting deliberately.
>
> **Why?** Explaining forces you to think it through completely, which **exposes the gaps,
> contradictions, and unexamined assumptions in your own understanding.** A listener may also
> contribute directly.

> This is the debugging form of teaching something to learn it: you keep working at the explanation
> until it holds together, and the places where it doesn't are your leads.

**This is different from asking for help** (strategy 10). There, you want someone else's knowledge.
Here, **the value is produced by you, in the act of explaining** — a listener is useful but
technically optional.

**When:** whenever you feel stuck, or that progress has slowed. Too early and you have nothing to
explain; too late and you've burned days that a conversation would have saved.

### What you're hunting for

1. **Missing information** — something you never established, like how data gets from one component
   to another, or why a step exists at all.
2. **Unnoticed correlations** — between a symptom and an input, between two observations, between
   something you ruled out and something you didn't.

Both convert directly into new leads.

### Who to talk to

**An inanimate object works.** It is always available, never busy, and the benefit comes from
articulating the problem out loud. This is why the practice exists and why it survives ridicule.

**A person can also push back** — ask probing questions, challenge a claim, suggest somewhere you
haven't looked.

> **Choose deliberately between shared context and fresh eyes.** Someone who knows the system lets
> you skip the basics and may recognize the pattern immediately — **but they likely share your
> assumptions and blind spots.** Someone who knows nothing about it will question things you stopped
> seeing years ago.

**A group** adds pressure that sharpens your explanation, diverse perspectives, and ideas that build
on each other. For bugs spanning several systems, getting one expert per area in a room is often the
fastest path. **Size it carefully** — enough coverage, few enough that people speak freely, and mind
the dynamics of who dominates or derails.

> A developer describing a video playback bug listed what he'd verified: the playback code was fine,
> the files existed, the encoding was right, and **every other video worked except this one**. He
> stopped mid-sentence. The file had an unusual resolution, which the code didn't handle.
> **The colleague contributed nothing but attention.** Enumerating the ruled-out set made the outlier
> visible.

### Prepare and run it

**Protect the time.** Book it and make yourself unavailable to interruption.

**Choose the environment for what you need:** a quiet room for thinking, a screen for showing
evidence, walking for generating ideas. These trade off against each other — **switching environments
mid-session is a legitimate tactic.** Remote works fine and adds easy screen sharing and shared
control.

**Prepare from your log** (strategy 18) — if you've kept one, you're already prepared. Bring
diagrams for anything structural.

**Cover, in order:** the symptoms and how to reproduce them; external dependencies and interactions;
where you've localized it and what happens when you debug; and **which causes you consider likely
versus which you've ruled out.**

> **Take questions throughout rather than deferring them** — deferred questions get forgotten, and a
> question is often the lead you were missing.

**Rephrase what you hear back to the speaker.** If you've misunderstood, using the wrong words makes
it obvious immediately.

> **When you're the listener:** understand the symptoms, the reproduction, and what's already been
> eliminated. Listen actively; note your questions instead of interrupting. Afterward, ask until you
> understand completely — **a missing detail means either they forgot it, or you've just found a new
> lead.**
