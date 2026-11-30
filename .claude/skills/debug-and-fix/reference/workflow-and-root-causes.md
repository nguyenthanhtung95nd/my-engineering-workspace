# The Workflow, Root Causes, and Process


## What counts as a bug

It is tempting to reach for the formal ISO definition, but it does not cover every kind
of bug (is "a feature not feeling entirely right" a fault?). Use this working definition
instead:

> **Anything that's not behaving as intended is a bug.**

Bugs manifest as crashes, slowness, broken features, visual glitches, audio problems, data
leaks, and more. Even a technically perfect implementation can carry bugs that reduce the
program's fidelity and usefulness.

**Root cause** is defined as: *the factor that, if eliminated, would prevent the bug from
occurring.*

## Why fixing bugs matters

- **Quality matters.** Bugs make a program look cheap or low-effort and don't instill trust.
- **Bugs slow down development.** A bug in an internal tool hinders the whole team even if
  users never see it.
- **Bugs can spread** through reuse and copy-paste, across projects.
- **Aging bugs increase complexity.** The more recently a bug was added, the easier it is to
  fix — whoever wrote the code is likely still around and remembers it. Other code starts depending on the
  buggy code over time.
- **Bugs can expose private data**, costing user trust and possibly incurring fines.
- **High usage magnifies bugs.** A 1% reproduction rate across 100,000 concurrent users means
  1,000 people hit it every day.

## The four steps

### Step 1 — Reproduce

The one step you can't skip. If you can reproduce it, continue. If you can't, keep trying and
vary your actions until you succeed — "otherwise, fixing the bug correctly will be more luck
than anything else."

A reported bug is most likely real. If it's difficult to reproduce, chances are you're
overlooking an important factor. If you truly can't reproduce it, send it back to the QA team
or original reporter, who will verify that it doesn't exist anymore (or never did).

Some bugs can't be reproduced in investigation and debugging environments. Those cases require
separating reproduction in a *test* environment from investigation and fixing in the
*development* environment — but you still need to be able to reproduce the bug somewhere, so
you can confirm the fix works.

### Step 2 — Probe

Probe the program for a related **entry point**: anything connecting the bug's symptoms to the
program's sources. Multiple layers of indirection can obscure this connection, but you must
identify it, because those sources are the only places you can fix the bug.

> "Finding the entry point is like finding the end of a tangled thread, probing electronics for
> faulty components, or surveying a piece of land for natural resources. It's all about covering
> a large amount of ground in a relatively short time to find a spot where you can start digging
> deeper."

Most bugs stem from source code in practice, but they may also live in other building parts:
an incomplete or incorrectly installed asset, faulty configuration, or documentation. Keep an
open mind and look for an entry point in **all** the program's sources.

Note also that apparent mistakes may be intentional — "like a computer flagging a logo as
erroneous when it's simply a variation for a different use."

### Step 3 — Examine

Examine the entry point closely and follow leads to the root cause, which can also be hidden
behind several layers.

Because the root cause can be in any of the program's sources, you may traverse several
connections across different kinds of building parts. For example: you identify a
source-code function during probing; you *could* change it so the symptoms disappear, but
digging deeper reveals the real cause is data from a broken asset.

Connections are mostly **function calls and data dependencies**. If you end up somewhere
unrelated, backtrack to the correct path and take another direction.

Probing and examining are "often done in short iterations." It's common for bugs to span
multiple components, so you may chase one through the assets, the code, the configuration,
and so on.

**How do you know you've reached the root cause?** See the root-cause gate in `SKILL.md`.

### Step 4 — Fix

Sometimes straightforward — a typo or a small, localized change. A more extensive fix requires
changes in several places and takes time, because a whole system may have been implemented
with the wrong central underlying assumption (for example, a system that now needs to
be multithread-safe but wasn't designed for it; a switch from ASCII to UTF-8 that touches every
place dealing with text).

Be flexible about fix quality. You can invest the work to understand the bug's entire context
perfectly, or implement a hacky workaround that unblocks people while you keep searching. The
level of urgency determines the right approach.

> "Once you've implemented a fix, you must verify it by returning to the workflow's first step
> and trying to reproduce the bug again."

If you reach a point where you simply can't fix a bug — you don't understand its context or
lack the skills without months or years of training — identify the person who would ideally
work on it and pass it on.

## Common root causes

A non-exhaustive list, offered as a starting point for building expertise.

### Bad data
Data that causes misbehavior or incorrect results. Either information that doesn't make sense
in context (wrong coordinates placing a button off-screen) or data corrupted somewhere — on
disk, in your program, or by another RAM process — which probably contains more or less random
elements.

### Bad references
A special case of bad data, called out separately because it is pervasive wherever code holds
a reference, handle, or address to something it does not own outright — and dominant in
environments with manual memory management. A reference goes bad when:

- It was never assigned a target, or was assigned the wrong one.
- It wasn't updated after the thing it refers to moved.
- It is still used after the thing it refers to was released or closed.
- Arithmetic or derivation of the reference went wrong.

Plus the null case — a reference deliberately set to "nothing" to signal invalidity, which is
why every access needs a check.

### Bad logic
A feature behaves incorrectly without crashing: a progress bar showing completion early, a
button opening the wrong dialog, a calculator giving incorrect results.

