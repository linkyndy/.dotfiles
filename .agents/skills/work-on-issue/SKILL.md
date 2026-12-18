---
name: work-on-issue
description: Use when implementing features, fixing bugs, or changing code through a collaborative OpenSpec workflow. Not for questions or read-only investigation.
---

# Work on issue

Coordinate the conversation in this chat. Use OpenSpec's installed skills for
their procedures and delegate focused work to the roles below. Use the selected
workspace and inherit the chat's model settings.

## Prepare

Read the request and applicable repository instructions. Check that `openspec`
and the required skills are available. Record the starting workspace changes so
specialists can distinguish this task from unrelated edits.

Resolve the planning root with `openspec list --json`. Preserve an existing
OpenSpec setup, including its schema and store selection. An unresolved declared
store is a setup error, not permission to initialize a replacement.

For a genuinely uninitialized Git repository, run
`openspec init --tools none --no-animation` at the repository root. Keep its
OpenSpec files untracked unless the user explicitly asks to commit them. Outside
a Git repository, ask where to work.

## Linear issues

Only perform issue intake when the user delegates a specific Linear issue;
discussing an issue or seeing an example identifier is not delegation.

- Fetch the issue, including its identifier, title, team, status, and
  `gitBranchName`. Retain this metadata with the change and in specialist briefs.
- At task intake, move the issue to its team's `In Progress` status and rename
  this Codex chat to `<identifier> <title>` using the app's title tool. Planning
  counts as starting work. If a needed connector, title tool, or status is
  unavailable, report the limitation and ask how to proceed.
- After implementation approval, create or switch to the exact suggested branch
  in the selected workspace. Reuse it if already selected. Ask if existing work
  or another worktree prevents switching; do not move changes, rename branches,
  or create another worktree to force it.
- When the user later approves PR creation, use `<identifier> <title>` as its
  title. Issue intake and implementation approval do not authorize publication.

## Clarify and plan

Use `openspec-explore` for the main conversation. Assign read-only investigation
to a planner using [planner.md](references/planner.md). Discuss meaningful
behavior and implementation choices with the user, even for a detailed issue.
Ask as many grounded questions as needed, without repeating facts available in
the repository. Distinguish confirmed decisions, proposals, and delegated choices.

Keep exploration read-only. Once the approach is clear, finish exploration and
give the planner a separate `openspec-propose` assignment to capture it. For an
existing change, use `openspec-update-change` instead. Planning artifacts are
authorized by this personal workflow; product edits are not.

Present a short recap of scope, behavior, implementation decisions, and
verification. Keep detailed artifacts in the background. Ask for approval to
apply the named change and stop for the user's reply. If they request revisions,
revise the plan and recap. Ready artifacts or clarification answers are not
implementation approval.

## Implement, review, and return

After approval, assign one implementer using
[implementer.md](references/implementer.md), then a fresh reviewer using
[reviewer.md](references/reviewer.md). Include the change name and root, artifact
paths, approval, applicable instructions, issue metadata, and starting workspace
state. Pass the implementation report and verification evidence to the reviewer.

Specialists return questions and confirmation requests to you. Resolve them
against existing answers and approvals, or ask the user. Preserve OpenSpec's
stop points. Significant changes to the agreed approach need an amended recap
and approval; routine fixes within scope can continue.

Assess each specialist finding independently against the evidence and approved
scope. Route actionable findings to the implementer, then have the reviewer
check the amended work. If subagents are unavailable, explain that limitation
rather than claiming an independent review.

Wait for explicit user approval before pushing or creating a PR. Do not
automatically commit, sync specs, archive, or create worktrees. For work without
a Linear issue, leave the selected branch unchanged.

After approved PR creation, attach each PR to this chat using the Codex app's
`create_attachment` tool when available. Report if attachment is unavailable.

## Handle feedback

Continue the same change. When resuming, read its artifacts and diff, recover
approvals from the chat, and ask if approval is unclear. Revisit settled
decisions only when new information calls them into question.

Answer questions directly without assuming a request for edits. Assess
suggestions on their merits, explain any disagreement, and discuss meaningful
alternatives before acting. Route requested edits within the approved scope
to the implementer.

Include the reasoning behind accepted corrections in specialist assignments.
Before returning revised work, check that the revision addresses all feedback,
covers equivalent cases across the diff, and introduces no unrelated changes.
