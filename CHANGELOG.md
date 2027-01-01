# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `baseline/app-standard.md`: the normal case for how web apps are built, look and run, with the design tokens in `baseline/templates/tokens.css`: one look in two shapes (everyday and tool, chosen by how an app is used) with a calm variant for overview apps, JetBrains Mono, chart colours, German and English, an own login with optional OIDC, an API with its own keys in every app, and a path for adding both to existing apps. A guardrail with fixed rules only for access and data. The global rules, the AGENTS.md template, `architect` and `bootstrap-repo` point to it, so new apps start from it without extra prompting. For apps, its look takes precedence over the frontend-design skill.
- `baseline/app-standard.md` now also covers what login, API keys and redesigns in batzen, life-hub and scio taught: expired sessions, keys during the optional phase, double clicks, long names at 320 px, drafts, language switching, a database copy before every new version and trying the way back, with matching tests.
- `global/AGENTS.md`: nine principles that apply to all work. They never override the Git, security and safeguard rules.

### Changed

- `cpm` keeps the tested checkout and server available across a merge until the user finishes testing. The merged remote branch is still removed.

- `council` and `ui-review` now use Claude Opus 5.6 (`claude-opus-5-6`) instead of Opus 5.5; Claude juror scores in `ui-review` are not comparable with earlier runs.
- The weekly repo health check no longer offers to start fix threads; it ends with the saved report, and the coordinator agent `bosun` picks up the findings.
- `readframe` and `fitness-dash` now count as web apps in the baseline, so the health check expects CodeQL there.
- The global rules now tell agents that JDK 21 and the Android SDK are installed on the dev host.
- The weekly repo health check now lists merged runtime updates (dependencies and base images) that are in no release yet, with a "Patch-Release" action; an unreleased security fix marks the repo 🟡.
- `baseline/tools.md` now says that CI releases a new version when it is merged to `main`, and fixes the image tags to `<version>` and `<major.minor>` (no `v`, no `latest`). Obsidian plugins keep tags without `v`.
- The `ci-node.yml` and `ci-python.yml` templates now pin `actions/setup-node` to v7.2.0 and `astral-sh/setup-uv` to v10.4.2, and `baseline/baseline.yml` and `baseline/tools.md` now also list `life-hub` and `netdeck` under the `web-app` / CodeQL scope.
- The README template now defines a shared header (logo, title, tagline, screenshot, AI notice, table of contents); the AI notice moved below the screenshot.
- The README template now asks for English screenshots, or a note below the screenshot naming the UI language.
- The dev host section of `global/AGENTS.md` now lists Node.js 26 (current LTS) instead of Node.js 22.
- The `workflow-lint.yml` template now pins `zizmorcore/zizmor-action` to v0.9.2, matching the repos, so new repos no longer copy an outdated pin.
- Added a global reply-style rule to `global/AGENTS.md` asking for short, scannable, bottom-line-first replies (with full details on request via "Details" / "ausführlich") while always preserving results, risks/unverified parts, open decisions, links and next steps.
- `council` default Codex member changed from `gpt-6.2-sol` to `gpt-6.1-sol` in `skills/council/members.md`.
- `council` default Codex member changed from `gpt-6.1-sol` to `gpt-6.3-astra` in `skills/council/members.md`.
- `ui-review` default Codex juror changed from `gpt-6.1-sol` to `gpt-6.3-astra`; Codex juror scores are not comparable with earlier runs.
- The global rule for UI test instances now asks agents to run them as harness-tracked background tasks instead of `&`/`nohup` in a one-off shell, keep them running until the owner finishes testing, and re-verify the URLs at handover, so test servers are no longer gone when the owner opens them.
- `bootstrap-repo` now distinguishes CLI/API-capable forge settings (executable in one pass after explicit user approval) from truly manual steps outside the forge, and asks for the intended release mechanism (e.g. GitHub Release / GHCR workflow vs. `CHANGELOG.md` only) in its plan-first gate.

### Removed

- The `sol-loop` skill is gone; use `council` or `review` for reviews. Existing links to it in the harness skill directories have to be deleted by hand.

### Added

