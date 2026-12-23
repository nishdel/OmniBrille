# OmniBrille engineering router

This file applies to the whole repository. Keep it compact: architecture belongs in `docs/architecture.md`, not here.

## Start every task

1. Establish branch, HEAD, tracking, worktree, and active Git-operation state. Preserve pre-existing changes.
2. Use [`docs/engineering/README.md`](docs/engineering/README.md) as the authority map and load only the task-specific rows/sections it routes to.
3. Classify the change with the applicable row in [`docs/engineering/risk-and-validation.md`](docs/engineering/risk-and-validation.md) before choosing specialists or validation. An obvious Low-risk documentation-only edit need not load the whole guide.
4. Prefer current source and tests over prose. When they disagree, investigate and correct the false authority.

## Global boundaries

- OmniBrille is an independent, standalone-capable application. Do not import OmniSorSe architecture or process except at the verified Explorer Protocol boundary.
- Standalone filesystem paths and connected opaque node IDs are different authorities. Never use a projected connected path as filesystem authority or add direct-filesystem fallback to connected mode.
- OmniBrille presents server-authored Context; it does not infer relationships, duplicate OmniSorSe intelligence, or persist connected identities.
- Preserve the established bounded-scene, stale-result, accessibility-projection, privacy, and provider-replacement invariants. Their authoritative locations and tests are identified by the risk guide.
- Do not claim visual, accessibility, performance, hardware, protocol-host, or cross-platform validation that was not actually performed.

## Working method

- Follow: discover → verify → design → implement → validate.
- Keep one implementation owner for overlapping files. Exploratory specialists return conclusions, evidence, risks, unresolved questions, and a recommended next action.
- Use the minimum routing justified by risk. AX is not a standing role; invoke it only if OmniBrille itself gains AI-assisted behavior.
- Prefer executable memory (tests/checks) to prose when a stable failure contract can be enforced reliably.
- For every meaningful change, check current architecture, terminology, Mermaid diagrams, decisions, validation guidance, and historical/report accuracy. Update only affected artifacts.
- A substantial run follows [`docs/engineering/learning-and-reports.md`](docs/engineering/learning-and-reports.md), including an owner report and retrospective with independently reviewed lesson promotion.

## Completion test

Ask: “Could another competent developer understand this change without reading the Codex conversation that produced it?” If not, put the missing knowledge in code, a test, current architecture, a decision record, or a maintained diagram.

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Do not enumerate, preload, or search wikis at task start. Use retrieval when the user asks for it, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. Stop once the question is grounded.
- When those conditions apply and OpenWiki retrieval tools are available, use `openwiki_search` for just-in-time context and `openwiki_read` for the relevant complete sections. If search returns `workspace_required`, ask which listed workspace to use and retry with its ID.
- Use `openwiki_list_workspaces` or `openwiki_list_wikis` when workspace membership itself needs to be discovered.
- If the retrieval tools are unavailable, read `openwiki/quickstart.md` and follow its links to the relevant pages.
- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

The scheduled OpenWiki GitHub Actions workflow refreshes the repository wiki. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->

<!-- PROJECT-KNOWLEDGE:START -->
## Repository knowledge and review checkpoint

Use [repository notes](REPO-NOTES.md) to find maintained authorities; follow
[REVIEW.md](REVIEW.md) for candidate-bound correctness and security findings.
Preserve existing project-specific rules and stricter runtime settings. Work in
an isolated task checkout; explain what/why/before-after/tests/risks in the
originating interface before human approval to change the original repository.
Completion queues reviews; unqualified local inference remains BLOCKED. Draft
fix tasks require selection and bounded admission, never automatic repair.
Update affected maintained docs and record a project-only dated handoff. Propose
recurring verified lessons for independent review before changing rules/skills.

OpenWiki refresh is explicit within an authorized session. No scheduled paid
regeneration or publication is enabled by the upstream managed snippet. Personal
chat history and memories do not belong in this repository or its wiki.
<!-- PROJECT-KNOWLEDGE:END -->
