# personal-harness

A personal SDLC harness for Claude Code: five skills that take a ticket from Linear to a
merged PR, six adversarial review subagents, three hooks, and a permission set tuned to
stop asking about things that are always fine.

## Why this exists

A model on its own generates text. A harness is what turns it into something that does
work: tools, context, a loop, limits, and — the part that matters most — **a source of
truth at every step that isn't the model's own opinion.** Tests that fail, a review that
finds a real bug, a hook that refuses a bad commit. Without those signals the agent
decides for itself that it's finished, and it is usually wrong.

This repo is that scaffolding, applied to the whole development cycle instead of just the
"write the code" step.

## The cycle

```
Linear issue ──▶ plan ──▶ implement ──▶ simplify ──▶ review ──▶ ship
```

| Phase | Skill | In | Out |
|---|---|---|---|
| Plan | `sdlc-plan` | Linear issue | `.harness/current-cycle/plan.md` |
| Implement | `sdlc-implement` | the plan | code + `notes.md` |
| Simplify | `sdlc-simplify` | the diff | clarity edits + Simplify section in `notes.md` |
| Review | `sdlc-review` | the diff | `review.md` |
| Ship | `sdlc-ship` | plan + diff | conventional commit + PR |

`sdlc` runs the whole thing and enforces the gates between phases. Each phase also works
standalone — `/sdlc-review` on any diff is useful on its own.

### Architecture stays with you

The harness proposes architecture decisions; it never makes them. Module boundaries,
data flow, the data model, new dependencies — `sdlc-plan` lays each one out as options
with a recommendation, and the cycle cannot move to implementation until you have chosen
and the choice is recorded in `plan.md`. `sdlc-implement` stops if the build needs a
decision you did not approve, and `sdlc-review` blocks any that slipped into the diff.

The reason: you have to hold the full picture of the system — the modules, how
information flows, what depends on what. Every decision made for you is a part of your
own system you no longer fully understand. Implementation details stay with the agent, so
this does not turn into asking about everything.

### State lives on disk, not in the conversation

Every phase reads its input from `.harness/current-cycle/` and writes its output back
there. Context gets compacted and sessions end; a plan that exists only in a transcript
evaporates, and a plan on disk is something the review phase can hold the diff against.
It's also what lets a `SessionStart` hook tell a brand-new session that there's work in
flight.

`.harness/` is gitignored. Finished cycles are archived to `.harness/cycles/<date>-<id>/`.

## Simplify before review

Between implementing and reviewing, `sdlc-simplify` runs Claude Code's `/simplify` over
the diff: a behavior-preserving clarity pass. Each edit is kept only if it makes the code
clearer without changing what it does — anything that alters behavior, adds an
abstraction, or is churn gets reverted — and verification runs again afterwards. The
reviewers then read the shape that will ship, not the first draft, so their findings land
on code that won't be rewritten underneath them.

## Adversarial review

Three subagents read the same diff from angles that don't overlap — correctness,
performance, security — and run in parallel. A fourth, `review-contracts`, joins when the
change touches an interface: it opens both sides at once — an API and its client, a route
and its links, a schema and its readers — to catch mismatches where each side is correct
alone and the pair is broken. A fifth, `review-codex`, hands the whole diff to OpenAI
Codex (`gpt-6.1-sol`) in a read-only sandbox: every other reviewer is Claude, and a
second model family brings different blind spots. It is skipped, visibly, when `codex`
is not installed. They're read-only by construction, so no reviewer can "fix" the code
out from under the others.

Alongside them, `review-concepts` audits parsimony rather than correctness: it ledgers the
concepts the change adds, extends, and removes — types, fields, routes, config keys,
helpers that duplicate something that exists — and marks each addition KEEP, MERGE,
DERIVE, or DELETE against the plan. It is advisory and never blocks shipping, but every
finding gets a disposition, and anything applied is re-reviewed like any other fix. It
runs again over any fix that adds a concept of its own.

The same question is asked earlier, where it is cheaper: `sdlc-plan` lists every new
concept the change will add and challenges each one before approval, and the auditor
looks hardest at concepts the diff added that the plan never named.

A reviewer that fails is retried once. If it fails again, the review names the missing
angle at the top and shipping waits until it is rerun or waived — "no security findings"
and "the security reviewer crashed" must never look the same.

Every finding then goes through a verification pass before it reaches you: does the line
say what the finding claims, is the path reachable, is it already tested, was it already
broken before this diff. Adversarial prompts produce confident nonsense, and a review
that's half false positives gets skimmed once and ignored forever. Findings must carry a
concrete failure scenario — inputs → wrong behavior — because that's the field that makes
verification possible at all.

