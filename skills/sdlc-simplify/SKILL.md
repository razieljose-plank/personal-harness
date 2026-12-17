---
name: sdlc-simplify
description: Run a behavior-preserving clarity pass over code that was just implemented, before it goes to review — keep the edits that make the diff simpler, revert the ones that change behavior, over-abstract, or churn. Use after `sdlc-implement` finishes, or when the user says "simplify this", "clean this up before review", "tighten the diff", or resumes a cycle whose notes have no Simplify section yet.
---

# Simplify

A code-level edit over the diff you just wrote, run before anyone reviews it. A first
draft carries the shape of how it was discovered — a helper that turned out to be used
once, a branch that a later step made unreachable, a comment that narrates the edit.
Cleaning that up now means the reviewers, and later the human, read the shape you will
actually ship, and findings land on code that will not be rewritten underneath them.

This is a clarity pass, not a redesign. It never changes what the code does.

## 1. Check the state

Read `.harness/current-cycle/plan.md` and `notes.md`. The implement gate must already
hold: the change is complete and its verification passes. Simplifying a half-built change
just reshuffles code that is about to move again.

Get the diff — `git diff <base>...HEAD` plus any uncommitted work. If it is empty, stop
and say so.

## 2. Set a checkpoint

Stage the implementation (`git add` the files the change touches — never scratch files or
secrets). The simplify edits then show up as the unstaged diff on their own, which is what
makes the next step possible: you can see exactly what the pass changed, and restore a
file with `git restore <file>` when its edits do not survive.

## 3. Run the pass

Invoke the `/simplify` skill over the change. Tell it to:

- preserve behavior and every public contract — exported signatures, API shapes, stored
  formats, config keys;
- rewrite or drop comments that cite tickets or PRs or narrate the edit ("added for X",
  "now handles Y") — a comment explains the code as it stands;
- stay inside the files this change touches.

If `/simplify` is not available, do the same pass by hand.

## 4. Disposition every edit — converge toward simple

Read the unstaged diff and judge each edit. Keep it when it makes the code clearer and
behaves identically. Revert it when it:

- changes behavior, including error handling, ordering, or what gets logged;
- adds an abstraction — a new helper, type, or layer — that the code did not need;
- is churn: a rename or reshuffle that reads no better, only differently;
- reaches outside the change, or into a decision the plan recorded.

Accepting every rewrite is not the goal; neither is rejecting them by default. Each edit
has to earn its place the same way the original code did.

## 5. Verify again

Run the plan's verification after the kept edits — the full suite where there is one,
the same checks recorded in `notes.md` where there is not. A clarity pass that breaks a
test was not behavior-preserving; revert the edit that did it rather than fixing forward.

## 6. Record it

Add a section to `notes.md`:

```markdown
## Simplify
- Kept: inlined `buildRetryOptions` (one caller) — `webhook.ts`
- Kept: dropped two comments that narrated the edit
- Reverted: early return in `deliver()` — skipped the metrics call on the empty path
- Verification: suite green after the pass
```

If the pass found nothing worth changing, write that — "ran, no edits kept" is a
different state from "never ran". The PR body says a simplify pass ran, and this section
is where it reads from.
