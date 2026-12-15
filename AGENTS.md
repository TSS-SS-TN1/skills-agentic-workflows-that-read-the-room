# Repository Instructions

This repository contains GitHub Agentic Workflow examples and Mona's GitHub Info site.

- Keep changes focused and preserve unrelated user changes.
- For GitHub Agentic Workflow tasks, follow `.github/agents/agentic-workflows.md` and the repository overlay at `.github/aw/instructions.md`.
- Treat `.github/workflows/*.md` as workflow sources. Per the repository's workflow-authoring instructions, do not compile workflows or generate or edit their `.lock.yml` files.
- Keep agent jobs read-only and route GitHub writes through configured safe outputs. Do not write directly to the default branch.
- Do not dispatch workflows to gather evidence. Dispatch only when explicitly requested and after confirming the exact source and compiled lock are published on the intended branch.
- Read `notes/mona-notes.md` before changing Mona's website content.
