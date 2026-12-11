# Research and repository audit

Review date: 2026-12-11. This is an evidence note for the sample microsite, not a live system dashboard.

## Repository-verified facts

- The project is a root-served static site; the current deliverable is index.html with inline CSS and vanilla JavaScript, and it requires no bundler or backend.
- .github/workflows/pages.yml runs on pushes to main or manual dispatch, uploads the repository root, and deploys it to GitHub Pages. Review all tracked root files before publishing because the workflow uploads the root.
- The queue worker is a restricted custom Gateway-model loop, not a native OpenClaw agent tool-calling turn. It does not inherit arbitrary MCP/plugin tools or global chat memory. The currently configured Gateway has no MCP servers. The Factory injects bounded project-scoped Markdown notes as untrusted context. Native subagents may inherit policy-filtered skills/tools, but the Factory queue has not migrated to that runtime.
- Queue state and custody are local/private. The worker/controller fast-forwards accepted commits into local main; that action is not itself a push to GitHub. Pages deployment is a separate workflow.
- The queue's current evidence is worker-reported and is not a separate independent QA gate. The sample must distinguish these boundaries and label its simulated queue as local-only.

Sources checked: repository .github/workflows/pages.yml, agents/AGENTS.md, agents/memory/README.md, and the Agent Factory plugin worker/controller at commit bef32b66399866ca071b8d781817b00ee75ae554 (local-worker.mjs, bin/factory-tick.js, lib/model-worker.js, lib/queue.cjs).

## UI and accessibility guidance

- Keep the site semantic and responsive; use native buttons for actions, descriptive labels, logical keyboard order, and visible focus.
- Honor prefers-reduced-motion for nonessential animation and smooth scrolling. If motion is added, test it in the actual browser rather than assuming all effects are cheap.
- Use text labels for status, not color alone. Check contrast against the final computed foreground/background pairs whenever the palette changes.
- The demo's task changes are illustrative only. Do not call live Factory tools, submit form data, or claim telemetry.

References: web.dev, Animations overview (https://web.dev/articles/animations-overview?hl=en); MDN, prefers-reduced-motion (https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40media/prefers-reduced-motion); W3C WCAG 2.2, Keyboard (https://www.w3.org/WAI/WCAG22/Understanding/keyboard); W3C WCAG 2.2, Contrast Minimum (https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum). The earlier independent fetch of the W3C pages returned HTTP 403, so those links are cited as guidance references, not as claims of successful page retrieval.

## Review findings to retain

- The initial worker completion lacked two expected outputs: agents/specs/<workId>/research/<taskId>.md and agents/specs/<workId>/tasks.md. The queue had accepted the worker's success without checking role deliverables. This is a mechanism gap, not evidence that the absent artifacts were secretly present. The Factory plugin now checks that the researcher note and spec-author tasks.md/architecture.md are non-empty and committed before accepting a successful finish; a regression test exercises premature finish, recovery, and committed outputs.
- Some prior page claims about playbooks, vector stores, and integration wrappers were not supported by implementation and were removed. Do not reintroduce without current code evidence.
