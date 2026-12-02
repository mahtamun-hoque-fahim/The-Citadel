# Changelog

## [v1.0.0] — 2026-12-02

First tagged release: 34 skills.

### Added
- Six skills: **aria** (ARIA and accessibility knowledge base plus the a11y audit), **chameleon** (locks the look: tokens, contrast-checking script, theme catalog), **harbinger** (GSAP, ScrollTrigger, Lenis and 3D for heavy-motion pages), **refinery** (script-based AI-slop and design linter), **visualizer** (screenshots at four widths plus a yes/no rubric), **warden** (privacy and consumer-law pass, drafts the legal pages).
- compass routes to all six and places them in the post-build sequence: refinery, visualizer and the aria audit after the build gate; warden right after sentinel.
- compass: routes for apple-design (gesture physics), motion-hive BUILD mode and a refinery slop check; command lists for plainsight and ui-ux-designer.
- motion-hive: points to harbinger for GSAP and 3D, and to apple-design for gesture physics.
- repo-maintainer: AGENTS.md now has a Current State section rewritten every session, and the session log keeps every entry (no 10-entry cap).
- Website: [mahtamun-hoque-fahim.github.io/the-citadel-site](https://mahtamun-hoque-fahim.github.io/the-citadel-site/).

### Changed
- sentinel: checks Server Action auth, server-side Zod validation, webhooks from any provider (Stripe, Svix/Resend, GitHub, Lemon Squeezy) with replay checks, row-level security for client-side databases, tokens in browser storage, password hashing, debug routes and personal data in logs. Its search commands now cover `src/app/` and skip build output.
- gh-meta: works through the GitHub connector or the `gh` CLI, falls back to values Fahim pastes himself, and adds Dependabot (plus an optional PR security review) at INIT.
- next16builder: sandbox-tested scaffold (create-next-app `--empty`, Cache Components off, shadcn setup); installs only what BRAIN.md lists; the data layer and stack integration moved to reference files.
- apple-design: marked as a reference, not a pipeline step; uses Motion (`motion/react`) naming; "spring physics" left to motion-hive.
- airborne, club-web-planner, council, humanizer, mahtamun-fullstack, navigator, next16-debugger, nextjs16-for-cf, singularity, task-planner, ticket-checker, valley-of-death, waterborne: updated to the October 2026 versions.

### Fixed
- refinery: the em-dash rule's regular expression is now a raw string (it raised `SyntaxWarning: invalid escape sequence '\s'` on Python 3.12).

### Not changed on purpose
- tree-man, cave-man, ui-ux-designer and plainsight keep the August 2026 versions (layout architecture and project dials, image types, AI tells detector, design commands). Newer copies of these exist but lack that work; they will be merged in a later release.