## Hooks

| Hook | Event | What it does |
|---|---|---|
| `post-edit-format.sh` | `PostToolUse` on `Edit\|Write` | Formats the edited file using the **project's own** toolchain. Silent no-op if the project has none. |
| `guard-commit.sh` | `PreToolUse` on `Bash`, filtered to `git commit` | **Blocks** secrets, `.env`/key files, and commits to `main`. **Warns** about `console.log`, `debugger`, `.only(`. |
| `session-start-cycle.sh` | `SessionStart` | Announces an in-flight cycle so a new session resumes instead of re-planning. |

The severity split in `guard-commit` is deliberate: a leaked secret is expensive to undo,
so it blocks; a stray `console.log` is not, so it warns. Blocking on small things trains
you to route around the hook, and a hook you route around protects nothing.

The initial commit of a repository is exempt from the `main` block — there is no other
branch to move to yet. So is a command that creates its own branch before committing
(`git checkout -b fix/x && git commit ...`): a PreToolUse hook runs before the command, so
the branch on disk is the one it starts from, not the one it commits on, and refusing that
was pure friction.

**On the `if` filter.** Measured behavior: `if: "Bash(git commit *)"` over-fires on long
compound commands — a multi-line script containing a heredoc and no git invocation at all
was matched and blocked. So `guard-commit.sh` re-parses `tool_input.command` itself and
exits immediately unless the command really is a `git commit`. The `if` field is treated
as a cheap pre-filter, not as the check. Verified against 11 cases, including
`git commit-tree` (correctly ignored) and `git -c user.name=x commit` (correctly caught).

The general lesson, and the reason it's written up here: **a guard that occasionally
refuses unrelated work gets switched off**, and then it protects nothing. False positives
are not a cosmetic problem in a harness — they are the failure mode.

**Known limitation:** the guard inspects the repository at the **session's** working
directory, not the one the command targets, so `git -C ../other-repo commit` is checked
against the wrong repo. In normal use they're the same directory.

The `console.log` warning also matches documentation that *mentions* `console.log` — this
README triggers it. It's a warning rather than a block, so the noise is survivable.

## Install

```bash
./install.sh      # symlinks skills + agents into ~/.claude, merges settings (backs up first)
./setup-mcp.sh    # registers the Linear MCP server at user scope
gh auth login     # GitHub goes through the CLI, not through MCP
```

Then run `/mcp` in a session to complete Linear's browser OAuth. Registering a server
is not the same as being signed in to it.

**GitHub is deliberately not an MCP server here.** Its endpoint rejects Claude Code's
OAuth flow (`does not support dynamic client registration`) and wants a hand-made PAT in
a header. The `gh` CLI covers everything the harness asks of GitHub — PR create, view,
diff, checks — with no credential sitting in a config file and a fraction of the context
cost of the MCP server's tool definitions.

Skills and agents are symlinked, so edits in this repo take effect in the next session
with no reinstall. A **new** skill or agent needs `./install.sh` again to create its link.
A running session picks new agents up with a delay — in testing, an agent was reported
as not found right after its link was created and became available a few minutes later —
so if that happens, wait and retry before assuming the install failed.

Settings are **merged**: permission rules are unioned, and this harness's hooks are
replaced by command path so reinstalling never duplicates them or disturbs anything else
in your `settings.json`.

## Permissions

The allow-list pre-approves things that are always fine — read-only git, test and lint
runners, read-only `gh`, and read-only Linear MCP tools. Writes to external systems still
prompt, because "stop asking me" and "post to my team's tracker without asking" are
different requests.

Three syntax rules that cost real debugging time if you get them wrong:

- Path rules are only consulted for `Read()` and `Edit()`. A `Write(docs/**)` rule is
  accepted and then **never used** — write `Edit(docs/**)` instead.
- In *user* settings, `/path` anchors to `~/.claude`, not to your project. Use a bare
  filename (`Read(.env)`, gitignore semantics, matches at any depth), `~/`, or `//`.
- Allow rules for MCP tools need a literal `mcp__<server>__` prefix before any glob.
  `mcp__*` in an allow list is skipped with a warning.

Optional, not enabled by default: setting `permissions.defaultMode` to `acceptEdits` stops
the per-edit prompts entirely. It's a real change in posture, so turn it on deliberately
rather than inheriting it from this repo.

## Layout

```
skills/     five SDLC phase skills + the sdlc orchestrator
agents/     six read-only reviewers (five adversarial + a concept auditor)
hooks/      three shell hooks
settings/   settings.template.json, merged by install.sh
```
