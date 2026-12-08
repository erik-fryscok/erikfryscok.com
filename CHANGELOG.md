# Changelog

All notable user-visible changes to the website are documented here.

The site may deploy continuously. This changelog records meaningful product releases rather than every deployment.

## Unreleased

### Fixed

- Mobile navigation overflow — added hamburger menu for screens below 1024px (issue #25).
- Corrected LinkedIn profile URL slug on Contact page (`erik-fryscok`).
- Added a dedicated 404 page so unknown routes return a proper error response instead of Home content (issue #7).

### Added

- Links to the Emberwake website from its project card and case study.
- Emberwake project card and case study covering its first playable prototype (issue #48).
- Experimental AI Systems Lab case study covering model routing, lifecycle, compatibility testing, evaluation, capability limits, and cloud-model escalation.
- Agent Skills leading project card, evidence-first case study, and CLI guidance for the `github-public-readiness` skill (issue #40).
- Flagship case study for erikfryscok.com, covering its static-site architecture, delivery workflow, custom domain, and domain email setup (issue #36).
- Focused `/now` page with current professional and personal priorities, linked from the main navigation (issue #35).
- Responsive, optimized portrait in the Home page hero (issue #33).
- Home page with hero section, introduction, selected work grid, and contact CTA (issue #11).
- Placeholder pages for About, Writing, and Projects with shared BaseLayout.
- Cloudflare Pages preview deployment for pre-launch review.
- About page with professional narrative, engineering philosophy, leadership approach, and interests (issue #12).
- Projects page with curated case study cards (issue #14).
- Type declaration for `key` prop in Astro templates to support `.map()` reconciliation.
- Project-level OpenCode configuration with separate GitHub read/publish MCP servers, exact tool allowlists, and manually approved publishing agent.
- Full OpenCode agent roster: customized Plan, Build, Chat, and Review primaries; re-enabled General, Explore, and Scout subagents; new documentation, security, and code-review specialists orchestrated by Review; per-agent model assignments from OpenCode Zen.
- Favicon with SVG, PNG, and Apple Touch Icon for cross-platform browser support (issue #24).
- Web App Manifest for Android Chrome home-screen installation (issue #24).
- Site logo in navigation header replacing plain-text brand (issue #24).
- Writing article: "OpenCode Configuration Guide" covering agent architecture, permission controls, and practical AI delivery ROI.
- Writing article: "Why I Keep Coming Back to Codex" reflecting on coding-agent customization, evaluations, cost, and daily workflow.
- Per-page canonical, Open Graph, and Twitter metadata; generated sitemap discovery; and keyboard skip navigation (issue #7).

### Changed

- Updated the Now page with current Emberwake development work.
- Updated the Emberwake case study and project card with procedural exploration, construction, and guided spaceflight; added links to the Emberwake video playlist and YouTube channel (issue #48).

- Refined website copy for a clearer, more conversational personal voice (issue #46).
- Renamed Local AI Lab to AI Systems Lab across Home, Writing, Projects, and current positioning; broadened its stated scope to include local and cloud-hosted providers while preserving its experimental, non-production boundaries (ERI-19).
- Repositioned the website around hands-on AI systems for software development.
- Replaced generic Home links with AI Systems Lab, Agent Skills, and Codex proof points.
- Clarified that AI Systems Lab is a learning and evaluation environment rather than a production solution or frontier-model replacement.
- Established the documentation and project-lifecycle foundation for the site.
- Added Astro, TypeScript, and Tailwind CSS foundation (issue #2).
