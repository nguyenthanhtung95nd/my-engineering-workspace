# Case Studies

Real investigations, written up to show how the workflow behaves in practice — **including the ones
that failed and the one where the root cause was never found.**

These are calibration, not instruction. The technologies are incidental and deliberately left
unnamed; what transfers is the shape of each investigation. Notice how often the **first theory was
wrong**, and how often the root cause sat in a completely different system from the symptom.

---

## 1. The bug that was never found

**Relates to:** the workflow as a whole.

| | |
|---|---|
| **Symptom** | A program crashed, very rarely, when the user closed a search feature after using it. The search ran concurrently so the interface stayed responsive. |
| **Investigation** | Attached a debugger and tried to reproduce. Tried to find reliable steps. Read the code looking for mistakes. **Nothing.** |
| **Escalation** | Automated the reproduction: open the feature, search, close, repeat. Left it running all weekend, expecting a clean call stack on Monday. |
| **Result** | **Nothing.** It was still happily failing to reproduce. |
| **"Fix"** | Added synchronization "for safety" in places the developer was confident didn't need it. The bug became **rarer but did not stop.** It shipped that way. |
| **Root cause** | **Never found.** |

> **Why it matters.** Adding synchronization without a confirmed cause is a HYPOTHESIS dressed as a
> fix. The bug becoming *rarer* is evidence the change touched something real — **and equally
> evidence that the root cause survived.** A workflow is what separates "I tried things" from "I
> ruled things out."

---

## 2. Debugging the wrong process

**Relates to:** strategy 4.

| | |
|---|---|
| **Symptom** | A simple-looking bug in an internal tool. Clear report, modest change required. **None of the breakpoints ever hit.** |
| **Failed attempt** | Investigated the development setup instead — the IDE, the build configuration, whether debug information was present. A lot of time, no problems found. |
| **Breakthrough** | Stepped back and asked what the program actually did *at launch*. |
| **Root cause** | The executable being launched merely checked for updates, then started **a different executable** — the one that did the work, and the one nobody was attached to. |
| **Fix** | Attach to the right process. |

> **The lesson:** when the tooling itself seems broken, question the setup *one level up* before
> questioning the tool. "My breakpoints don't work" has a small number of causes, and
> "you're debugging the wrong process" is high on the list.

---

## 3. The network bug that was a modal dialog

**Relates to:** strategy 1.

| | |
|---|---|
| **Symptom** | Report: a network connection dropped whenever an input device was disconnected. |
| **The trap** | The obvious move is to debug the networking layer and work out how device events could possibly reach it. |
| **What worked** | Reproducing it personally, once. |
| **Root cause** | Disconnecting the device raised a **modal dialog**, which blocked the loop that serviced the connection, so it timed out. |

> **The lesson:** the symptom's *domain* (networking) was not the cause's domain (UI modality).
> **From inside the networking code this is nearly invisible**; from the user's seat it is obvious
> within seconds. This is the single strongest argument for reproducing before investigating.

---

## 4. Four layers to the root cause

**Relates to:** the Examine phase.

| | |
|---|---|
| **Symptom** | Pressing one button made the application work for a while, then misbehave. |
| **The chain** | 1. The **asset** defining that screen referenced a **function**. 2. That function read a **file** recording the state at last shutdown. 3. The file explained why a step was being skipped. 4. The fault was in a **different function** — the one that *wrote* that file. |
| **Root cause** | The state-writing function. |

> **The lesson:** the entry point was four hops from the cause, and the trail crossed **asset → code
> → data → code**, needing different tools at each stage. **Stopping at the first plausible spot
> would have produced a symptom-level fix** that left the corrupt state being written.

---

## 5. A performance regression that wasn't in the code

**Relates to:** strategy 6.

| | |
|---|---|
| **Symptom** | A report of broad, system-wide slowness — arriving while the team was actively *improving* performance. |
| **Confirmation** | Reproduced it, then profiled. The profiler **confirmed the slowdown but showed no hotspot and no obvious culprit.** |
| **Key fact** | The developer remembered it had been fine **two days earlier.** |
| **Method** | Reviewed every commit in that two-day window. |
| **Root cause** | A colleague had accidentally committed a local debugging change that **disabled compiler optimization for several functions**, so they could step through them in a release build. |
| **Fix** | Remove the directives. |

> **The lesson:** a diffuse slowdown with no hotspot often means the cause isn't *in* the logic at
> all, but in **how the code was built**. And "it worked two days ago" is a FACT that converts an
> unbounded search into reviewing a handful of commits.

---

## 6. Off by a factor of three

**Relates to:** strategy 17. The cleanest demonstration of hypothesis discipline here.