### Edge cases
An extreme (maximum or minimum) operating parameter or boundary condition where typical
assumptions no longer hold. Common because it's easy to think only about core logic. The
classic example is an off-by-one error when iterating a collection — "rarely evident because
the result is almost correct." Also: daylight-savings and time-zone changes, and a program
killed without a clean shutdown.

### Floating-point inaccuracies
Problems with very small or very large numbers when accuracy matters — jittering positions or
movements, or an element that can never be positioned exactly. Most environments offer at least
a narrower and a wider floating-point type. **Moving to the wider one is a quick, cheap test
that buys precision headroom — and sometimes fixes the bug outright**, which also confirms the
diagnosis.

### Stale code or assets
The program isn't running what you think it's running. Causes include: the program hasn't
incorporated your code changes (building one configuration, running another); assets aren't
being processed properly; you're changing the wrong file; the deployment step puts output in
the wrong location; a source or target file is read-only or in use; you're on the wrong
version control branch or haven't merged.

> **The guard:** make a very obvious change and build the program as a test before continuing.

Relatedly: push updates out regularly, so users aren't exposed to bugs you've already fixed.

### Wrong timing or order
Dependencies that aren't obvious, obfuscated by layers of indirection. The order may be wrong
(step two before step one), or timing may cause the program to miss events, not let the user
react, or leave insufficient time between steps for results to be ready. Two steps may run
simultaneously. These become far harder to detect when the order or timing varies — the bug
then appears random. They occur in single-threaded programs but are more likely and more
severe in multithreaded software.

### Unclear or bad requirements
Nothing is wrong with the program or its sources. The code and assets fulfil all the initial
requirements and may have been properly tested. The problem is that the requirements are
wrong or were stated ambiguously. Addressing this means clarifying requirements, which may
involve more people than those working on the program directly.

### User experience issues
Everything is technically correct from design down to implementation, but users aren't pleased
with the feel of the program or how a feature fits in. (Game developers may remove perfectly
implemented features that just aren't fun.) QA testers will report UX problems as bugs, and
you need to fix them the same way.

## What makes a great bug report

Ask reporters for these categories of data. Streamline the process and ask only for essential
facts — more information improves the chances of a fix, but also raises the barrier to
reporting at all. Separate what you absolutely need as mandatory and mark the rest optional.

| Field | What it should contain |
|---|---|
| **Symptoms** | An **objective** description of what was observed, *without* theories about why. Hypotheses here bias the investigator. |
| **Expected behavior** | How the reporter expected it to work — catches intended-but-surprising functionality mistaken for a bug. |
| **Reproduction steps** | A concise, enumerated list from program launch through to the bug and its effects. |
| **Reproduction frequency** | Attempts vs. successes (or a percentage); alternatively *always / frequently / rarely / only once*. |
| **Severity** | A subjective assessment of disruptiveness, for prioritization. |
| **Platform** | Platform details and anything else relevant about the situation. Repro steps are usually valid only for the environment where the bug was observed. |
| **Build details** | Version number, ideally the exact commit, the configuration used (debug, release), and whether custom changes were applied. |
| **Previously attempted workarounds** | What's already been tried — rules out causes or points toward others. |
| **History of previous investigations** | A reference to the older report if the same or a similar bug was filed before. Reopening the old report beats starting a new one when they're identical. |
| **Additional data** | Video, screenshots, crash dumps, input files, saved state. |
| **Contact information** | So you can ask follow-up questions. |

Starting questions when you pick up a report:

- Does the bug really exist?
- Is the bug's behavior intentional (meaning it isn't really a bug)?
- How exactly does the bug manifest?
- What steps or conditions are required to reproduce it?
- How frequently does it occur?

> **Watch for intentional "bugs."** Some programs simulate faults on purpose — one game simulated graphical
> corruption and another that mimicked Windows's blue screen of death. If your program
> simulates behavior that could be mistaken for a bug, communicate that to outside testers —
> especially platform holders or storefronts, where a failure can mean increased costs or a
> delayed release.

## Handling bugs as a team

- A dedicated QA team tests as the program is built and identifies issues early — including
  usability, accessibility, and specification fulfilment, not just conventional bugs.
- **All bug reports go through a bug reporting tool**, and most communication about bugs
  happens there, so communication and the bug live in the same place.
- A great tester records exactly what they were doing so they can retrace their steps, and
  reduces the steps to the bare minimum.
- **A bug must be assigned to exactly one person.** Otherwise it either gets buried because
  nobody feels responsible, or multiple people duplicate each other's work.
- Routing varies: to a project manager for prioritization, to a lead developer for input and
  theories, or directly to the relevant developer on a small team.
- When done, the developer marks the bug resolved and assigns it back to the original
  reporter. **"It's imperative that the person responsible for debugging never single-handedly
  closes the bug. It needs to go back to a neutral party to verify the fix."**
- Possible outcomes: *fixed* (tester verifies), *unable to reproduce* (QA determines whether
  they can reproduce it and updates the steps), or *won't fix* (decided with all relevant
  stakeholders; no further testing required).
- If the same or a very similar bug comes up later, **reopen the original report** so the new
  investigator has the relevant history.

## Managing expectations

Working on bugs involves stress and pressure, and estimating resolution time is notoriously
difficult. Under-promise and over-deliver. Manage your own expectations too — work
systematically, take your time, and make sure you have an environment where you can focus,
"since debugging has a very high cognitive load. If you feel stuck, it may be time to call it
a day and continue after a good night's sleep."
