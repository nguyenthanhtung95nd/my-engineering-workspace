# Phase 2 — Probe (Strategies 4–12)

**Goal:** find an **entry point** — the spot in the sources that connects the symptom to whatever
produced it.

Systems are large, and indirection obscures the link between behavior and the code behind it.
Feature names drift between the UI and the implementation. And not every bug comes from code:
weak validation in tooling lets bad assets through, configuration can be wrong, and hardware or
third-party components you have no source for can be the real culprit.

---

## Strategy 4 — Try Shortcuts

> **How?** Use experience to guess which areas relate to the symptom. Check systems with a history
> of defects, and rule out ones whose responsibilities clearly don't touch this problem.
>
> **Why?** Narrowing by elimination is as valuable as guessing correctly. A shortcut works either
> way — it either finds the area or removes it from the search.

> **The trap.** Shortcuts are alluring, and it is easy to keep trying them without making progress.
> If they don't land quickly they actively slow you down, by postponing the real investigation.

Keep checking you're on the right track: does the spot you found genuinely fit the symptom? Is it
reasonable to connect this area to what you observed — or can you now rule it out?

> **Prefer the likely culprit.** A developer chased an HTTP bug deep into a widely used networking
> library. That library had years of hardening behind it; the bug was in their own usage of it.
> **Code written for this specific project is far more likely to be wrong than a dependency many
> people rely on** — though never treat any code as immune (strategy 16).

### Sources of a good guess

**This specific system.** Long familiarity teaches you its idiosyncrasies and how it fails.
Architecture knowledge tells you how work flows through it. **Knowledge of its technical debt is
the most valuable of all** — long-lived temporary workarounds and past hacky fixes are the first
places to look, because you have concrete reason to distrust them.

**This class of functionality.** If you've built something similar before, you know how it breaks.
Comparable implementations produce comparable defects, even across different projects and stacks.

> A box, blank, or question mark replacing a character in text tells you two things immediately:
> the character is outside the basic set, and the font or the decoder doesn't handle it. That's
> several concrete avenues before you've opened a single file.

**The framework or platform.** Knowing it tells you its constraints, the pitfalls people fall into,
how its failures usually present, what diagnostics it offers, and where it is weakest.

**The foundational APIs underneath.** Systems that talk to the same OS services, storage engines,
or protocol stacks inherit the same hazards. Where an API is easy to misuse, people misuse it the
same way repeatedly.

> One audio API took a length parameter that looked like a byte count but was actually a sample
> count. The result: audio that played correctly for half its duration, then turned to noise. **The
> shape of the symptom — exactly half — encoded the factor-of-two unit error.**

**Recurring design patterns.** Recognizing the pattern tells you its known weak points, which often
map directly onto the symptom.

> Missing user input almost always comes down to one of two models: the system *polls* state, and
> misses changes between polls; or it *listens* for events, and handles only one per cycle while
> discarding the rest. Two places to look, not a whole codebase.

**General engineering experience.** A freeze is most likely a deadlock or an unbounded loop — check
synchronization primitives and loop conditions. A failed write suggests a full disk, a permission,
or a lock. Even with no domain knowledge, treating the system as a black box and mapping which
inputs produce which failures narrows things fast.

### Focus on suspicious systems

**Three kinds of system attract defects:**

1. **Poorly understood ones** — pre- and post-conditions were never pinned down, so whoever
   implemented them improvised. These often sit *between* other systems, requiring you to
   understand everything they bridge.
2. **Genuinely complex ones** — asynchronous results, latency, intricate ordering requirements.
3. **Foundational ones** — used by everything, in more ways than the author anticipated. One small
   mistake in a scheduler or shared primitive surfaces as bugs throughout the system.

> **A tell that something was hard to build:** unusually heavy comments or unusually detailed
> internal documentation. If the original author felt the need to explain this far more than the
> rest of the codebase, treat that as a signal — and read what they wrote, because it often names
> the exact hazard.

