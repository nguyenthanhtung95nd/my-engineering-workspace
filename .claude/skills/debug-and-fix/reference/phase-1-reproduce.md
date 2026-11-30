# Phase 1 — Reproduce (Strategies 1–3)

Reproducing confirms the bug is real and lets you gather information firsthand instead of relying
on someone else's account. The more you can see for yourself, the easier the root cause is to find.

**Goal of this phase:** a bug you can trigger reliably enough to study, fast enough to iterate on,
and ideally automated so the machine does the work while you do something else.

---

## Strategy 1 — Reproduce the Bug Yourself

> **How?** Emulate the reporter and follow the reproduction steps as closely as possible. Then
> introduce variations and explore how they affect the bug.
>
> **Why?** You experience the bug the way the reporter encountered it and a user would observe it,
> which teaches you about the bug and its environment. Variations tell you which steps and details
> are actually essential.

Simply using the program is the most straightforward way to start. It requires no special
knowledge, tooling, or setup, so you can begin immediately.

### Re-create the user experience

Observe the circumstances that triggered the bug and what prerequisites must be in place. If you
haven't recently used the feature, you also gain background about its context.

Fill in observations missing from the report: How exactly does the bug manifest? What does it look
like? As you understand it better, **reevaluate its impact** — but discuss any reprioritization
with the original reporter, in case you overlooked something.

> **Why this matters more than it looks.** A report said a network connection dropped when an input
> device was disconnected. Debugging the network code would have been the obvious move and the
> wrong one: disconnecting the device raised a modal dialog, which blocked the network code from
> running, so the connection timed out. Invisible from inside the networking layer; obvious the
> moment someone actually used the program.

### Emulate the reporter

Follow each step as closely as possible, and understand what each one entails.

You may save time by using shortcuts to skip steps — **but if the bug stops reproducing when you
skip a step, stop skipping it and work out how that step contributes.**

**Match the environment** as closely as you can: hardware, OS or firmware version, drivers,
runtime, input method, resolution, display, other software running concurrently, free disk space.
Reproduction steps are usually only valid for the environment where they were first observed.

If it still won't reproduce, start over and do everything exactly as described — all steps in one
sitting, from a clean install, including any delays the report mentions (a bug may only appear
after the program has sat idle for hours).

Only after following the steps closely *and* trying your own variations should you ask for a more
reliable reproduction. It's easy to miss subtleties in someone's instructions and hit a wall even
when the steps are correct.

**If the reporter can reproduce it and you can't:** have them demonstrate. You may spot a
difference, or the cause. If that fails, ask them to run the steps on *your* debugging machine —
they may be interacting in a way you can't emulate, or performing a step they forgot to write down.

Once you succeed, add your findings to the report, including anything that differed from the
original situation.

### Introduce variations

Goal: identify unnecessary steps, learn the interdependencies, and ideally isolate the one action
responsible. How much time to invest depends on how elusive the bug is — skip this if it already
reproduces easily and you have a promising lead.

- **Skip steps** to find which are essential. Reporters commonly associate actions with a bug
  simply because they happened to be doing them. Remove what isn't needed.
- **Change the order** to learn interdependencies. One step alone may put the system in the bad
  state while the rest merely navigate there; or several may build on each other.
- **Vary the timing between steps.** If timing matters, that points at interdependencies.
- **Trigger it elsewhere** in the system — a different screen, form, endpoint, or record. Change
  what else is loaded at the same time.
- **Avoid the triggering action entirely.** Is everything else fine, or does a different symptom
  appear? *Nothing else wrong* suggests the fault is local to that one step. *A new symptom*
  suggests an earlier action corrupted the state and the last step merely revealed it.

### Beware of multi-party complexity

Bugs involving one instance are far easier to reproduce than those needing several processes,
services, or users.

1. **Confirm it genuinely requires the distributed scenario.** Try a single instance first, then
   introduce variations that make it behave more like the multi-party case.
2. **Reduce the human cost** where the topology is unavoidable: run several instances locally, or
   leave a second machine running while you drive the first.
3. **Automate part of it** (strategy 3) if a bug needing several active humans isn't quickly fixed.

If you must involve other people, don't waste their time. Have a written plan, distributed with the
bug report, answering: which variations you want to try, what alternatives you'll fall back on, and
what candidate fixes you have lined up if you reach that stage.

---

## Strategy 2 — Shorten the Feedback Loop

> **How?** Reduce the time between modifying the system and seeing whether the bug still happens.
>
> **Why?** Every investigation step costs one loop. Halving the loop doubles how many hypotheses
> you can test in a day.

Four stages are optimizable: **build → deploy → start up → reach the failing state.**

### Build

Find what actually dominates your build before optimizing it — measure, don't guess.

The levers are the same regardless of stack: **compile or bundle less** (narrow the dependency
graph so a small change doesn't trigger a large rebuild), **reuse previous work** (local and shared
build caches), **parallelize or distribute** across cores and machines, and **lower optimization
levels locally**, keeping the expensive settings for release and QA builds.

