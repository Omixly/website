# ADR-0003: How the consultation form is handled

**Status:** Accepted (option C for launch; revisit soon)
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

**Launch with option C: an email link.** The "Book a free consultation" buttons
open the visitor's email app with a pre-filled subject and a short template
asking for the details a form would collect (organization, species, data type,
number of samples, question).

Why: it needs no outside service and no secrets, adds nothing to the attack
surface, and lets the site go live before the domain and business email are set
up. The page also shows the address as plain text, so visitors without an email
app can copy it.

**Next step:** move to option B (our own Cloudflare Worker) once the domain and
business email exist. The page is built so the email link can be swapped for
the form without changing the layout.

## Consequences

- Requests arrive unstructured, so the team may need to ask follow-up questions.
- Some visitors (often on work computers) have no email app set up; the visible,
  copyable address covers them.
- The site collects no personal data at all, so no privacy note is needed yet.
  When the form arrives, add one that names the services the data passes through.
- Spam bots can harvest a plain email address. Acceptable for a business
  contact address; use a shared alias such as `hello@` rather than a person's inbox.
