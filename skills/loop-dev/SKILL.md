---
name: loop-dev
description: Run the full autonomous dev loop to ship a request end-to-end — plan (via /loop-plan), branch, implement with commits along the way, verify to green, then ship. Handles both code deliverables (branch → implement → verify → PR) and document deliverables (draft → revise → commit). Accepts `lean` / `thorough` to select how hard the plan and revise loops work. Runs autonomously; halts only on something breaking or unresolvable. Use when the user says "/loop-dev", "build and ship this", or "take this request all the way out". Distinct from the built-in /loop interval runner.
argument-hint: "[request] [draft] [lean | thorough]"
---

Take a request from words to a shipped deliverable, autonomously. This is an **orchestrator**: plan with `/loop-plan`, then execute and release by delegating to the dedicated skills. Never re-implement a delegated skill's work — invoke it, read its output, move on.

`ARGUMENTS` is the request (any type), plus optional `draft` to pass through to PR creation and optional `lean` / `thorough` (see **Review profile**). If the request is empty, use the conversation's current one; if there is none, stop and ask.

Invoking `/loop-dev` authorizes the whole pipeline — planning, branching, committing, verifying, and shipping — and the subagents its planning, exploration, and document-critique steps define; a default that withholds subagents "unless the user asks" is satisfied by the invocation itself. Do **not** re-confirm each step. Do halt and surface whenever a step fails, is ambiguous, or wants to widen scope beyond the request.

**Never end a turn mid-pipeline.** You are done only once you have emitted an endpoint — a PR URL, a branch name, or a file path — or an explicit halt naming its reason: a gate that stayed red, an assumption the plan rested on turning out false, an error you can't recover from, or a decision only the user can make. A sub-skill returning green is a gate result, not an endpoint; if you are about to stop and can name neither, you are still mid-pipeline, so continue.

## Review profile

`lean` and `thorough` are **reserved directive tokens** setting how much this pipeline's convergence loops repeat — `/loop-plan`'s, the step 3 document loop, and `/loop-revise`'s (via `/ship-pr`). Because `ARGUMENTS` here is free prose, strip `lean` / `thorough` from either **end**, case-insensitively and **repeatedly**, until neither end is one — matching mid-sentence would mangle a request like "make the build lean". `draft` is stripped only from the **trailing** end, and only when what remains still reads as a complete request: `/loop-dev draft an RFC for X` is a document request, not a draft-PR directive. When the reading is genuinely ambiguous ("write the RFC draft"), keep the token in the request and say so in the step 5 report — a missed `draft` costs a non-draft PR, a mangled request costs the whole run.