**Systems that broke before will break again.** Repeated defects in one area usually share a root
misunderstanding. Worse, each fix layers more change onto an implementation nobody fully
understands, so fixing raises the odds of the next defect.

> **On blame.** People introduce defects through inexperience, deadline pressure, a prototype that
> was never productionized, or a component repurposed beyond its design. The reason never matters:
> assigning blame is useless. Improve the system instead.

### Rule out the irrelevant

Understand what each system is *responsible for*. Components handling unrelated concerns usually
don't talk to each other, and you can set them aside. This is the practical payoff of separation of
concerns: clear boundaries make the search space collapse.

> A developer investigating bad command line parsing was able to ignore input handling, UI, audio
> and the rest outright, because the architecture kept argument parsing independent. The
> investigation covered two files plus string and locale handling. The fault was in positional
> argument handling.

**But watch for connections that shouldn't exist:**

- **Memory corruption** links systems that have no logical relationship, by altering data in
  arbitrary places. Behavior differs between runs, and the same corruption in different locations
  produces entirely different symptoms — or none.
- **Shared foundational services** — schedulers, synchronization primitives, random number
  generators, file access — couple otherwise independent systems through a common dependency.

> **Watch global generator state.** A random number generator that keeps internal state silently
> couples every caller: drawing a number in one system changes what another system gets. Prefer
> generators where the caller owns the state.

### Know when to stop

**Time-box shortcuts to about an hour.** Usually you'll need far less, since the list of plausible
guesses is short. Move on after two or three, or as soon as your guesses stop coming from
experience and start coming from desperation.

**Cross off every system a shortcut eliminated.** That's permanent progress even when the shortcut
failed.

---

## Strategy 5 — Search the Internet

> **How?** Search for the error text, the symptom, or the behavior. Try general engines first, then
> specialized communities for your technology. Don't forget your own organization's intranet.
>
> **Why?** Someone has probably hit this before and may have more information than you do —
> possibly the solution.

> A build failed with an obscure type-redefinition error that looked like it would require tracing
> declarations through many headers. Pasting the error into a search engine returned the cause
> immediately: two headers had to be included in a specific order. **The deep investigation was
> available and would have worked — it just would have cost hours.**

This works in proportion to how widely used the technology is. Languages, frameworks, SDKs, APIs,
databases and tools all have other people hitting the same walls.

- **Don't scroll too far.** It's rare to find anything useful past the first 30–50 results. If
  they're not relevant, change the query rather than continuing down the list.
- **Escalate through specificity.** Start broad and generic; then a general engineering Q&A site;
  then documentation and communities dedicated to your specific technology. Specialized sources
  produce fewer false leads and higher-quality answers.
- **Most technologies have:** a public issue tracker, chat servers, official documentation, forums,
  a roadmap, and a support channel. Each is searchable, and the first two often hold answers that
  never made it into docs.

**The two operators that matter most** are *exclude a term* and *force an exact phrase*. Excluding
disambiguates names that collide with unrelated topics; quoting turns a vague query into a precise
one. Filters for site, file type, title, and date range narrow further.

> **Remember that output strings are usually composed at runtime.** Concrete values — numbers,
> names, timestamps — are interpolated before display, so searching the complete message finds
> nothing. **Search the static fragments only.**

**Searching for code needs a code search engine.** General engines strip the punctuation that
carries meaning in source, and don't index whole repositories. Use a dedicated code search, or
clone the repository and search it locally (strategy 11).

**Search your intranet too** — internal wikis, trackers, and project tools. Far fewer results, but
every one is specific to your situation. And if a similar bug was investigated before, **the person
who wrote it up may still be down the hall.**

---

## Strategy 6 — Check Version Histories

> **How?** Use version control to find a build that doesn't exhibit the bug, then narrow down to the
> change that introduced it.
>
> **Why?** The offending change tells you which parts of the system relate to the bug, and often
> how to fix it.

**Primarily for bugs where something that used to work now doesn't.**

### Find a working version

