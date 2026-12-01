# ADR-0002: Host on GitHub Pages for now; move to Cloudflare Pages later

**Status:** Accepted (GitHub Pages, interim)
**Date:** 2026-12-01
**Deciders:** Omixly team

## Context

We need free hosting that serves a static site over HTTPS on our own domain. The
team wants to start on **GitHub Pages**, because the code already lives on
GitHub and it needs no extra account.

## Decision

Deploy the built Astro site to **GitHub Pages** with a GitHub Actions workflow:
every merge to `main` builds the site and publishes it.

Learn more: <https://docs.github.com/en/pages> and
<https://docs.astro.build/en/guides/deploy/github/>

Plan to move to **Cloudflare Pages** once the business is registered and taking
paying clients. Because the site is static, moving is a configuration change,
not a rewrite.

## Options considered

| | GitHub Pages (chosen for now) | Cloudflare Pages (planned) | Netlify (free) | Vercel (Hobby) |
|---|---|---|---|---|
| Business site allowed on free plan | **Not intended for it**: GitHub's terms say Pages is not for running an online business | Yes | Yes | No: Hobby is non-commercial only |
| Server-side code for the form | **No** | Yes | Yes | Yes |
| Custom security headers (CSP, frame blocking) | **No**: only what a `<meta>` tag can do | Yes, `_headers` file | Yes | Yes |
| Free private repository | Only on paid GitHub plans; free organizations need a **public** repository | Yes | Yes | Yes |
| Extra accounts needed | None | Cloudflare | Netlify | Vercel |

## Trade-off analysis

GitHub Pages is the simplest start: no new accounts, deploys from the repository
we already have. Its limits are real, so each is handled deliberately:

1. **Terms of use.** GitHub Pages is not meant to host an online business. A
   site that only describes services, with no payments, is a grey area. We
   accept it as a short-term start and move before taking paid work through the
   site.
2. **No server code.** The consultation form cannot run on GitHub Pages itself;
   see ADR-0003 for how the form is handled instead.
3. **No custom HTTP headers.** Some protections in ADR-0004 must be applied with
   `<meta>` tags, and blocking other sites from framing ours is not possible.
   Acceptable for a page that has no logins or sensitive actions.
4. **Public repository.** On GitHub's free organization plan, Pages needs a
   public repository, so anyone can read the site's source. That is fine for a
   marketing site, provided no secret is ever committed (ADR-0004 §4).

## Consequences

- **Easier:** one platform for code, reviews and hosting; nothing else to sign up for.
- **Harder:** the form depends on an outside service or a separate function;
  weaker header-level security until the move.
- **Revisit:** when the business is registered, when the site starts taking
  paid work, or if any limit above starts to matter. The migration steps are:
  connect the repository to Cloudflare Pages, add `public/_headers`, point the
  domain's DNS at Cloudflare, then turn off GitHub Pages.

## Action items

1. [ ] Create the repository `Omixly/omixly-website` (public).
2. [ ] In repository Settings → Pages, set the source to **GitHub Actions**.
3. [ ] Add the custom domain once registered, and tick **Enforce HTTPS**.
4. [ ] Turn on two-factor authentication for every member of the Omixly organization.
