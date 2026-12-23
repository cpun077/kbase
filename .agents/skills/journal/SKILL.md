---
name: journal
description: Document a completed research, implementation, or experimentation session in the project journal.
---

# Journal a session

1. Before asking questions, inspect the conversation, applicable repository instructions, `docs/journal.md`, Git status, relevant diffs and recent commits. Inspect relevant changed source files, configurations, experiment logs, metrics, artifacts, and roadmap when available. Do not assume all workspace changes belong to this session; verify attribution where unclear.
2. Ask concise questions together for relevant gaps that cannot be inferred: objective, learnings, rationale and alternatives, surprises or failures, next steps, and useful sources. Let the user skip questions. Do not ask mechanically or repeat known information.
3. Read [the entry template](references/entry-template.md) and adapt it to draft a proportional entry, using the session date when known; omit empty or redundant sections. Combine user insights with verified workspace evidence. Preserve relevant source links, paths, metrics, and commit references; distinguish confirmed results, user reports, hypotheses, and unfinished work. Never invent findings or metrics. Explain why choices were made and record useful failures. Avoid duplicating existing entries, secrets, and private dataset contents.
4. Present the proposed entry and wait for user approval. Once approved, append it to `docs/journal.md` without rewriting earlier entries. Do not modify implementation or roadmap files unless explicitly asked.

Examples:
- `$journal`
- `$journal Document today's handwriting OCR experiments.`
- `$journal I researched TrOCR and implemented a baseline.`