| Step | Content |
|---|---|
| **Symptom** | Geometry stopped rendering correctly. |
| **Hypothesis** | The wrong element count was being read from the file. |
| **Evidence** | The count the program read differed from the authoring tool's by **exactly a factor of three** — suggesting the tool was conflating two related units. |
| **Test 1** | Multiply the count by three **in the rendering code**. → Fixed. |
| **Test 2** | Revert that; instead force the correct count **in the loading code**. → Also fixed — proving the fault lay upstream of rendering. |
| **Real fix** | **In the exporter that wrote the file.** |

> **The lesson:** two deliberately crude fixes, in two different layers, used **purely as evidence.
> Neither was kept.** Each one narrowed where the bad value originated, and the real fix landed in a
> third place neither test touched. Exact-ratio discrepancies are almost always a unit or
> cardinality confusion.

---

## 7. Two defects, five cheap tests

**Relates to:** strategy 17.

A function computing an average always returned zero.

| Hypothesis | Test | Result |
|---|---|---|
| The caller computes the element count wrongly | Hardcode the count | **No change** → ruled out |
| The loop doesn't run over all elements | Add output inside the loop | **The loop never executed at all** |

**Root cause A:** a stray statement terminator immediately after the guard condition, which
detached the conditional from the block below it — so the early return ran unconditionally.

With that fixed, it began failing *intermittently* and still returned wrong values.

| Hypothesis | Test | Result |
|---|---|---|
| This function is responsible | Comment out the call | Wrong result, but **no more crashes** |
| The loop is responsible | Comment out the loop | **No crashes** |
| The loop reads out of bounds | Instrument the loop | **It ran one iteration too many** |

**Root cause B:** an inclusive bound where an exclusive one was required.

> **The lesson:** every test was seconds of work — a hardcoded value, a commented-out call, one
> print statement. **The first hypothesis was wrong, and eliminating it was still progress.** Note
> also that fixing one defect *revealed* another; "the symptom changed" means keep going, not
> "done."

---

## 8. A crash in a dependency, caused by an asset

**Relates to:** strategy 16.

| | |
|---|---|
| **Symptom** | A crash appearing after release. |
| **Evidence** | Crash capture was in place, so the team knew it failed **inside a third-party physics component.** |
| **Difficulty** | Nobody could see how execution could legitimately reach that failure, so reproduction stalled. |
| **Breakthrough** | A colleague noticed it **always happened when interacting with one particular object** — an object placed throughout the world, which is why the crash appeared to come from everywhere. |
| **Root cause** | That object's collision data was configured incorrectly. |

> **The lesson:** the crash's location (a dependency's code) and the cause (an asset) were in
> entirely different categories. **The scattered reproduction looked like randomness but was one
> object appearing in many places** — a distribution pattern, not a random one. Ask what the failing
> cases have in common before concluding something is random.

---

## 9. The hardware-specific bug that was our own code

**Relates to:** strategy 10.

| | |
|---|---|
| **Symptom** | A renderer produced corrupted geometry — **even for trivial shapes** — but **only on one vendor's hardware.** |
| **Failed attempt** | Extended discussion within the team produced no progress. |
| **Action** | A developer emailed an engineer at that vendor, using a contact from a conference, attaching **a minimal reproducible example.** |
| **Outcome** | A detailed reply by Monday. |
| **Root cause** | **Their own code.** They were supplying an incorrect data layout parameter. Every other vendor's implementation silently tolerated it; this one followed the specification strictly. |

> **The lesson:** a defect that appears on only one platform feels like a platform defect. Usually it
> is **your latent defect, exposed by the one implementation that doesn't paper over it.** The prime
> directive — assume it's your fault — was correct here. Note also that the minimal repro is what
> made a cold outreach worth answering.

---

## 10. The file that was different

**Relates to:** strategy 23.

| | |
|---|---|
| **Symptom** | A media playback bug. |
| **Method** | The developer asked a colleague to look, and narrated what he'd established: the playback code was correct, the files existed, the encoding was right, and he'd tested playback elsewhere in the product — **everything worked except the one file in the report.** |
| **Breakthrough** | **Mid-sentence.** He went back and checked that file: it had unusual dimensions. |
| **Root cause** | The code didn't handle those dimensions. |

> **The lesson:** the colleague contributed **nothing but attention.** Enumerating the ruled-out set
> out loud made the outlier visible. "Everything works except X" is a complete diagnosis waiting to
> be noticed — the question is always *what is different about X*.

---

## 11. The parameter that lost its shape

**Relates to:** strategy 14.

| | |
|---|---|
| **Symptom** | Objects intermittently missing at runtime. |
| **Root cause** | A function meant to store four values **stored only one.** The composite parameter lost its size information when passed across the function boundary, so the size query inside returned the size of a reference rather than of the data — making the loop run once. |
| **Cost** | **Several people, multiple days.** |

