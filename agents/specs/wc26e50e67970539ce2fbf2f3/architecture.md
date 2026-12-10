# Agent Factory microsite — architecture

## Scope and constraints

Replace the stale root `index.html` with a static, front-end-only explainer. Use root-level local HTML, CSS, and vanilla JavaScript; no backend, build system, third-party runtime, external font/CDN, analytics, or network requests. Preserve `.github/workflows/pages.yml` unchanged and its main-branch deployment behavior. Keep the page usable when served as static files from the repository root.

## Page structure

Use one semantic document with a clear editorial technical-dashboard hierarchy:

1. **Header and navigation:** site identity and in-page links to the queue, worker model, custody, and demo.
2. **Intro:** concise framing that distinguishes documented current behavior from the local illustrative demo.
3. **Queue lifecycle:** ordered, readable flow from intake/versioned spec through sequential research and spec tasks, exact-revision-approved implementation, and tick draining eligible work until none remain. Explain fresh worker/model transcript per task, approximate 40k-token rotation with checkpoint, pinned active requirements and linked fresh spec/build work for owner changes after active work, up to five bounded builder follow-ups, and the 1,000 pending/active task safety cap (not automatic decomposition).
4. **Worker and memory:** state that the queue uses a sandboxed custom Gateway-model loop, not a normal OpenClaw agent tool-calling turn. It does not inherit arbitrary MCP/plugin tools or global chat memory; current Gateway has no MCP servers configured. Only bounded project-scoped Markdown memory in `agents/memory/*.md` is shared as untrusted context; exclude personal/global memory and secrets. Distinguish native OpenClaw subagents' possible inheritance of requester-policy-filtered tools, skills, and memory tools from the queue, which is not migrated to that path.
5. **Custody and publishing:** explain isolated-checkout custody checks and fast-forward integration to local `main`; no queue push to GitHub. Worker-reported checks are not an independent QA gate. Pages publishing happens separately via the preserved repository workflow.
6. **Simulation:** prominent, persistent labeling that all queue/progress/change interactions are local illustrative simulation, not live Factory state. Provide deterministic sample task data, controls to start/reset the scenario, and a control to queue a simulated linked change or bounded follow-up. Demonstrate fresh task context and linked change behavior without sending input or making network calls.
7. **Sources:** unobtrusive links to the four supplied web.dev, MDN, and W3C references.

Do not restore unsupported claims about playbooks, vector stores, integrations, wrappers, or reviewer roles unless independently verified in repository code.

## Local assets and behavior

Use a small set of repository-local assets, preferably `styles.css` and `script.js` referenced with relative paths from `index.html`. Keep simulation state in memory only; do not use fetch/XHR, forms that submit, storage, or external services. Sample events and transitions must be deterministic. Controls must be native buttons or otherwise keyboard-operable; expose status changes through a concise `aria-live="polite"` region. Make reset restore the original sample state. Label simulated states with text, not color alone. No fabricated live counts or telemetry.

## Visual and responsive approach

Create a distinctive editorial dashboard with strong typographic hierarchy, restrained palette, concise copy, and responsive cards/timeline. Prefer system font stacks and CSS-drawn/local elements over external assets. At narrow widths, stack content and keep controls readable; prevent fixed-width panels and horizontal overflow at 360px. At tablet and desktop sizes, use available space for a clear timeline and supporting explanatory panels. Use motion sparingly for simulation transitions, and disable nonessential animation and smooth scrolling under `prefers-reduced-motion: reduce`.

## Accessibility

Use semantic `header`, `nav`, `main`, `section`, and `footer` landmarks, one `h1`, and logically nested headings. Ensure descriptive link and control names, visible keyboard focus, logical tab order, sufficient text and UI contrast, and no keyboard traps. Provide text labels for every state and status. Respect reduced-motion preferences. Check keyboard guidance and contrast against the supplied W3C references.

## Verification plan and acceptance evidence

- Confirm the existing Pages workflow is unchanged and root paths resolve under its static publishing arrangement.
- Validate HTML structure and JavaScript syntax with available local tools; inspect all internal anchors and local asset references.
- Run a local HTTP smoke test and verify the root page and each local asset return successfully; report the exact command/results and any unavailable validator/browser.
- Exercise simulation start, reset, and linked change/follow-up controls; verify deterministic transitions, accessible announcements, and absence of network calls.
- Inspect layout and keyboard navigation at 360px, tablet, and desktop where browser tooling is available; check no horizontal overflow and reduced-motion behavior. Record tool limitations rather than claiming unperformed checks.
- Do not modify shared memory unless implementation/research establishes a durable, verified project fact; record provenance if updated.