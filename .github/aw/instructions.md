# Repository Agentic Workflow Instructions

Follow `.github/agents/agentic-workflows.md` and applicable upstream gh-aw guidance. This file is the repository-specific overlay for workflow authoring and operation.

## Authoring and validation

- Make minimal, scoped edits to workflow Markdown sources. Preserve existing triggers, tools, network access, engine settings, and safe outputs unless the user asks to change them.
- Do not compile workflows or generate or edit `.lock.yml` files. Report that compilation was not performed; do not claim an updated source is ready to run.
- Keep the agent job read-only. Use safe outputs for GitHub writes, restrict pull-request file scopes, and never write directly to the default branch.
- Do not dispatch a workflow to gather evidence. A dispatch requires an explicit user request and a confirmed published source/lock revision on the intended branch.

## Mona's GitHub Info updater

- Read `notes/mona-notes.md` and the existing `site/content/github-info.md` before proposing content changes.
- Use the official GitHub Blog (`https://github.blog/latest/`), Changelog (`https://github.blog/changelog/`), and Awesome Copilot workflows (`https://awesome-copilot.github.com/workflows/`) as its sources. Keep updates concise, practical, non-duplicative, and linked to their source.
- Only update `site/content/github-info.md`; use the configured pull-request safe output for Mona's review. Use `noop` when no meaningful, supported change is available.
- Keep outbound access limited to the configured source hosts. In Copilot API proxy mode, native `web_fetch` may be unavailable; if so, use the supported `curl --allow-url <host>` method for those allowlisted hosts. Do not broaden network access to work around a blocked request.
- If automatic model routing reports `no_route`, inspect same-run model and effort evidence. Do not guess a model or change providers; use only a concrete model confirmed as permitted for this repository.
