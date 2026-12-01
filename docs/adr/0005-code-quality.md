# ADR-0005: Code quality and workflow

**Status:** Proposed
**Date:** 2026-12-01
**Deciders:** Omixly team

## Context

Several part-time contributors will edit this site over time. Without shared
rules, style drifts, small mistakes reach production, and nobody is sure whether
a change is safe. The tooling should catch problems automatically so reviews can
focus on content and design.

## Decision

| Tool | Purpose |
|------|---------|
| TypeScript `strict` mode | Catches type mistakes before deploy |
| ESLint (with the Astro and accessibility plugins) | Flags bugs and inaccessible markup in code |
| Prettier | Formats code the same way for everyone, so diffs show only real changes |
| Stylelint | Catches CSS mistakes and enforces using design tokens |
| Vitest | Unit tests, mainly for the form function's validation and rejection paths |
| Playwright + axe-core | Loads the built site in a real browser, submits the form, and runs automated accessibility checks |
| GitHub Actions | Runs all of the above on every pull request |
| Dependabot | Weekly dependency update pull requests |

### Workflow

1. Nobody pushes directly to `main`. Every change is a pull request.
2. A pull request needs green CI and one approval before merging.
3. Cloudflare Pages posts a preview link on each pull request so reviewers can
   see the change live.
4. Commit messages follow Conventional Commits (`feat:`, `fix:`, `docs:` …) so
   the history reads clearly. Learn more: <https://www.conventionalcommits.org>
5. Any significant new decision gets a new ADR in `docs/adr/`.

### Project layout

```
src/
  components/   one file per page section
  content/      copy and team data (edit text here)
  themes/       design tokens per theme
  styles/       global CSS: reset, typography, layout utilities
  pages/        routes
functions/
  api/consult.ts  the form handler
tests/
  unit/         Vitest
  e2e/          Playwright
docs/
  adr/          decision records
public/
  _headers      security headers
```

## Consequences

- **Easier:** consistent code; safe refactoring; confidence that a merged change
  works and is accessible.
- **Harder:** a few minutes of setup per contributor, and CI must pass before
  anything ships.
- **Revisit:** if CI becomes slow or noisy, trim the checks rather than skip them.