> **The lesson:** the code reads as correct to anyone who assumes the size survived the call. This is
> exactly why strategy 14 insists on knowing your language's rules: **you cannot mentally execute
> code whose semantics you've assumed rather than verified.** Any construct where a value's shape or
> type changes implicitly at a boundary deserves suspicion.

---

## 12. Addresses truncated by a port

**Relates to:** strategy 15.

| | |
|---|---|
| **Context** | A low-level system, heavily reliant on direct memory references, ported from a 32-bit to a 64-bit architecture. |
| **Symptom** | Most things worked; a few stubborn minor issues resisted investigation. |
| **Breakthrough** | The team noticed **every reference had zeroes in its upper half.** |
| **Root cause** | References were being stored in an integer type sized for the old architecture, then converted back — **silently discarding the top half of every address.** |

> **The lesson:** no logic analysis was involved. **The *shape* of the values identified the bug** —
> a consistent, structured pattern where there should have been variety. Scan your data for shape
> before you reason about behavior.

---

## 13. Eliminating one layer at a time

**Relates to:** strategy 22.

| Step | Action |
|---|---|
| **Symptom** | A new rendering backend produced output subtly different from the specification. |
| 1 | Used a frame capture tool: **all commands present and correctly ordered.** ✔ eliminated |
| 2 | Compared against a platform where the backend worked → narrowed it to **lighting**. |
| 3 | Compared the relevant input textures between platforms → **they differed.** |
| 4 | To rule out the API and the loading path, set a breakpoint **immediately after the data was read into memory.** |
| 5 | **Dumped the raw bytes to a file and opened it in a format-specific viewer.** Comparing against the original input confirmed the suspicion. |
| **Root cause** | A data-processing step the new platform performed incorrectly. |

> **The lesson:** five steps, **each eliminating exactly one layer.** When data is meaningless as raw
> bytes, copying it out of the debugger into a tool that understands the format is a standard and
> underused move — without it this bug was effectively invisible.

---

## 14. The bug "fixed" by logging — what not to do

**Relates to:** strategy 8.

| | |
|---|---|
| **Context** | A team approaching release found a bug they could not explain. |
| **Observation 1** | It **never occurred under a debugger.** |
| **Observation 2** | They added log statements — **it stopped occurring then too.** |
| **Outcome** | Out of time, they **shipped with the log statements in place as the fix.** |
| **Root cause** | **Never found.** |
| **Likely mechanism** | The added output changed execution timing, or shifted the layout of code and data enough to avoid a corruption. |

> **The lesson:** **never do this deliberately.** Any unrelated future change can undo the accidental
> fix, and the bug returns at a worse moment with nobody left who remembers the context. A bug that
> vanishes when you add output *is* valuable — it is strong evidence of a timing or memory-layout
> fault, pointing straight at strategy 9. **Treat it as a clue, never as a solution.**

---

## 15. One character

**Relates to:** strategy 24.

| | |
|---|---|
| **Symptom** | A library produced files that other software intermittently failed to recognize. |
| **Root cause** | One field name differed from the specification **by its capitalization.** |
| **Fix** | Trivial, once found. |

> **The lesson:** **investigation cost and fix cost are unrelated.** Don't conclude from a one-character
> fix that the investigation was wasted, or from a severe symptom that the fix must be large.

---

## 16. The fix was to delete something

**Relates to:** strategy 27.

| | |
|---|---|
| **Context** | A system processing input signals needed a threshold below which input is treated as absent, to compensate for imprecise hardware. |
| **Accumulated state** | Over years it had acquired **two such implementations, layered on top of each other**, each processing the signal in turn. |
| **Failed attempts** | A developer spent days trying to make the behavior correct. |
| **Root cause** | The two implementations conflicted. |
| **Fix** | **Remove one.** The bug resolved almost immediately afterward. |

> **The lesson:** days were spent trying to make a layer behave that **should not have existed.**
> When something resists correction, ask whether it should be there at all — sometimes the right
> change is subtraction.

---

## 17. A fix that had to be reverted

**Relates to:** strategy 24.

| | |
|---|---|
| **Symptom** | Precision errors appeared as objects moved far from the coordinate origin, because positions were stored in a type too narrow for the distances involved. |
| **Fix attempt** | **Rescale everything** by a constant factor — requiring changes to the code *and* to every asset. |
| **Consequence** | **Months later it all had to be reverted**, because the new scale conflicted with the defaults of the surrounding tools. |
| **Real fix** | Keep positions relative to a **moving reference point** instead. |

> **The lesson:** a fix can address the root cause and still be the **wrong fix.** This one was
> *complete* but not *minimal*, and it broke an implicit contract with every tool in the pipeline.
> **Ask what your fix assumes about everything around it** before committing to one this wide.

