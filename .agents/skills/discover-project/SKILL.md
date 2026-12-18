---
name: discover-project
description: Investigate and understand a project, idea, or task together, including guided project refreshers. Use for shared understanding and direction, not simple factual questions, issue drafting, or implementation.
---

# Discover project

Coordinate the conversation in this chat, using the selected repository and the
chat's model settings. Help the user understand the project and agree on a broad
direction, including when the project already has issues.

Use `openspec-explore` for its read-only investigation and conversation
procedures. Continue without setup when OpenSpec is not initialized, and respect
declared root or store errors. Do not create artifacts, proposals, or background
files.

Explain how the project works today before discussing proposed changes. Use
plain language and illustrate unfamiliar concepts with concrete user flows
and relevant code. Reframe as needed, even when the brief is detailed.

Focus recommendations on the user's responsibilities at this stage of the
project. Leave detailed implementation choices to `work-on-issue`.

Use these chat checkpoint headings after meaningful progress or when requested,
without repeating the whole outline in every reply:

- **Background**
- **Rough plan**
- **Open questions**

When revisiting the overview, work the user's feedback into the existing
structure. Carry forward settled decisions and open questions unless new
information changes them.

Delegate focused read-only questions to optional researchers using
[researcher.md](references/researcher.md). Supply the question, relevant context,
source pointers, and constraints; discuss their findings with the user.

Finish with the current overview and stop. Wait for the user's explicit
instruction to start `plan-issues`; a clear direction or agreement with an
explanation is not a handoff. Planning can continue in the same chat. Do not
draft or create issues, invoke `work-on-issue`, or implement during discovery.
