# Sample microsite delivery plan

This plan is a reviewer-maintained completion record for the static Agent Factory explainer. It is not live queue state.

- [x] Research the existing Pages workflow, current framework boundaries, and accessible interaction guidance. See research/site-research.md.
- [x] Specify the page structure, local-only simulation, responsive behavior, and verification. See spec.md and architecture.md.
- [x] Replace index.html with the static explainer and deterministic queue simulation. Candidate commit: 5d811f50145300f022bd1bc22cb3b5eaa12b3694.
- [x] Browser acceptance over local HTTP with Playwright at 360, 768, and 1440 CSS px: no horizontal overflow; keyboard skip link receives a visible 3px focus outline and navigates to main; linked change is idempotent; all four simulated tasks complete; reset restores three; reduced-motion uses auto scroll behavior; zero console errors and zero external requests.
- [x] Review public tracked/new files for common credential patterns; none found. .factory-local remains Git-ignored.
- [x] Published target main at fa6d13aba036d1bb10e73fad6828e9c37b764495; Actions run 48757805428 completed successfully and GitHub Pages returned HTTP 200 with the expected site title at https://local-crypto.github.io/openclaw-build-brief/.

Review note (2026-12-11): The queue reported the research and spec tasks complete, but the expected research note and tasks.md were absent from the accepted repository commits. This plan and the research note were reconstructed during independent review. A plugin regression now prevents research/spec workers from successfully finishing without non-empty committed role deliverables; the regression is tested in the plugin repository.