First establish whether it ever worked. Ask the reporter — they've likely used the feature before
and can say when it last behaved. Ask QA and other users. **Consider adding "when did you last see
this working?" to your bug report template**; people usually know but don't think to include it.

Then test a version from just before that point. **Early on, focus on recent changes** — a freshly
reported bug was usually introduced recently.

> A report of broad performance degradation arrived while the team was actively *improving*
> performance. Profiling confirmed the slowdown but found no hotspot. The developer remembered it
> had been fine two days earlier — which turned an unbounded search into a review of a handful of
> commits. A colleague had accidentally committed a local debugging change that disabled
> optimization for several functions. **"It worked two days ago" is a fact that bounds the search.**

**Binary search when you have no idea.** Halve the range repeatedly: test the middle revision,
keep the half that still contains the transition, repeat. Most version control systems automate
this (`git bisect` and equivalents), and will report how many steps remain.

> **Binary search only works if the bug has been continuously present since it appeared.** If it
> was introduced, fixed, and reintroduced, bisection will mislead you.

**Read commit messages** for which systems and behaviors changed, and check which files were
touched. **But don't rule a change out just because its message looks irrelevant** — messages and
file lists both omit important details.

### Decide what to test

**Use existing builds where you can.** Archived milestones, CI artifacts, released versions,
anything a colleague still has. Two large advantages: **you can parallelize the search across
teammates and QA**, and you skip building entirely — which matters, because your build-time
improvements won't apply to old revisions.

Combine approaches: narrow the range with prebuilt binaries, then bisect precisely from source.
And check your current public release first — if the bug isn't there, everything before it is
eliminated at a stroke.

**Mix and match where possible.** If you know the fault is in data rather than code, hold the code
fixed and vary the data. Swapping one artifact per iteration is far faster than rebuilding
everything.

### Identify the offending change

Commits rarely contain exactly one change. Review the modifications individually — for large
commits, binary search within the commit.

Then work out how to undo **only the harmful part**. The author had reasons for the change; the
goal is to remove the defect without discarding the improvement.

> **Work with the commit's author if they're available.** They can supply the background instantly
> and may already suspect why it broke — most people know which of their changes felt risky.

### Look forward, not just back

Examine changes made *after* your current revision — someone may already have fixed it, knowingly
or not. This is especially likely with third-party dependencies, where other users hit the problem
first.

For a dependency: check whether newer versions fix it, read the changelogs, ask for a roadmap or
public tracker. With source access you can confirm directly and **backport the fix**, which is
usually far simpler than taking a whole upgrade.

> **Push for source access to critical dependencies.** Without it, a defect in a closed component
> leaves you waiting on someone else's priorities — potentially at release time. Source access also
> protects you if the vendor becomes unresponsive or disappears.

**Check branches and forks too.** Fixes often exist on a release or hotfix branch before reaching
the mainline, and forks sometimes target exactly your use case. If you find one, decide
deliberately: adopt the fork (and lose upstream updates) or carry the single change yourself (and
maintain it against future versions).

---

## Strategy 7 — Attach the Debugger by Default

> **How?** Launch through the debugger every time, not just when you suspect trouble.
>
> **Why?** You can inspect behavior and data the moment anything goes wrong, instead of restarting
> and retracing steps the debugger would already have shown you.

**The core insight:** your source is a *template*. Execution fills it with actual values and makes
actual branch decisions, and **there is routinely a gap between the two**. Reading the code, you
assume a variable holds something and a branch goes one way. Neither assumption is reliable —
watching it happen is.

Control flow is harder to predict than it looks. Shared state can change a loop's bounds mid-flight;
early returns, exceptions, and non-local jumps can exit from deep in the call stack without any
visible indication, resuming execution somewhere else entirely.

### Break on errors automatically

Configure the debugger to stop when the program faults. On a crash it takes you to the offending
location, the call stack shows how you got there, and it recovers whatever variables it can.

