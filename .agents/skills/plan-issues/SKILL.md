---
name: plan-issues
description: Outline and draft overview issues from agreed discovery findings or a supplied brief when the user asks to break work into issues. Not for discovery alone or implementation planning.
---

# Plan issues

Coordinate issue planning in this chat, using the selected repository and the
chat's model settings. Start when the user asks to outline or draft issues; do
not infer that request from agreement during discovery. Use the destination
selected in the request or context when provided; otherwise draft in chat.

## Outline and draft

Use the agreed findings in the conversation or the user's supplied brief. Read
applicable repository guidance and relevant existing issues before proposing
new work. Reuse that understanding rather than repeating discovery;
clarify missing decisions that materially affect the breakdown. No separate
discovery document or OpenSpec planning artifacts are needed.

Propose coherent overview issue boundaries. Assign an issue writer using
[issue-writer.md](references/issue-writer.md), supplying the agreed background,
settled decisions, proposed boundaries, desired results, and relevant source
pointers explicitly. Do not require the writer to reconstruct the conversation.
Resolve specialist questions from existing answers or bring them to the user.

Check that drafts preserve the brief and stand alone as the handoff to
`work-on-issue`.
Show the proposed titles and descriptions in the chat, followed by a compact
left-to-right boxes-and-arrows diagram of genuine dependencies:
prerequisite --> dependent. Review supporting references separately with the
drafts. Do not impose dependencies between independent work or add a separate
dependency write-up. Do not run a prioritization exercise or set priorities.

Optionally suggest rough estimates using the destination's configured scale
when enabled and accessible, and show them with the drafts. Resolve the
destination and any required placement before creation, asking only for missing
context. Add issues to a project only when selected; do not create a project.

## Create the approved issues

Wait for explicit approval of the final issue drafts, supporting references, and
displayed relationships before any external writes. Starting planning or
answering questions is not creation approval. Keep drafts in the chat until
approved.

After approval, use the available tools for the selected destination to create
the issues. Once their IDs exist, add native dependency relationships and attach
approved references as native resources where supported. Return the issue links
and report unsupported relationships or resources and other incomplete work. On
a partial failure, reuse known created issues rather than creating duplicates
on retry.

Stop there. Do not start issues in progress, invoke `work-on-issue`, implement
code, or create branches, commits, PRs, or archives. The user chooses which issue
to delegate next.
