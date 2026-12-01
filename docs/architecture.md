# Omixly website: system design

## 1. Requirements

### What the site must do (functional)

1. Present Omixly's services (RNA-seq, GWAS), process, example report, data
   handling and team on a single page.
2. Let a visitor request a free consultation through a short form
   (name, email, organization, organization type, project description).
3. Deliver each request to the team's inbox within a minute.
4. Show two design directions (Prairie and Instrument) side by side while the
   team decides, then ship only the chosen one.

### How well it must do it (non-functional)

| Quality | Target | Why |
|---------|--------|-----|
| Security | No server we have to patch; no stored personal data; strict browser security headers | A small team cannot run a patching rota, and data we don't keep can't leak |
| Cost | $0/month apart from the domain | The startup has little capital |
| Speed | Loads fast on a phone over a weak connection | Researchers often open links on mobile |
| Accessibility | WCAG 2.2 AA | Universities expect it, and it is the right thing to do |
| Maintainability | A new team member can change copy or a section within an hour | Volunteers rotate; knowledge must live in the repo |
| Availability | Stays up without anyone watching it | Nobody is on call |

### Constraints

- Team of friends, part-time, mixed web experience.
- Expected traffic is small: tens to hundreds of visits a day, a handful of
  form submissions a week.
- Research data must stay in Canada. **The website never handles research
  data.** It only handles contact details typed into the form (see §4).

## 2. High-level design

> **Current state:** the site is hosted on **GitHub Pages** for now (ADR-0002),
> and the form path depends on ADR-0003. The diagram below is the **target**
> design after the move to Cloudflare Pages. If ADR-0003 option B is chosen,
> the form already works this way from day one, with the function running as a
> standalone Cloudflare Worker instead of a Pages Function.

```
                      ┌──────────────────────────────────────────┐
                      │            Cloudflare (free plan)        │
  Visitor's browser   │                                          │
 ┌───────────────┐    │  ┌────────────────────┐                  │
 │ Static page   │◄───┼──┤ Cloudflare Pages   │  pre-built HTML, │
 │ (HTML + CSS + │    │  │ static files       │  CSS, fonts,     │
 │  tiny JS)     │    │  └────────────────────┘  images          │
 │               │    │                                          │
 │ Turnstile     │    │  ┌────────────────────┐   ┌───────────┐  │
 │ widget        ├────┼─►│ Pages Function     ├──►│ Turnstile │  │
 │               │POST│  │ /api/consult       │   │ siteverify│  │
 └───────────────┘    │  │ (TypeScript)       │   └───────────┘  │
                      │  └─────────┬──────────┘                  │
                      └────────────┼─────────────────────────────┘
                                   │ HTTPS + API key (secret)
                                   ▼
                           ┌───────────────┐        ┌─────────────────┐
                           │ Resend        ├───────►│ Team inbox      │
                           │ (email API)   │ email  │ (your domain)   │
                           └───────────────┘        └─────────────────┘

  Build time (on every push to main):
  GitHub repo ──► GitHub Actions (lint, type-check, test) ──► Cloudflare Pages build ──► live
```

**Static site.** Astro turns our components into plain HTML and CSS once, at
build time. Visitors download finished files; no code runs on a server when the
page is viewed. This is what makes the site cheap, fast and hard to attack.

**One serverless function.** The only server-side code is a single function that
receives the form. "Serverless" means Cloudflare runs it on demand; we never
manage a machine, operating system or patches.

## 3. The form, step by step

1. The visitor fills in the form. A Cloudflare Turnstile widget (a free,
   privacy-friendly alternative to CAPTCHA) quietly checks the browser is
   human and adds a one-time token to the form.
2. The browser sends the form to `/api/consult` on our own domain.
3. The function rejects the request unless it passes, in order:
   - method is `POST` and the `Origin` header is our domain;
   - body is under 10 KB;
   - the honeypot field (hidden from people, filled in by bots) is empty;
   - the Turnstile token verifies with Cloudflare, for our hostname and action;
   - every field passes a strict schema (type, length, email format).
4. It sends a **plain-text** email to the team inbox through Resend, with the
   visitor's email as `Reply-To` so the team can answer with one click.
5. It returns a short success or error message. Nothing is written to any
   database or log beyond Cloudflare's standard request metrics.

If JavaScript is off, the form still works: it posts normally and the function
redirects to a thank-you section.

## 4. Data and privacy

| Data | Where it goes | Kept? |
|------|---------------|-------|
| Page views | Cloudflare (standard request metrics) | Cloudflare's retention |
| Form fields | Cloudflare edge → Resend → team inbox | Only in the team inbox |
| Turnstile signal | Cloudflare | Cloudflare's retention |
| Research data | **Never touches the website** | — |

Honesty note for the site's copy: the claim "your data stays in Canada" is true
for **research data** on our analysis servers. Form contact details pass through
Cloudflare's nearest data centre and Resend (a US company) on the way to our
inbox. The privacy notice under the form must say so in plain words.

## 5. Two design directions

```
src/
  components/      shared sections: Hero, Services, Process, Team, ConsultForm …
  content/         copy and team data, edited without touching layout
  themes/
    prairie.css    colours, fonts, radii, shadows for Prairie
    instrument.css the same tokens for Instrument
  pages/
    prairie.astro     ← preview routes during the decision (not indexed)
    instrument.astro
    index.astro       ← points to the chosen theme after the decision
```

A theme is a set of CSS custom properties ("design tokens", e.g.
`--colour-accent`). Components only ever use tokens, never raw colours, so
switching a theme changes the whole look without touching a component.

## 6. Scale and reliability

- **Load:** static files are served from Cloudflare's cache with no request
  limit on the free plan. The function's free limit is 100,000 calls a day;
  we expect fewer than 10.
- **Failure modes:** if Resend is down, the function returns an error and the
  page shows our email address as a fallback. If Turnstile is down, submissions
  fail closed (rejected) rather than letting spam through.
- **Monitoring:** Resend's dashboard shows delivered emails; Cloudflare's shows
  function errors. A monthly test submission confirms the path still works.

## 7. What we would revisit as we grow

| Trigger | Change |
|---------|--------|
| More than 100 form emails a day | Resend paid plan, or batch into a digest |
| Need to track leads | Store submissions in a database (in a Canadian region) or a CRM |
| Client portal / data upload | A separate application, with its own design review. **Do not bolt this onto the marketing site.** |
| Multiple pages, blog, case studies | Astro content collections; no framework change needed |
| French version | Astro's built-in i18n routing |