Many runtimes let you **break on a specific exception type**, which finds the origin without
manually instrumenting every possible source.

> State can be hard to analyze after a fault — the stack or the data may already be corrupt — but
> the debugger usually still shows where the problem originated.

### Place breakpoints deliberately

Most bugs won't stop the debugger by themselves. You have to break on the lines you suspect.

- **Start at the top of functions**, or higher in the call stack. Early returns and conditions may
  mean execution never reaches a breakpoint placed deeper.
- **Place them outside loops and conditionals** even when you're sure the body executes. The fact
  that you're debugging proves your assumptions are unreliable.
- **Limit the first set** to a few functions near where you think the fault is. Too many generic
  breakpoints high in the stack makes it impossible to tell which hits are relevant.
- **If nothing triggers**, move higher and get more generic until something does, then step
  downward into the failing path. In the worst case, start from the program's entry point.

**Remove or disable breakpoints when you're done.** Rediscovering stale breakpoints during a later
session wastes real time.

### When the debugger interferes

Occasionally the debugger changes the outcome — masking a race, altering timing, or being detected
by the program itself.

- **Attach after reproducing.** You won't watch it happen, but you can examine the wreckage and
  reason backward from the state.
- **If the debugger itself causes a failure, investigate that first.** Ignoring it will cost you
  far more over time than fixing it. Only fall back to other strategies if the two problems are so
  entangled that separating them isn't worth it right now.

---

## Strategy 8 — Instrument the Program to Report Problems

> **How?** Modify the system so it tells you when something is wrong: assertions, real error
> handling, and recognizable marker values.
>
> **Why?** The program has access to everything about its own execution. Make it report what it
> knows instead of inferring it from the outside.

> **This means changing code before you understand the bug.** Be deliberate: **every change risks
> altering the behavior you're investigating.**

### Assertions

An assertion states a condition that must hold, and stops execution where it doesn't. Use them for
pre-conditions, post-conditions, and any assumption you're relying on. Most languages provide them.

**Place assertions as early as possible** — the goal is to fail at the point where the assumption
is first violated, not where the consequence eventually surfaces.

> **Assertions and error handling are different tools.** Assert on *exceptional* conditions that
> indicate a programming mistake. Handle *expected* failures — a missing file, a refused connection
> — as ordinary control flow the caller can respond to. Often you want both: the assertion fires
> during development and testing, while shipped builds degrade gracefully.

**Make assertions break into the debugger** rather than just terminating. Being dropped at the
violation with full state intact is dramatically more useful than a message and an exit.

Where your toolchain supports compile-time assertions, use them for invariants that can be settled
without running anything.

### Handle errors properly

**Check every result that can indicate failure** — from your code, from libraries, from the
platform. Succeed quietly; on failure, report it and attempt recovery.

Recovery usually takes one of four shapes: **retry with different arguments**, **retry later**,
**call something else**, or **degrade and continue without the feature**. If recovery affects the
user experience — longer waits, a disabled capability — say so rather than failing silently.

Skipping error handling is acceptable in a prototype you run under a debugger. It is not acceptable
in anything you ship.

> A setup tool kept failing opaquely because the platform refuses installations while a reboot is
> pending. The installers *were* reporting this, via a specific exit code nobody was checking.
> **Checking return values turned an invisible failure into a one-line diagnosis.**

### Use recognizable marker values

Fill memory, fields, or records with distinctive sentinel values so you can tell at a glance what
has been written, what hasn't, and what has been released. The same idea works as **guard values**
around a region, revealing writes that overrun their bounds.

A good marker is **rare in real data and obviously wrong on sight**. Zero-filling is common but a
poor marker: zero is a plausible real value, so it hides the very bugs you're hunting. Conventional
markers are deliberately conspicuous — and ideally cause a visible failure if they're ever
mistakenly used as an address or executed.

Many runtimes already do this in debug builds, using distinct patterns for uninitialized memory,
freed memory, and guard regions. **Learn your platform's patterns — recognizing one tells you
immediately what went wrong.**

