# ADR-0003: How the consultation form is handled

**Status:** Proposed (needs a choice, now that hosting is GitHub Pages)
**Date:** 2026-12-01
**Deciders:** Omixly team

## Context

The form is the site's only purpose and its only attack surface. It must deliver
requests reliably to the team, keep spam out, and avoid storing personal data
where possible.

GitHub Pages (ADR-0002) serves files only; it cannot run code when the form is
submitted. So the form has to send its data somewhere else.

## Options considered

### A. Hosted form service (for example Web3Forms or Formspree)

The form posts directly to the service, which emails the team.

**Pros:** no server code at all; quickest to set up; works on GitHub Pages as is.
**Cons:** submissions pass through, and may be stored by, another company;
free plans have monthly caps; spam filtering and email format are the
provider's, not ours; we must allow the provider's domain in our CSP.

### B. A small Cloudflare Worker just for the form (recommended)

The page stays on GitHub Pages. The form posts to a tiny function we write,
running on Cloudflare's free Workers plan (100,000 requests a day). The function
verifies a **Cloudflare Turnstile** bot check, validates every field, and sends a
plain-text email through **Resend** (free: 100 emails a day).

**Pros:** we control validation and spam checks; nothing is stored; free; when
the site moves to Cloudflare Pages, the same code moves with it unchanged.
**Cons:** about 150 lines of code to test and maintain; needs a Cloudflare and a
Resend account; the page and the form API live on different addresses, so the
function must only accept requests from our site's address (a CORS rule).

### C. `mailto:` link only

**Pros:** no code; no outside service.
**Cons:** depends on the visitor having an email app set up; no structure to the
request. Kept as the fallback shown when the form fails, whatever we choose.

## Trade-off analysis

A is fastest and fine for a first launch. B is more work up front but is the
same design we will use after moving to Cloudflare Pages, so no work is thrown
away, and personal data does not sit in a third party's dashboard.

## Decision

_To be chosen by the team: A or B._

## Consequences (for either)

- The page shows our email address as a fallback if sending fails.
- The privacy note under the form names the services the data passes through.
