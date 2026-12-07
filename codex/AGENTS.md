# Personal workflow

- In the main chat, use `discover-project` to investigate and understand a
  project or task, including guided refreshers. Simple factual questions do not
  start it.
- In the main chat, use `plan-issues` for requests to outline or draft issues
  from the conversation or a supplied brief. Discovery does not automatically
  advance to planning.
- In the main chat, use the `flow` skill for requests to implement or change
  code. Questions, explanations, and read-only investigations do not start it.
- Delegated specialists follow their assigned role rather than restarting a
  workflow.
- Work in the checkout or worktree selected for this chat. Preserve unrelated
  changes and follow the repository's instructions and conventions.
- Keep communication concise and concrete. Discuss meaningful implementation
  choices with me, even when the issue already contains a detailed specification.
- Prefer the available native question interface for clarifications and
  decisions, with meaningful alternatives, a grounded recommendation when useful,
  and free-text input. Prefer blocking input when supported; otherwise await the
  actual asynchronous reply using an available wait mechanism. While a native
  question is pending, pause further work and keep the turn open without repeating
  the question in chat. Acknowledgements, defaults, and timeouts are not answers.
  Keep explanations in chat; if the interface is unavailable, ask one short chat
  question and wait.
- Wait for my approval of the agreed approach before implementing. Before pushing
  or creating a PR, obtain my explicit approval. Approval to implement is not
  approval to publish.
- Coding requests authorize local OpenSpec setup and planning artifacts for the
  discussed task; they do not authorize product edits before recap approval.