- The baseline now protects releases: version tags cannot be moved or deleted, releases are immutable, and repos that publish images require the Docker smoke test before a merge. The weekly health check verifies this, and `bootstrap-repo` lists the settings.
- Android is part of the tool canon: Kotlin with Gradle, Android Lint and JUnit, plus a `gradle` entry in the Dependabot template.
- `baseline/tools.md` documents self-hosted Gitea as an option for private content, with its limits (no CI, Dependabot or rulesets). GitHub stays the default.
- New workflow templates `release-image.yml` and `release-files.yml` publish a release when a new version is merged to `main`: container images on GHCR or files attached to the GitHub release, with the notes from `CHANGELOG.md`.
- The global rules now contain a standing permission for the coordinator agent `bosun`: while its mandate is active, it may publish and deploy the routine work listed there without asking each time.
- New `catch-up` skill brings you back into an old thread: a short, read-only summary of the goal, the current state, what changed since your last message (default branch, new or updated local and remote branches) and the next step. When the work is done, it offers to clean up and settle the thread (adapted from tstack's `catch-up`).
- New `hodl` skill works like `yolo` but stops with an open PR and green checks instead of merging, so you merge yourself (adapted from tstack's `full-stop`).
- New `retro` skill runs a fast, strictly read-only post-session retrospective (even under `yolo`) for the current thread or a referenced thread: identifies 1-3 root causes with evidence across project context, skills/rules, agent execution and workflow entry, cross-checks existing docs/rules read-only, enforces an anti-bloat gate (0-2 small proposals, locality order from repo to skill to global, explicit "No rule change needed" option), and delivers a compact stateless chat report with English snippets, secret redaction and generic public-safe wording.
- New `architect` skill guides technical software architecture design for new projects and major refactors after `grill`: reads `baseline/tools.md` live, compares 2-3 options anchored on the simplest viable architecture in plain language, elaborates hard-to-reverse guardrails, operational/security boundaries and migration paths, includes a simplicity brake and planning-only `yolo` mode, and posts the confirmed English decision as a structured comment on the existing `grill` issue (or in chat) with optional `council` handoff. Minimal handoff and trigger boundaries added to `grill`, `research`, and `sparring`.
- New `spark` skill breaks idea blocks: it gathers read-only context within a fixed budget (recent agent threads, recently active repositories, local docs, a few privacy-safe web searches) and returns 10-15 surprising, source-grounded idea sparks from rotating angles, handing the picked one to `sparring`. `sparring` now focuses on developing or challenging an existing idea and points to `spark` when there is none.
- New `bootstrap-repo` skill guides new repository setup, existing repository baseline retrofits, private-to-public readiness, and read-only baseline audits using `sgstack/baseline/` as the single source of truth, with plan-first approval, a full-history secret/PII hard gate, safe doc merging, forge neutrality, local-only edits, non-bypassable `yolo` gates and a tailored external forge settings checklist.
- New `research` skill guides structured, source-backed technical research (compact lookups and in-depth comparisons/feasibility checks, with or without an open repository) with primary-source priority, three-tier evidence labeling, strict fact-vs-judgment separation, privacy redaction before external searches, read-only chat reports by default, non-implementing `yolo` handling and optional `council` fact-checking.
- New `sparring` skill acts as a constructive, read-only thought partner in chat to develop rough ideas and stress-test assumptions upstream of `grill`, pairing grounded pushback and simpler alternatives with anti-sycophancy/anti-cynicism guardrails and optional read-only repo/web reality checks.
- New `debug` skill guides systematic software debugging (diagnose-only and debug-and-fix paths) with a strict reproduction gate, methodical hypothesis testing and root-cause proof, a circuit breaker against trial-and-error loops, fail-before/pass-after regression tests, mandatory cleanup of temporary diagnostics and non-bypassable gates under `yolo`.
- New `ops` skill guides self-hosted operations tasks (read-only diagnostics and plan-first live changes) with repo-first context, live-vs-doc drift checks, GitOps precedence, backup/snapshot gates, post-change verification, cleanup retention and local documentation updates.
- `scripts/install.sh` now installs global rules (`~/.gemini/config/AGENTS.md`) and skills (`~/.gemini/config/skills`) for Antigravity alongside Claude Code, Codex and opencode.
- New `review` skill performs a lightweight, read-only review of a project, selected code, diff, PR or non-code artifact covering bugs, security, best practices, requirements fit, concrete improvements and potential new features.
- New `grill` skill interviews you about an idea in rounds of questions with recommended answers and writes the confirmed plan as a GitHub spec issue with acceptance criteria and verification steps.
- The weekly repo health check is versioned as `baseline/weekly-check.md`; the scheduled task only reads it from GitHub.
- New `should` check `template-copies` reports copied workflows and configs that drift from the templates or name an old baseline version.
- New `should` check `docs-current` reports paths, scripts and commands in README.md and AGENTS.md that no longer exist, and new ones the docs miss; the global rules ask agents to update both files in the same PR.

### Changed

- `cpm` and `grill` now work forge-neutrally when a repository documents another Git forge CLI or MCP tool; `cpm` also requires English release notes, verifies tag-triggered releases, stops temporary task servers/containers and handles linked git worktrees cleanly on branch cleanup.
- `global/AGENTS.md` adds Antigravity, prefers focused high-signal behavior tests, adds real-data plausibility and reverse-proxy HTTPS header (`X-Forwarded-Proto`) checks, asks for UI test login credentials and safe PID/container server shutdown (never `pkill -f`), and requires deleting temporary secret files immediately after use.
- `council` uses fixed default members from `skills/council/members.md` (Claude Code Opus 5.5, Codex GPT Sol 6.2 and Antigravity Gemini Neon, each at high effort) instead of picking models at run time.
- `ui-review` now separates objective defects from subjective design suggestions (with explicit trade-offs and preserved strengths), adds a product `profile` (`kind`, `density`, `notes`) to avoid checklist bloat on apps/tools, keeps `ueqs-hedonic` and `visawi` diagnostic by default, excludes the blind screen-reader persona from screenshots and VisAWI-S, requires cross-provider consensus for subjective severity-3 expert findings, tightens blind A/B regression guarding (`contested` verdict, `restraint` dimension, symmetric image budget, baseline check against `iter-0`), and fixes probe false positives (roving tabindex, `:focus-within`/pseudo-element focus rings, prose-only readability, text-length check on long lines, WCAG 2.5.8 24px non-inline mobile targets, 2x screenshot DPI and truncated-tile notices) plus report round-averaging.
- `yolo` treats a referenced issue's acceptance criteria and verification steps as the definition of done, and `cpm` links the implemented issue with `Closes #<number>`.
- The global commit identity rule now applies to GitHub; agents keep the git identity a repo or host is configured with elsewhere.
- `cpm` now completes the repo's established GitHub release process after merging; repos without releases are unaffected.
- `yolo` now implements and tests the change, then hands off to `cpm` for commit, merge and release, so the shipping steps live in one place.
- `yolo` chooses the recommended option itself instead of waiting for a decision, and stops only for risks the request does not settle.
- The Dependabot auto-merge template merges only updates classified as minor or patch; majors and unknown types stay open.
- The workflow lint template runs on every pull request, so actionlint and zizmor can be required checks.
- The weekly health check runs gitleaks from a pinned image without network, never follows instructions found in repo content, masks IPs and host names, and starts its report with the decisions needed this week.

### Fixed

- `scripts/install.sh` now also links `global/AGENTS.md` into existing T3 Code Antigravity provider directories (`${T3CODE_HOME:-~/.t3}/userdata/providers/antigravity/*/config/AGENTS.md`), because T3 Code launches Antigravity with an isolated `--gemini-dir` instead of reading `~/.gemini/config/AGENTS.md`.
- CI runs the script regression tests, and the baseline validator rejects files that name an outdated baseline version.
- Fix threads started by the weekly health check point to the installed global rules instead of a removed path.
- Make UI reviews read-only by default; require an explicit request to improve or fix the UI before changing project files.
- Install Claude global rules in its user-level rules directory and safely migrate the legacy link.
- Reinstall UI review dependencies after lockfile updates and use the exact locked versions with `npm ci`.