### Don't break the reproduction

> **The cautionary case.** A team facing a release deadline found a bug that disappeared under a
> debugger. They added log statements; it disappeared too. Out of time, **they shipped with the log
> statements in place as the "fix."** The root cause was never found.
>
> The likely mechanism: logging changed execution timing, or moved code and data to different
> memory locations. **Never do this on purpose.** Any later change can undo the accidental fix, and
> the bug returns at a worse moment.

Make as few changes as you can, and **confirm the bug still reproduces after each one**.

### Keep the instrumentation, switched off

Don't delete it when you're done. Bugs recur, and new ones appear in the same areas. **Error
handling in particular is worth keeping permanently** — it makes the system more robust and gives
users actionable feedback.

Make assertions, markers, and diagnostic output individually switchable, **off by default in
anything you ship**, since they cost performance and can surface confusing messages.

---

## Strategy 9 — Remove Randomness

> **How?** Find what makes behavior vary between runs, then eliminate or pin it.
>
> **Why?** It makes the bug reproducible. And if the variability is itself unintended, **tracing it
> to its source often leads directly to the root cause.**

Computers are deterministic. A bug that appears random depends on something that varies — and that
something is findable.

### Why determinism is worth having anyway

Beyond debugging, it makes **testing** meaningful (deviations become visible), **automation**
tractable, the **user experience** predictable, and **distributed agreement** cheaper.

Full determinism is hard: every component must cooperate, including dependencies you don't control.
**But you don't need it everywhere** — making only the system containing the bug deterministic is
just as effective.

### The six sources

Work through these; they are exhaustive enough to be used as a checklist.

**1. Time.** The wall clock, elapsed time since start, and intervals between events. The less
predictable the timing, the more random the behavior looks. **Find every place the code reads a
clock** — including indirectly, via an accumulated delta derived from one. Pin it: a fixed
timestamp, a fixed starting point, or a fixed interval per step.

**2. Uninitialized or stale data.** Reading memory or fields that were never written yields
whatever was there before. Values look random because they *are* leftovers. Audit the code paths
around your bug and ensure everything is explicitly initialized. **Routing allocation through a
single wrapper** makes zero-initialization easy to toggle and makes every allocation traceable.

**3. Concurrency.** Scheduling decisions differ between runs, and parallel execution makes
interleaving genuinely non-reproducible. Finding where concurrency *starts* is easy; determining
what actually runs in parallel is the hard part. **Force serial execution** where you can — run
everything on one thread, or use locks to serialize the regions in question. Watch for side
effects: some code waits on parallel work and will deadlock or stall when serialized.

**4. Pseudo-random generators.** They derive each value from the previous one, seeded at startup —
commonly from the clock, which is exactly why results differ per run. **Pin the seed to a constant,
or return a fixed value**, and the sequence becomes reproducible.

> If your system depends on generated values for core behavior, own the generator. Different
> platforms and standard libraries produce different sequences from the same seed — a source of
> bugs that only appear after porting, and only for certain inputs.

**5. External input.** Users, devices, sensors, files. Unpredictable in timing and content. Avoid
it entirely while debugging, or automate it (strategy 3). **When reading files, control their
content *and* metadata**, using setup and teardown that recreate the environment identically.

**6. Communication.** Anything arriving from another process or machine. You cannot make a network
deterministic. Remove it if you can; otherwise **return a fixed response, or replay a recorded
exchange.**

### Put determinism to work

> If the randomness isn't itself the bug but the bug occurs unpredictably, **the two are related.**
> Find the source of variability and you have a thread leading to the cause.

Three distinct payoffs:

1. **Force the bug to always happen** — so that when it stops happening, you know your fix worked
   rather than the bug merely hiding again.
2. **Force the configuration where it never happens** — an immediate workaround that unblocks
   others (strategy 28), and occasionally the permanent fix outright.
3. **Compare a good run against a bad one.** With the variable pinned both ways, diff the behavior
   or the logs to see exactly what diverges.