Resolve it once — an explicit token wins; otherwise `lean` on Claude Opus 5 or newer, or on Claude Sonnet 5.5 or newer, `thorough` otherwise (including when the model can't be determined) — then forward it to `/loop-plan` and `/ship-pr` so every stage runs the same one. Each loop's own **Review profile** table (`/loop-plan`'s, `/loop-revise`'s) defines what each changes.

## Step 1 — Plan

Run `/loop-plan` on the request, forwarding the resolved review profile. Take its converged plan file, the deliverable type (code vs. document), the execution organization (single-context vs. workqueue vs. Waypoint crew), and any open concerns. If an open concern is genuinely blocking, halt and surface it; otherwise proceed.

## Step 2 — Branch

For a document deliverable whose location has **no git repo**, skip this step (there's nothing to branch); the draft/revise loop and file-path endpoint cover it. Otherwise:

Determine the base (`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`, falling back to `main`). If already on the default branch, create a feature branch off HEAD — name it per the repo's existing branch convention (check recent branches / `AGENTS.md`); never build on the default branch. If already on a suitable feature branch, stay on it.

## Step 3 — Implement (verify loop)

Execute the plan. If the plan chose a **workqueue**, orchestrate it via `/waypoint-workqueue` — split, dispatch, collect, merge. If the plan chose a **Waypoint crew**, orchestrate it via `/waypoint-crew` — stand up the role sessions, run the lifecycle phases, and honor its PRD / architecture / pre-ship checkpoint gates even though `/loop-dev` is otherwise autonomous. Otherwise implement in this context.

Commit **along the way** with `/make-commits` at each logical unit — don't accumulate one giant diff.

Then loop by deliverable type:

- **Code:** after each meaningful chunk, run `/verify-impl` (or the repo's own verify command). On failure, fix and re-verify. Repeat until green. Reaching step 4 with red checks is not allowed. **When the plan/spec calls for end-to-end verification — or the repo already gates on an e2e suite — pass the `e2e` directive to `/verify-impl`** so the gate exercises it.
- **Document:** revise against the plan's review bar — prefer a fresh-context subagent to critique the draft, then revise; where you can't delegate (no capability, or a standing instruction against it), critique inline against the draft re-read from disk and say so in the final report. Brief that critic with the plan's decision log. No test gate applies; the loop converges per the resolved profile, as `/loop-plan`'s **Review profile** table defines it. **Git-tracked by default** — commit drafts with `/make-commits` like any other work. If the document location has no git repo initialized, adapt: keep the draft/revise loop, skip the commit and branch steps, and report the file path as the endpoint.

Bound the fix→re-verify loop sensibly (a few rounds); if checks stay red for a reason you can't resolve, halt and surface the failure verbatim.

## Step 4 — Ship

Run `/ship-pr` (passing `draft` through when given, the `e2e` directive when the plan called for e2e, and the resolved review profile), and state in the invocation prose — not as `ARGUMENTS`, which takes directive tokens only — the branch, base, and last verify result you already established, so it doesn't re-derive them, and the plan path, whose decision log `/loop-revise` carries to its reviewers. It drives verify → commit → push → open PR → revise (self-review → address findings → final verify, via `/loop-revise`) — forwarding `e2e` and the profile down that chain.

**Adjust the final deliverable to fit the work** — this is the one judgment call the skill makes autonomously:

- **Code in a shared/remote repo** → let `/ship-pr` open (or update) the PR. Default.
- **Personal repo, doc deliverable, or no meaningful remote** → committing on the local branch may be the right endpoint; skip PR creation and report the branch instead.
- **Exploratory / not review-ready** → leave the commits on the branch (or the workspace as-is) and say so, rather than forcing a PR.
- **No git repo** (document location without git) → `/ship-pr` doesn't apply; the endpoint is the finished file(s). Report the path.

Pick the fitting endpoint from repo context; don't ask unless the choice is genuinely ambiguous.

## Step 5 — Final report

End with a compact summary: the plan path, the branch, what was implemented, the verify result, the endpoint (PR URL / local branch / workspace), and any preferred path you couldn't take, with the reason. **Surface any `Decisions for user` from the revise phase** — user decisions a finding would reverse, and plan decisions it reversed. **Surface `/verify-impl`'s e2e status** — ran (result) or not run (reason) — so a gap in end-to-end coverage is visible rather than assumed. If the pipeline halted early, report where, why, and the exact next action.

## Guardrails

- **Autonomous, halt on breakage.** No per-step confirmation; stop and surface any failure, unresolved ambiguity, or scope creep.
- **Delegate, don't re-implement.** `/loop-plan`, `/waypoint-workqueue`, `/waypoint-crew`, `/make-commits`, `/verify-impl`, `/ship-pr` (which itself delegates the revision phase to `/loop-revise`) are authoritative for their steps; name any you fell back from in the step 5 report.
- **Green before ship.** Code reaches `/ship-pr` only with passing checks.
- **Never build on the default branch.**
- **Right-size the endpoint.** PR vs. local branch vs. leave-as-is follows the work, not a fixed default.
- **Don't widen scope.** Stay within the planned request; surface temptations to refactor beyond it.
