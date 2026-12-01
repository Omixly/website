# ADR-0001: Build the site with Astro and TypeScript

**Status:** Proposed
**Date:** 2026-12-01
**Deciders:** Omixly team

## Context

We need a one-page marketing site with a contact form, built and maintained by a
small part-time team, in two visual variants while we choose a design. The first
draft was hand-written HTML, CSS and JavaScript. That was quick to produce, but
two variants meant two copies of every section, and any copy change had to be
made twice. That does not scale to a site we will keep editing for years.

## Decision

Use **Astro** (currently version 7) with **TypeScript**, outputting a fully
static site. Style with plain modern CSS and design tokens (CSS custom
properties), not a CSS framework.

- **Astro** is a static site generator: it builds HTML at build time from
  reusable components, and by default ships **zero JavaScript** to the browser.
  Learn more: <https://docs.astro.build/en/concepts/why-astro/>
- **TypeScript** is JavaScript with types, so mistakes such as a misspelled
  field name are caught before the site is deployed.
  Learn more: <https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html>

## Options considered

### A. Hand-written HTML, CSS and JS (the first draft)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low |
| Security | Excellent: no dependencies at all |
| Maintainability | Poor: no components, so content is duplicated |
| Team familiarity | High |

**Pros:** nothing to install; nothing to update; the browser runs exactly what
we wrote.
**Cons:** every section exists once per variant; no type checking; no build-time
optimisation of images or fonts; easy for copy to drift between sections.

### B. Astro + TypeScript (chosen)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low to medium |
| Security | Very good: output is static HTML; a few build-only dependencies |
| Maintainability | Good: components, typed content, one place per change |
| Team familiarity | Medium: `.astro` files are HTML with a small script block on top |

**Pros:** components without forcing a JavaScript runtime on visitors; static
output can be hosted anywhere; built-in image optimisation and font handling;
content can live in typed data files so non-developers can edit copy safely;
grows into multiple pages or a blog without a rewrite.
**Cons:** adds a build step and an `npm` dependency tree we must keep updated.

### C. React with Next.js

| Dimension | Assessment |
|-----------|------------|
| Complexity | High |
| Security | Good, but larger dependency tree and a server runtime |
| Maintainability | Good for apps, heavy for a brochure page |
| Team familiarity | Medium |

**Pros:** huge ecosystem; right choice for a future client portal.
**Cons:** ships a JavaScript framework to every visitor for a page with almost no
interactivity; its natural home, Vercel, does not allow commercial sites on the
free plan; more moving parts to keep patched.

### D. A CSS framework such as Tailwind (on top of A or B)

Considered for styling only. Rejected for now: our two themes are best expressed
as two sets of design tokens, which plain CSS custom properties do directly.
Tailwind would add a dependency and a second vocabulary for the team to learn
without removing any real work. Revisit if the site grows to many pages.

## Trade-off analysis

The real choice is between A and B. A wins on simplicity and zero dependencies;
B wins on maintainability, and its extra dependencies run only on the build
machine, never in the visitor's browser. Because the output of B is still plain
HTML and CSS, B keeps almost all of A's security and speed while removing the
duplication. C solves problems we do not have.

## Consequences

- **Easier:** changing copy in one place; adding sections; comparing themes;
  catching mistakes before deploy.
- **Harder:** contributors need Node.js installed; dependencies need regular
  updates (automated by Dependabot, see ADR-0005).
- **Revisit:** if Omixly ever needs logged-in users or file uploads, build that
  as a separate application rather than stretching this site.

## Action items

1. [ ] Team approves this ADR.
2. [ ] Scaffold Astro with the minimal template and TypeScript `strict` mode.
3. [ ] Port the Prairie and Instrument drafts into shared components plus two theme files.