> A rendering bug appeared only in one simulated weather state, which the system chose randomly at
> startup and changed periodically. Finding both selection points and forcing the state made the
> bug reproduce on **every** launch.

### Genuine hardware randomness

Bit flips from radiation, failing components, interference, and power fluctuation are real but
**overwhelmingly unlikely** relative to the alternatives. Treat hardware as the last hypothesis,
never the first.

---

## Strategy 10 — Ask Colleagues for Help

> **How?** Ask the person whose expertise covers the area. Adapt how much context you give to the
> person you're asking.
>
> **Why?** A specialist can resolve in minutes what costs you days — and a single small clue often
> unlocks the whole investigation.

### Within your team

**Investigate first, so your questions are better.** Even a failed investigation teaches you the
system, and makes your question precise enough that your colleague doesn't have to retrace your
steps.

**When to ask:** cover the obvious ground first — try a shortcut (strategy 4), write down your
progress (strategy 18), and try explaining it aloud (strategy 23).

> **The rule of thumb:** spend at least 20 minutes investigating yourself. If you're making
> progress, keep going. If you've been completely stuck that whole time, reach out. **It is better
> to risk asking too early and often than too late or not at all.**

> A junior engineer spent two days deep inside a renderer on a bug the resident graphics expert had
> already fixed locally after hitting it themselves. Two days, recoverable by one question.

**Calibrate the detail.** Giving only the bare facts keeps your colleague open-minded; **sharing
your theories can bias them into your own blind spot.** Giving everything risks burying the signal.
There's no universal right answer — learn each person's preference, and if the conversation stalls,
**trickle information out: facts first, then suspicions.**

> **Whatever you share, separate theories from facts explicitly.**

**Be the person others can ask.** Signal availability. Helping colleagues is part of the job, not a
distraction from it — your expertise saves them hours at a cost of minutes. And **repeated questions
about something you built are direct feedback** about what to make clearer next time.

### Outside your organization

**Start with the most specific channel and widen**: the vendor's support, the project's issue
tracker, the framework's community, then general forums. The original authors are the best source,
but community members often know your specific use case better.

**Write a genuinely complete report** (see `workflow-and-root-causes.md`). Err toward too much
detail — outsiders know nothing about your system and can't easily ask follow-ups.

> **Respect confidentiality.** Strip proprietary details before posting anywhere public, and
> consider whether your identity should be attached.

**Supply a minimal reproducible example** (strategy 20). Maintainers are time-constrained and
prioritize severe, frequent, well-characterized problems. A minimal repro moves you to the front.

**Expect delays, and be persistent.** First-line triage exists to filter out user error; if you're
confident the fault is genuine, keep pushing until you reach someone who can act on it.

> After the team exhausted its own ideas on a rendering bug that appeared on only one vendor's
> hardware, someone emailed an engineer at that vendor — a contact obtained from a conference
> business card — attaching the minimal repro. The reply arrived by Monday. **The fault was their
> own code; that vendor's driver was simply the only one strictly following the specification.**

---

## Strategy 11 — Search in All Files

> **How?** Search source, assets, configuration, and binary data for strings you've seen in the
> output or the interface. **Use partial strings**, since text is usually assembled at runtime.
>
> **Why?** Text is how systems are wired together and how they describe themselves. It is the most
> reliable thread from an observed symptom back to the code that caused it.

### Pick the right tool and settings

Your IDE knows the project structure and can search symbols by kind. A dedicated search tool is
faster and better suited to files outside the source tree. A fast filename search finds files you
only half remember.

**Check the defaults.** Many tools skip binary files, large files, or ignored directories by
default — sometimes exactly where your answer is. Conversely, restricting the search to relevant
file types is the simplest way to cut the noise.

### Choose terms that actually match

Start broad and case-insensitive, then tighten. Regular expressions are worth knowing: they let you
match families of names, numeric literals of varying precision, or calls with any arguments.

