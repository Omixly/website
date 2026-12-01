# Omixly website

The public one-page website for Omixly, a bioinformatics analysis service
(RNA-seq and GWAS for crop research) based in Saskatoon, Canada.

The site has one job: earn a visitor's trust and get them to request a free
consultation.

> **Status: planning.** The technology decisions below are *Proposed* and need
> the team's sign-off before any application code is added to this repository.

## Decisions

Each major decision is written up as an Architecture Decision Record (ADR): a
short document that says what we chose, what else we considered, and why. ADRs
are kept so that anyone joining later can see *why* things are the way they are,
not just *what* they are.

| ADR | Decision | Status |
|-----|----------|--------|
| [0001](docs/adr/0001-site-framework.md) | Build with Astro + TypeScript, not hand-written HTML or React | Proposed |
| [0002](docs/adr/0002-hosting.md) | Host on GitHub Pages for now; move to Cloudflare Pages later | Accepted |
| [0003](docs/adr/0003-consultation-form.md) | How the consultation form is handled (hosted service or our own Worker) | Proposed: needs a choice |
| [0004](docs/adr/0004-security-baseline.md) | Security baseline: headers, CSP, input validation, supply chain | Proposed |
| [0005](docs/adr/0005-code-quality.md) | Code quality: linting, formatting, tests, CI, branch rules | Proposed |

The overall system design (requirements, components, data flow) is in
[docs/architecture.md](docs/architecture.md).

## Two design directions

The team is choosing between two visual directions, **Prairie** and
**Instrument**. Both will be built from the *same* components and content, with
only the theme (colours, fonts, shapes) differing. That way the comparison is
fair, and after the choice we delete one theme file rather than a whole site.

## Cost

| Item | Cost |
|------|------|
| Hosting (GitHub Pages) | Free |
| Form handling (see ADR-0003) | Free on either option |
| Domain name | The only paid item; price depends on the registrar |
