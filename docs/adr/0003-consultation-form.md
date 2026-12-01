# ADR-0003: Handle the consultation form with our own function, Turnstile and Resend

**Status:** Proposed
**Date:** 2026-12-01
**Deciders:** Omixly team

## Context

The form is the site's only purpose and its only attack surface. It must deliver
requests reliably to the team, keep spam out, and not store personal data.

## Decision

A single **Cloudflare Pages Function** at `/api/consult`, written in TypeScript:

1. Verifies a **Cloudflare Turnstile** token on the server (Turnstile is a free
   CAPTCHA alternative that usually needs no clicks).
   Learn more: <https://developers.cloudflare.com/turnstile/>
2. Validates every field against a strict schema (type, length, format).
3. Sends a plain-text email to the team through **Resend**, an email-sending API
   whose free plan allows 3,000 emails a month, 100 a day.
   Learn more: <https://resend.com/docs/introduction>
4. Stores nothing.

## Options considered

### A. Hosted form service (Formspree, Web3Forms and similar)

**Pros:** no server code; five-minute setup.
**Cons:** submissions are stored on a third party's servers; free tiers are small
and often brand the email; less control over validation and spam rules.

### B. Our own function + Turnstile + Resend (chosen)

**Pros:** we control validation, spam checks and the email format; nothing is
stored; Turnstile and the function live in the same Cloudflare account; free.
**Cons:** about 150 lines of code we must test and maintain; needs a verified
sending domain in Resend (DNS records).

### C. `mailto:` link only

**Pros:** no code at all.
**Cons:** depends on the visitor having an email app set up; looks less
professional; no structure to the request. Kept only as the fallback shown when
the form fails.

## Trade-off analysis

A is fastest but moves personal data to another company and limits our control.
B costs a little code, which we can cover with unit tests, and gives the best
security and privacy for $0. C is too unreliable as the main path.

## Consequences

- **Easier:** spam stays low; requests arrive formatted and answerable with one
  click (`Reply-To` is the visitor's address).
- **Harder:** two secrets to manage (`TURNSTILE_SECRET_KEY`, `RESEND_API_KEY`),
  stored only in Cloudflare's encrypted environment settings, never in Git.
- **Revisit:** if we need a lead history, add storage in a Canadian region and a
  retention policy.

## Action items

1. [ ] Register the domain and set up its email (needed for Resend to send from it).
2. [ ] Create the Turnstile widget and the Resend API key (sending-only permission).
3. [ ] Write the function with unit tests for every rejection path.