**Use text the system emitted.** Log lines, UI labels, error messages, protocol payloads, serialized
output — the system generated them, so something in the sources produced them.

**Guess the vocabulary.** If the bug involves input handling, the implementation probably contains
some variant of *input*, *key*, *pointer*, *touch*, or *device*. You can rule out wrong guesses
quickly.

> **Text the user sees may not exist verbatim in the code** — it may be localized, or assembled
> from fragments.

### Search beyond the source

Logs · assets · **configuration and settings**, which often live outside the project in hidden or
platform-specific locations · databases, if you have tooling for them · **project metadata** in
your tracker, which may hold the history of a similar bug · documentation, for known limitations ·
version control history and your own notes.

### Read non-text files anyway

The boundary between text and binary is softer than it looks. Most binary formats contain readable
fragments — identifiers, paths, embedded strings — and your search tools can find them. A hex
viewer shows you the rest, and is indispensable when the format itself is what's wrong.

### Handle composed strings

A message like `Processed 42 records` almost never exists as a literal. The number — and often more
— is interpolated. **Search only the static fragment**, and where the fragment is too common, use a
pattern that allows for the variable part, or pick a short but unusual substring including nearby
punctuation.

### Make your own code searchable

> The names you choose are the names someone will search for later, including you.

Favor names that are **distinctive**, not merely descriptive. A short, common word buried inside
dozens of longer identifiers is nearly unsearchable; a specific compound name goes straight to the
one place that matters. Where a name can't be unique, **put a searchable marker in a comment** —
and use a distinctive, agreed convention so markers can be found and cleaned up reliably.

---

## Strategy 12 — Collect Crash Dumps

> **How?** Capture the process state at the moment of failure, and build a path for those captures
> to reach you from testers and users.
>
> **Why?** They let you debug failures that happen anywhere — on machines you'll never touch, in
> conditions you can't reproduce.

> **Anything you give to testers or users should be able to capture a crash.**

### What a capture gives you

The state at failure: the call stack, the thread list, loaded modules, the fault reason, and
whatever memory you chose to include. **Loading one into a debugger gives you most of what you'd
have had if you'd been attached live.**

Most crashes come from faults the hardware raised to stop the process — invalid memory access,
illegal instructions, division by zero. These are not recoverable and should not be caught and
ignored. **Invalid access and illegal instructions usually mean a bad pointer or reference.**

**The limitation is that a capture isn't interactive.** You see one frozen moment, not how it got
there. And since captures usually come from optimized release builds, the code you're shown may not
correspond cleanly to the source.

> If a specific function crashes repeatedly and you can't tell why, **ship a build with optimization
> disabled for just that function** and capture again.

### Make captures usable

1. **Capture out of process where you can.** The more logic that must run inside a process that has
   already failed catastrophically, the more likely the capture itself fails. A separate handler —
   or a watchdog with its resources reserved in advance — is far more reliable.
2. **Keep the symbol files.** Release builds are stripped, leaving addresses without names.
   **Symbols are tied to one exact build**, so archive them per release alongside the artifacts.
   They are large; budget for it, and decide deliberately whether to keep third-party symbols too.
3. **Choose what memory to include.** Memory dominates the size. Excluding it keeps captures small
   but can discard the thing you needed.
4. **Get them back automatically.** At minimum, tell the user a capture exists and where. Better:
   upload it. Best: a service that symbolicates, groups similar failures, and ranks them.
5. **Group and count.** Aggregation turns individual captures into priorities — what fails most,
   how stable each release is, whether something marked fixed has returned.
6. **Attach context.** Logs, hardware and OS details, available memory, and what the user was doing.
   **Patterns across captures often reveal the cause** when no single capture does.

**Use an existing solution before building one.** Platform vendors, open-source libraries, and
commercial services all cover this, and they handle the platform-specific complexity that makes
capture code hard to get right.

> **Introduce this early, not at release.** Captures during development weed out failures before
> they reach users, and give testers hard evidence to attach to reports.
