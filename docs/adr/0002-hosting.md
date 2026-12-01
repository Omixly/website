# ADR-0002: Host on Cloudflare Pages (free plan)

**Status:** Proposed
**Date:** 2026-12-01
**Deciders:** Omixly team

## Context

We need free hosting that is allowed for a business website, serves static files
quickly, supports HTTPS on our own domain, and can run one small server-side
function for the consultation form.

## Decision

Host on **Cloudflare Pages**, connected to our GitHub repository so that every
merge to `main` builds and deploys automatically, and every pull request gets
its own preview URL.

Learn more: <https://developers.cloudflare.com/pages/>

## Options considered

| | Cloudflare Pages | Netlify (free) | Vercel (Hobby) | GitHub Pages |
|---|---|---|---|---|
| Business site allowed on free plan | Yes | Yes | **No**: Hobby is for personal, non-commercial use | **No**: not allowed for running an online business |
| Static bandwidth | No fixed cap (fair use) | 100 GB/month | Capped | 100 GB/month soft limit |
| Server-side function for the form | Yes (100,000 requests/day free) | Yes | Yes | **No** |
| What happens at the limit | Static site keeps serving | Site is paused until next cycle | Throttled or wait | Rate-limited |
| Built-in bot protection for forms | Turnstile, same account | Third party | Third party | None |
| Preview URL per pull request | Yes | Yes | Yes | No |

## Trade-off analysis

GitHub Pages and Vercel Hobby are ruled out by their terms for a business site,
and GitHub Pages also cannot run our form function. Netlify is a close second;
Cloudflare wins because static traffic has no fixed bandwidth cap, the site keeps
serving if a limit is hit, and Turnstile, the function and DNS all live in one
free account.

**Data residency:** Cloudflare serves the page and runs the function from the
data centre nearest the visitor, which for Canadian visitors is usually in
Canada but is not guaranteed. This is acceptable because the site holds no
research data (see `docs/architecture.md` §4).

## Consequences

- **Easier:** zero-cost hosting; automatic HTTPS; preview links to share designs
  with the team; security headers set in one `_headers` file.
- **Harder:** we depend on one vendor for hosting, DNS and spam protection. The
  static output is portable, so moving away would take an afternoon.
- **Revisit:** if the form ever needs to store data, choose storage with a
  Canadian region and review this ADR.

## Action items

1. [ ] Create a Cloudflare account under a shared Omixly email (not a personal one).
2. [ ] Turn on two-factor authentication for every person with access.
3. [ ] Connect the GitHub repository to Cloudflare Pages.
4. [ ] Add the custom domain once it is registered.