> **Caution:** aggressive optimization settings can change behavior. A bug may appear only in
> optimized builds, or vanish in them. If changing the build configuration changes the bug, that's
> evidence — record it rather than discarding it.

**While iterating, avoid changes that trigger wide rebuilds.** Declaring something locally instead
of in a shared header or module is a legitimate temporary hack. **Mark every such hack with a
unique, searchable comment** so you can find and revert all of them before committing.

The same applies to assets and generated artifacts: process them on demand instead of up front,
reduce their quality for development builds, and parallelize the pipeline.

### Deploy

If deployment is the bottleneck, **transfer less and transfer faster**: ship only the subset the
bug needs, replace individual artifacts rather than whole archives where the platform allows it,
serve files on demand from your machine, and check the physical link (cable, port, network
standard) — it's often the cheapest win.

> **Be careful not to remove something that influences the bug.** If the bug is timing-related,
> trimming the payload can make it vanish. After any environment change, confirm the bug still
> reproduces and still behaves the same way.

**Hot reloading** — swapping code or assets at runtime without restarting — is the biggest single
win where the stack supports it. Be aware it's a development-only tool, often under-tested, and
prone to its own bugs. If behavior gets strange, restart clean before trusting what you see.

### Start up

Attack anything that makes you wait or act manually: splash and legal screens, preloading of data
this bug doesn't need, navigation through menus or flows, authentication steps.

> **Waiting is worse than it appears.** Every switch between waiting and acting loses time — and
> invites distraction. Context switching can make you forget a lead you were holding, or how you
> executed a step.

Then reduce the duration of individual steps: fewer repetitions, shorter waits, prefilled fixtures
instead of data you create by hand. **After tweaking a step, confirm it still reproduces the bug.**

Finally, optimize loading itself where it's worth it: read less, read faster, decompress in
parallel, resolve dependencies early.

### Reach the failing state

Once running, get to the failing screen, record, or code path as directly as possible — via
configuration, a command line argument, a saved state, or a purpose-built shortcut (strategy 19).

---

## Strategy 3 — Automate the Reproduction

> **How?** Make the machine perform the reproduction: configure startup to land in the right place,
> script or hardcode the steps, replay recorded input, restore a saved state, or call the failing
> code directly.
>
> **Why?** An automated reproduction frees your time and scales. It is decisive for bugs that occur
> infrequently, demand exact timing, or require many long steps.

### Whether to automate

If it's cheap to set up, it's almost certainly worth it. Automation pays off when:

- Reproduction needs many steps, or long-running ones.
- The bug is rare, or getting the reproduction right takes many attempts.
- The machine can be **faster** (it knows exactly when to start the next step, and can skip the UI
  entirely by calling the code directly).
- The machine can be **more precise** (exact position, exact timing, every time).
- It **scales** — leave it running overnight, over a weekend, or across several machines.

> **Non-negotiable requirement:** the automated reproduction must **notify you when the bug occurs**
> and leave you something to inspect — an attached debugger, a log, a dump, a captured state. If you
> reproduce the bug but can't see what happened, you have gained nothing.

### How to automate

**Configure the entry point.** The cheapest form: pass the target screen, record, or scenario as a
command line argument or configuration value so startup lands where you need it.

**Script or hardcode the steps.** Call the functions that user actions would trigger, or inject
synthetic input. Hardcoding gives maximum power and no intervening layer, at the cost of a rebuild.
An external script turns around faster but adds a layer that may itself affect reproduction, and
requires exposing everything it needs to call.

> Be realistic about cost: a step like "create a document containing at least 4,000 edits"
> summarizes an enormous number of individual actions. Automating it requires orchestration —
> sequencing, delays, waiting for feedback, tracking progress over time.

**Replay recorded input.** More general than scripting specific steps. Works best against a
deterministic system (strategy 9). Can hook into the application's own input layer, or sit at the
OS level — the latter works across programs and is indistinguishable from real user input.

> **Changing the interface invalidates your recordings.** Either avoid such changes while they
> matter, or re-record.

**Call the failing code directly.** Once you've isolated roughly where the bug lives, skip the user
path entirely: invoke the suspect function with specific arguments, **as early in startup as
possible** — immediately after its dependencies are ready, or as the first statement in the entry
point if it has none. This collapses the loop to almost nothing.

This is also the fastest way to find *which inputs* break it: call it in a loop over a range of
values, or repeatedly until it fails if the failure is intermittent. **Keep notes on which
configurations you've tried** so you don't repeat your own work (strategy 18).

**Restore a saved state.** If you can capture the state just before the failure and reload it, you
skip every preceding step at once. Ask the reporter for such a state if your system supports it.

> **Caveat:** a saved state may itself be corrupt, sending you after a different bug entirely — or
> it may not faithfully reproduce the original conditions.

### When you can't automate

That is itself information. It suggests a genuine human component — some timing, variation in
movement, or interaction pattern you haven't characterized yet.

It may also mean your shortcuts are skipping something that matters. **If skipping an action
prevents reproduction, that action is important**, and you must account for it when designing the
fix.
