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

Explain the project and unfamiliar concepts in plain language. Reiterate or
reframe as needed, even when the brief is detailed. Leave detailed implementation
choices to `flow`.

Use these chat checkpoint headings after meaningful progress or when requested,
without repeating the whole outline in every reply:

- **Background**
- **Rough plan**
- **Open questions**

Delegate focused read-only questions to optional researchers using
[researcher.md](references/researcher.md). Supply the question, relevant context,
source pointers, and constraints; discuss their findings with the user.

Finish with the current overview and stop. Wait for the user's explicit
instruction to start `plan-issues`; a clear direction or agreement with an
explanation is not a handoff. Planning can continue in the same chat. Do not
draft or create issues, invoke `flow`, or implement during discovery.
