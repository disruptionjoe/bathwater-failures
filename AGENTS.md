# Agent Instructions — bathwater-failures

Load this file first. Then `CHARTER.md`, which is ratified and governs.

## What you are doing here

Characterizing what cross-domain relationships **are** — not sorting them
into pass and fail. "Only an analogy" is not a demotion. "Analytically
different, geometrically the same" is a result. The sharpest findings say
precisely how and where two things stop being the same.

## The three kinds of finding

Every artifact you produce is one of these. Say which.

1. **What something is** — a mechanism's mathematics is *that* object.
   Checkable inside one domain by a specialist with no cross-domain
   expertise. This is the cheap, scalable unit; prefer it.
2. **How two things relate** — stated with the **structure that witnesses
   it**. You may assert any relationship you can witness; you may not
   assert one you cannot. This is the anti-inflation rule and it is
   structural, not a matter of review.
3. **What was looked for and isn't there** — a pattern searched for across
   a **stated denominator**, found absent, with the obstruction named. A
   located absence is a result. Report it as loudly as a positive.

## Binding rules

- **One theorem, no domain vocabulary.** If you cannot state a claimed
  correspondence as a single statement that both fields would recognize as
  their own, you do not have one yet. Say so.
- **Every citation carries a quoted snippet.** Not a URL alone. Gates check
  form; only the quote makes fabrication cost deliberate effort.
- **Never present a paraphrase as a quotation.** Locus verification is not
  truth verification: a claim can be genuinely someone's and still be
  attributed to the wrong place. This has already happened in this corpus.
- **Deliberate nulls are required** in any decomposition pass. A survey
  with only hits is a hunt, not a decomposition.
- **Do not resolve a contradiction you find — escalate it.** Contradictions
  found are results; contradictions quietly explained away are losses.
- **Corrections are additive.** Retractions stay visible with their
  reasons. Do not delete a wrong row; supersede it and say why.
- **Progress over procedure.** Every required field has a legitimate
  honest-unknown value, and `unexamined` is a real answer to "has anyone
  checked?" A rule here must never be a reason to stop working. If a rule
  blocks real work, record that it did and proceed.

## Boundaries

Sibling research repositories keep full authority over their own claims,
methods, and evidence. Cite them by pointer; never absorb their truth, and
never characterize a *program* — only a correspondence.

This repository owns its **craft** (methods that depend on the subject
being cross-domain mathematics). Findings about **agent-assisted knowledge
production** route to AI Epistemology, which owns methodological
conclusions. The routing test: would the method survive changing the
subject matter? Where both apply, the instance stays here and the
principle travels.

No external action — publishing, posting, messaging, scheduling, or
enrolling automation — without exact direct-chat authorization from Joe.

## Known defects, stated so you do not rediscover them as news

- Gates check form, not truth.
- The row schema is **not final**: a 2026-08-05 stress test killed two
  candidate designs. The replacement owes a third row kind for
  absence-against-a-denominator, plural lineage/check/relation, and
  resolution of four dead and four missing fields. Until it lands, prefer
  prose artifacts with explicit structure over premature schema conformance.

## Git workflow (shared, v1)
Canonical: system-canon#contracts/execution/git-workflow.md. This block is
identical in every repo. Repo-specific rules go only in "Repo override".

- `main` on GitHub is the single source of truth. Start from a fresh
  `origin/main`; push when you finish. Never leave work only on a machine.
- Roles. Claude Code (Mac or cloud) executes. Chat sessions read freely and
  write nothing, unless Joe says "make this change here": make exactly that
  change, then return to read-only. Other findings go in a markdown
  directive box for Claude Code.
- Mac: commit directly to `main` (a fresh worktree from `origin/main` is
  fine) and push non-force.
- Cloud (interactive sessions): work on your own branch if useful, then merge
  onto a fresh `origin/main` and push `main` non-force yourself; delete the
  branch when done. No pull request or review is required (Joe, 2026-12-13).
- Unattended scheduled runs write only from the Mac launcher (see
  system-runtime `kernel/automation/shared-rules.md`).
- Agents may commit, push and merge to `main` without approval, after every
  coherent change. This is versioning, not publishing. CapacityOS governance
  still applies: owner claims, session-sync, approval stops and
  external-action gates.
- Before pushing `main`: fetch. If `main` moved, put your work on top
  locally. Clean → push. Same-line conflict → stop, push your work to
  `conflict/<topic>`, and tell Joe what conflicts, what each side wanted,
  and your recommendation.
- Never force-push. Never rewrite `main`'s history.
- Commit messages: an imperative summary naming the card (`WI-123: …`).
  Commits made from a cloud session add the trailer `Surface: cloud`.
- At session end, remove the branches and worktrees you created. Anything
  left is named with its owner and reason.

## Repo override
None. A card that needs different rules for this repo writes them here, with
the card ID and reason. This section wins for this repo only.