---

## 18. Revert first, understand later

**Relates to:** strategy 28.

| | |
|---|---|
| **Context** | A colleague added a feature to a shared tool that cleared a target directory, then built and distributed it. |
| **Symptom** | People noticed files going missing. |
| **Root cause** | When the tool wasn't in its expected location, it cleared **the user's documents directory** instead of the intended target. |
| **Response** | **Revert the change, rebuild, redistribute — and warn everyone immediately.** |
| **Outcome** | Some data was lost; the speed of the response prevented far worse. |

> **The lesson:** **no root cause analysis happened first, and that was correct.** When damage is
> ongoing, stopping it outranks understanding it. Note the two actions: revert *and* warn — the
> second matters as much as the first.

---

## 19. Solved once, then forgotten

**Relates to:** strategy 18.

| | |
|---|---|
| **Symptom** | After an update, a service ran normally and then stopped responding entirely. |
| **Stuck** | No idea why — **until a user reported which page triggered it.** |
| **Recognition** | At which point the team **remembered seeing this during development.** |
| **Root cause** | A circular reference between content entries sent the system into an unbounded loop whenever a particular item was viewed. |
| **Fix** | Run a specific maintenance command after each deployment. |
| **Prevention** | Documented the symptoms and the command in detail. It never recurred. |

> **The lesson:** the team had **already diagnosed this bug once and lost the knowledge entirely.**
> The second investigation cost real downtime and was only resolved by luck — a user who happened to
> notice the trigger. **Note the honest admission in their write-up: automating the fix would have
> been better than documenting it.**

---

## 20. Removing the feature was the right answer

**Relates to:** strategy 30.

| | |
|---|---|
| **Context** | Building certain objects was expensive and there were thousands of them, so the team cached them on disk to reload later. |
| **Symptom** | Loading the cache **sometimes crashed on startup.** |
| **Failed attempts** | Extended debugging produced no cause. |
| **Resolution** | **Disabled the cache entirely.** |
| **Why acceptable** | It was **purely an optimization** — nothing user-visible was lost. |

> **The lesson:** the decisive question was **not** "how hard is this bug?" but **"what does the user
> lose if this disappears?"** When the answer is "nothing visible," removal is a legitimate
> engineering decision rather than a defeat.

---

## 21. Half the output was correct

**Relates to:** strategy 4.

| | |
|---|---|
| **Symptom** | Audio that played correctly for a while, then became noise for the remainder. |
| **Assumption** | The developer passed a length parameter as a **byte count**. |
| **Root cause** | The interface expected a **count of elements**, not bytes. With each element occupying two bytes, the value was exactly double what it should have been — **so exactly half the data played correctly before the rest ran past valid content.** |
| **Note** | The documentation said so. The parameter's name made the wrong reading the natural one. |

> **The lesson:** **the shape of the symptom encoded the cause.** "Correct for exactly half, then
> garbage" is an off-by-a-factor-of-two unit error, and the ratio tells you which unit. Also:
> ambiguously named parameters are a permanent hazard — once you've been caught by one, **check it
> first every time you return to that interface.**

---

## 22. Minutes instead of hours

**Relates to:** strategy 5.

| | |
|---|---|
| **Context** | Adding a small third-party component to a project. |
| **Symptom** | A build failure reporting a type being defined twice. |
| **The trap** | It looked like it would require tracing declarations through many files to untangle. |
| **What worked** | Pasting the error message into a search engine. |
| **Root cause** | Two headers had to be included **in a specific order.** |
| **Fix** | One line. |

> **The lesson:** the deep investigation was available and would have worked — **it would just have
> cost hours.** For any widely used technology, a search costs thirty seconds. Do it before the deep
> dive, not after.

---

## Cross-cutting patterns

Read together, these cases repeatedly show:

1. **The symptom's system is frequently not the cause's system.** Networking → a modal dialog.
   Physics → an asset. A renderer → a data-processing step. A performance report → a build directive.
2. **The first theory is often wrong, and ruling it out is progress.** Cases 2, 7, 9.
3. **Crude fixes are evidence, not solutions.** Case 6 used two deliberately and shipped neither;
   case 14 shipped one and never understood the bug.
4. **"It worked recently" converts an unbounded search into a bounded one.** Case 5.
5. **The shape of bad data points at its cause.** Structured zeroes → truncation (12). Exactly half
   correct → a factor-of-two unit error (21). A factor of three → a cardinality confusion (6).
6. **Apparent randomness is usually an unrecognized pattern.** Case 8's "crashes everywhere" was one
   object in many places.
7. **Knowledge decays.** Case 19's team had already solved it once.
8. **Not every bug gets fixed, and that can be correct.** Case 20.
