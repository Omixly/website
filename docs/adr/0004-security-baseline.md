# ADR-0004: Security baseline

**Status:** Proposed
**Date:** 2026-12-01
**Deciders:** Omixly team

## Context

The site is small, but it represents a company asking people to trust it with
research data. A defaced page or a spam relay would damage that trust. The team
cannot monitor the site continuously, so protections must be built in rather
than watched.

## Decision

### 1. Smallest possible attack surface

- Static HTML for everything except one function (ADR-0001, ADR-0003).
- No database, no user accounts, no file uploads, no admin panel.
- No third-party scripts except Turnstile. No analytics or tracking scripts at
  launch; if added later, choose a privacy-friendly one and update the CSP.
- Fonts are **self-hosted** (bundled with the site), not loaded from Google
  Fonts, so visitors' browsers make no requests to other companies.

### 2. Browser security headers

**While on GitHub Pages** (ADR-0002) we cannot set HTTP headers. We apply what
a `<meta>` tag allows:

- `Content-Security-Policy` via `<meta http-equiv>`: scripts, styles, fonts,
  images and form submissions limited to an allow-list. (`frame-ancestors`
  does not work in a meta tag, so framing cannot be blocked yet.)
- `Referrer-Policy` via `<meta name="referrer">`.
- HTTPS is enforced by GitHub's **Enforce HTTPS** setting.

**After moving to Cloudflare Pages**, set the full set below in the `_headers`
file and check it in CI:

| Header | What it does |
|--------|--------------|
| `Content-Security-Policy` | Allow-list of where scripts, styles, fonts and frames may load from. Blocks injected scripts (XSS). No `unsafe-inline` for scripts. [Learn more](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) |
| `Strict-Transport-Security` | Forces HTTPS on every future visit |
| `X-Content-Type-Options: nosniff` | Stops browsers guessing file types |
| `Referrer-Policy: strict-origin-when-cross-origin` | Limits what other sites learn about where visitors came from |
| `Permissions-Policy` | Turns off camera, microphone, location and similar features we never use |
| `frame-ancestors 'none'` (in CSP) | Stops other sites embedding ours in a frame (clickjacking) |

Target after the move: an **A+** on <https://securityheaders.com> and
<https://developer.mozilla.org/en-US/observatory>. On GitHub Pages, expect a
lower grade; that is a known, accepted gap.

### 3. The form function

- Accept only `POST`, only from our own `Origin`, only bodies under 10 KB.
- Verify the Turnstile token server-side, including the expected hostname and
  action; fail closed if Turnstile cannot be reached.
- Validate input with a schema library (Zod or Valibot): types, maximum lengths,
  email format, allowed values for the organization type.
- Build the email as **plain text** only, and strip line breaks from fields used
  in headers, so input cannot inject email headers or HTML.
- Return generic error messages; never echo stack traces or secrets.
- Add a Cloudflare rate-limiting rule on `/api/consult` (free plan) to slow
  repeated submissions from one address.

### 4. Secrets

- The repository is **public** (required for GitHub Pages on the free plan),
  so treat every committed file as published. Nothing secret goes in Git, ever.
- Secrets live only in the hosting provider's encrypted settings (Cloudflare
  Worker secrets, or GitHub Actions secrets for build-time values).
- `.env` files are in `.gitignore`; a secret scanner (gitleaks) runs in CI and
  GitHub secret scanning is turned on.
- The Resend key has **sending-only** permission for our domain.

### 5. Supply chain (the code we depend on)

- Keep runtime dependencies to a minimum; every new package needs a reason in
  its pull request.
- Commit `package-lock.json`; CI installs with `npm ci` so builds use exactly
  the locked versions.
- Dependabot opens weekly update pull requests; `npm audit` runs in CI.
- GitHub Actions are pinned to exact commit hashes, not moving tags.

### 6. Accounts

- Two-factor authentication on GitHub, Cloudflare, Resend and the domain
  registrar, for every person.
- Accounts belong to shared Omixly addresses, with at least two owners each, so
  nobody's departure locks the team out.

## Consequences

- **Easier:** most common web attacks (XSS, clickjacking, spam relay, leaked
  keys) are blocked by default.
- **Harder:** adding any outside script or embed requires a CSP change and a
  review. That friction is intended.
- **Revisit:** before adding analytics, a chat widget, or anything that collects
  more personal data.
