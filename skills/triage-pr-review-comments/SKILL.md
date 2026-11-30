---
name: triage-pr-review-comments
description: Triage unresolved review comments across a PR or a whole stack. Defaults to review-bot comments only (checking in only if a PR or stack has nothing but human comments), fetches unresolved threads and each bot's latest review summary for every PR, analyzes them in parallel, fixes valid issues on the correct branch, replies to bot false positives, drafts replies to human reviewers for approval before posting, and submits. Use when the user asks to review, triage, or address bot and/or human reviewer comments on a PR or stack.
---

# Triage PR Review Comments

Systematically process every unresolved review comment on a PR (or across a stack): analyze each one, fix real issues, dismiss review-bot false positives, draft replies to human reviewers for approval, and submit. **Fixing code, replying to reviewers, and resolving threads are outward-facing — human replies are always drafted and approved before posting (see Step 4).**

## Prerequisites

- `gh` CLI authenticated with access to the repo.
- If the repo uses Graphite for stacks, `gt` configured (directly or via this agent's Graphite integration).
- The GraphQL queries and reply/resolve snippets are in [`references/github-graphql.md`](references/github-graphql.md).

## Inputs

No arguments required.

- **Default:** run from a branch in the stack. Enumerate the stack — `gt log short --stack` in a Graphite repo (the `--stack` keeps it to this stack's branches, not every branch you have), otherwise ask the user or treat it as the single current PR — then resolve each branch to its PR with `gh pr view <branch> --json number,title,headRefName,url`.
- **Explicit list:** if the user pastes PRs, use those and resolve each to its branch with `gh pr view <n> --json number,title,headRefName`.

Either way you end with each PR's number, title, head branch, and bottom-to-top order. Step 4 checks out branches by name.

## Workflow

### Step 0 — Scope

**Default to bot-only** — unresolved review-bot comments (Cursor Bugbot, CodeRabbit, etc.). Don't ask up front; just proceed on bot comments unless the user already asked to include human reviewers. Deferring human comments is safe: they're never auto-dismissed or auto-resolved anyway.

Check in **after fetching** (Step 1), not before, in these cases:

- A PR or the stack has **only human comments** and nothing for bot-only to act on — surface that and ask whether to triage the human comments too, so a bot-only run doesn't silently do nothing.
- The user explicitly asked to include human comments — then handle both from the start (Steps 3–4).

Also confirm: **re-trigger the review bot after submitting?** Many bots review automatically only on first publish and do **not** re-review on later pushes — those must be re-triggered manually (e.g. commenting the bot's trigger phrase). Default to yes when the run will push code fixes or answer blocking summary findings (Step 1) — a summary can't be resolved, so only a fresh review clears its verdict; skip it for a run that only replies on threads. Record the answer for Step 5.

### Step 1 — Fetch comments for all PRs (parallel)

For each PR, fetch review threads with the GraphQL query in the reference. Keep only unresolved threads (`isResolved: false`) and split by the first comment's author:

- **Bot threads** — first comment authored by the review bot. Extract thread `id`, `body`, `path`, `line`, severity.
- **Human threads** (only if in scope) — any other first author. Extract `body`, `path`, `line`, `author.login`. Treat other automated authors (`github-actions`, `vercel`, …) as low priority; use judgment on whether they warrant a response.

**Also fetch review summaries** with the second query in the reference. Inline threads aren't the whole picture: a bot's top-level review (or summary comment) can raise findings that have no inline thread, and can withhold approval over them. A PR with zero open threads can still be blocked.

- **Read each bot's latest summary** and pull out every finding it raises that needs a response — whatever its layout. Each becomes a **summary finding**, linked to the review. Also note whether the bot is withholding approval over them (its review state, or what the summary itself says).
- **Older reviews** — if the summary predates the latest push, some findings may already be fixed; Step 3 checks each against the current code.
- **Don't repeat yourself** — skip a summary you already answered on an earlier run, unless the bot has reviewed again since. A finding that repeats an inline thread is handled through that thread.
- **Human review bodies** (only if humans are in scope) — points a human raised only in their review body are triaged like human comments.

Skip PRs with zero relevant unresolved comments **and** no summary findings.

### Step 2 — Confirm order

Process fixes bottom-to-top so a stack restacks cleanly. For a single PR this is trivial.

### Step 3 — Analyze all comments (parallel)

Analyze one PR's comments per worker (in parallel if this agent supports subagents; otherwise sequentially). Each reads the flagged source and traces every claim through the actual code — imports, call sites, endpoints — before judging.

**Bot comments** → a verdict: **VALID BUG**, **FALSE POSITIVE**, or **LOW-PRIORITY CLEANUP**. Review bots hallucinate bugs when run with limited context, so verify against the real code rather than trusting the claim. For valid bugs, include a concise fix.

**Summary findings** → the same verdicts as bot comments, or **ALREADY ADDRESSED** (fixed since the review, or answered in a thread).

**Human comments** → don't force a bug verdict; a reviewer may be asking, requesting, nitpicking, suggesting, or just remarking. For each:

- **Category:** `blocking-change` / `nit` / `question` / `suggestion` / `discussion` / `no-action`
- **Assessment:** whether the point is correct and what the code should do about it
- **Recommended action:** `fix` / `reply` / `fix-and-reply` / `flag` (subjective or architectural — needs the user)
- **Draft reply** (everything except `no-action`): concise and collaborative; if pushing back, explain and cite specific code; if it's a judgment call, say so and defer to the user.

### Step 4 — Process results bottom-up

**Bot comments (automatic):**

- False positives / low-priority cleanups → reply on the thread (reply snippet in the reference), 2–3 sentences citing the code that disproves the claim. Then resolve the thread (it posts immediately).
- Valid bugs → fix on the correct branch (see "Apply a fix"). **Resolve these threads only after the fix is actually pushed** (Step 5) — resolving on a local-only fix risks a submit failure leaving the thread resolved but the fix unpushed.

Only resolve bot threads. Never auto-resolve human threads.

**Summary findings (automatic, one comment per PR):** valid bugs are fixed like any other (see "Apply a fix"). A summary has no thread to reply on or resolve, so answer all of a PR's summary findings in **one** top-level PR comment (reference snippet), posted when its outcomes are live — right away if nothing needs pushing, otherwise after the push in Step 5. Link the review it answers and say briefly what happened to each finding (fixed, why it's a false positive, or where it was already addressed).

Human review-body points go through the human draft-and-approve flow below; an approved reply is posted as a top-level PR comment.

**Human comments (draft, then confirm before posting):** Group the comments into clusters, give each one a short ID, then present every comment as its own inline block — **not** a table (a table cell can't hold a readable diff). Give enough context to follow each thread without opening GitHub.

**Clusters and numbering** — so the user can direct many comments at once by ID:

- **Cluster by theme when relevant.** When two or more comments share a theme — the same concern (naming, error handling, test coverage), the same fix pattern, or the same reviewer question asked in several places — group them into a cluster with a short theme label. Don't force it: a comment with no natural partner goes in a final **Other** cluster, and with only one or two comments in total, skip the theme labels and use a single cluster.
- **Number every comment.** Letter clusters `A`, `B`, `C`…; number comments within a cluster `A1`, `A2`, `B1`…. Keep the IDs stable for the rest of the session — if you re-present after feedback, don't renumber.
- **Lead with an index.** Before the blocks, list each cluster as `**A — <theme>** (<n> comments): <one-line shared recommendation>`, followed by one line per comment: `A1 · PR #<n> · <path>:<line> · <category> (<author>) — <gist>`. The user should be able to direct the whole batch from the index alone.
- **Order** clusters by the lowest stack position among their comments; within a cluster, order comments bottom-to-top by stack position.

Each block has four parts:

1. **Header** — `<ID> · PR #<n> (<branch>) · <path>:<line> · <category> (<author>)`, where category is `blocking-change` / `nit` / `question` / `suggestion` / `discussion`. Put a `### <ID letter> — <theme>` heading before each cluster's first block.
2. **Inline diff** — a `diff` fenced block anchored on `path:line`, with a few lines of context. Include `+` lines only when the proposed step involves a code fix; for a `reply`-only or `flag` step, show just the flagged lines. If the thread is on an outdated line, quote the outdated code.
3. **Original comment** — the reviewer's comment verbatim, plus any prior back-and-forth on the thread.
4. **Proposed next step** — `fix` / `reply` / `fix-and-reply` / `flag`, with the draft reply and/or a one-line fix summary.

Example:

**A — Money rounding** (2 comments): round to cents at each return site.
- A1 · PR #123 · `backend/src/pay.ts:42` · nit (alice) — total can return fractional cents
- A2 · PR #124 · `backend/src/refund.ts:18` · nit (alice) — same issue in refund total

**B — Other** (1 comment)
- B1 · PR #124 · `backend/src/refund.ts:3` · question (bob) — why a new module instead of extending pay.ts?

### A — Money rounding

**A1** · **PR #123** (`ab/eco-1234`) · `backend/src/pay.ts:42` · nit (alice)

```diff
   const total = items.reduce((a, i) => a + i.cost, 0)
-  return total
+  return Math.round(total * 100) / 100
```

**Original comment:** "This can return floating-point cents — round it."

**Proposed next step:** `fix-and-reply` — round to cents as above; reply "Good catch, rounding to cents."

*(A2 and B1 follow as their own blocks.)*

Wait for approval. The user directs by ID: a cluster ID (`A: approve`) applies to every comment in it, an item ID (`A2: skip`, `B1: reply "…"`) overrides its cluster, and anything unmentioned is approved only if they say so (e.g. "rest approved"). If a direction is ambiguous, ask about just those IDs. Then execute only approved items: apply approved fixes, post approved replies (post the user's edit if they changed a draft), skip rejected ones, and leave threads they'll handle themselves untouched. Fixes still apply bottom-to-top by stack position, regardless of cluster order.

**Apply a fix:**

1. Checkout the PR's branch: `git checkout <branch>` (or `gt checkout <branch>` in a Graphite repo).
2. Read the file and apply the fix; stage with `git add <files>`.
3. Amend/commit on that branch: Graphite → `gt modify -m "<original message>"` (restacks upstack automatically); plain git → `git commit --amend` (or a new commit) as appropriate. Let hooks run.

### Step 5 — Submit

After all fixes are applied and confirmed: push the branch(es). Graphite → `gt submit --stack --no-interactive`; plain git → `git push` per branch. Only after the push succeeds, resolve the bot threads whose valid-bug fixes just landed and post each PR's pending summary-answer comment. If the push fails, leave the threads unresolved and the summary comments unposted so a re-run reprocesses them.

**Re-trigger the bot** (if opted in at Step 0): once the push succeeds, comment the bot's trigger phrase on each PR. Findings trickle in over minutes; to triage the new wave in the same session, wait for them to land, then re-run from Step 1. Otherwise tell the user the wave is running and they can re-invoke this skill when it finishes.

### Step 6 — Report

A PR is **clean** only when it has no unresolved in-scope threads **and** no bot summary still blocking it. Answering a summary doesn't unblock it — the bot's next review does. So a PR whose summary findings you answered but whose bot hasn't re-reviewed is **awaiting re-review**, not clean.

Present a summary (omit empty sections):

- **Valid bugs fixed** — PR · bug · severity · source (thread / summary) · fix
- **Bot false positives dismissed** — PR · bug · source · why invalid
- **Summary findings answered** — PR · bot · finding · outcome · link to the answer comment
- **Human comments addressed** — ID · PR · comment (author) · category · resolution (fixed / replied / flagged for you)
- **PR status** — each PR as clean, awaiting re-review (bot re-triggered or not), or still blocked (and by what)

## Key patterns

- **Stacked-PR false positives:** code introduced in PR N and consumed in PR N+k is not dead code. Check upstack branches before flagging "unused" exports/hooks.
- **Mutation timing:** fire-and-forget mutations mean any toast/navigation that follows synchronously is premature — use success/error callbacks or await.
- **Shallow-copy pitfalls:** spreading an array copies references, not the objects inside; deep-copy one level when mutating cached objects.
- **Field-name mismatches:** clients and backends sometimes use different field shapes for the same data — verify the receiving endpoint's expected type before "fixing" a mismatch the reviewer flagged.
