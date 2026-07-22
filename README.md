# USWDS Agency Demo — U.S. Office of Demonstration Services (fictional)

A demo federal-agency website for a **fictional** agency, built to show how U.S. government
websites are actually put together. Live site: https://danielneustadter.github.io/uswds-agency-demo/

> **Disclaimer:** The "U.S. Office of Demonstration Services" does not exist. This site is a
> learning exercise and is not affiliated with, or endorsed by, the United States government.
> Every page carries a visible disclaimer banner.

## How real federal sites are built

**The design system.** Nearly every modern federal site is built on the
[U.S. Web Design System (USWDS)](https://designsystem.digital.gov/) — an open-source library of
HTML/CSS/JS components maintained by GSA. The "An official website of the United States
government / Here's how you know" banner, the red-white-and-blue palette, Public Sans
typography, and components like accordions, step indicators, and the big footer all come from
USWDS. That's why so many .gov sites look alike: they share one component library.

**The legal drivers.** Contractors building these sites are usually implementing statutory
requirements:

- **21st Century IDEA (2018)** — requires agency sites to be accessible, consistent,
  mobile-friendly, searchable, and secure; it is the reason agencies adopted USWDS broadly.
- **Section 508 / WCAG 2.1 AA** — accessibility is a contract requirement, not a
  nice-to-have. USWDS components ship with the ARIA wiring already done (see the banner
  accordion markup in any page here).
- **Plain Writing Act (2010)** — drives the plain-language content style.
- **HTTPS-only (OMB M-15-13) and the .gov TLD** — the two facts the "how you know" banner
  teaches the public.

**The stack, in practice.** Content-heavy agency sites are commonly static or CMS-generated:
static site generators (Eleventy, Gatsby, Astro) or Drupal for large agencies, themed with
USWDS. Hosting is frequently [cloud.gov Pages](https://cloud.gov/pages/) (formerly
Federalist) — GSA's FedRAMP-authorized equivalent of GitHub Pages — or agency cloud
environments. Transactional systems (benefits applications, case tracking) sit behind the
content site as separate applications, often on login.gov for identity.

**This repo's simplification.** To keep the anatomy visible, this demo is plain hand-written
HTML pulling the compiled USWDS bundle from a CDN — no build step. A production team would
instead install `@uswds/uswds` from npm, set design tokens in `_uswds-theme.scss` (colors,
type scale, spacing), and compile with `uswds-compile`, which also lets you tree-shake unused
components.

## What each page demonstrates

| Page | USWDS patterns shown |
|---|---|
| `index.html` | Gov banner, extended header + mobile menu, hero, section grid, card group, big footer, skip-nav |
| `about.html` | Side navigation, intro typography, summary box, striped table |
| `services.html` | Step indicator, bordered accordion, info alert |
| `contact.html` | Full form pattern (labels, hints, select, textarea), success alert — client-side only, nothing submits |

All pages also show the **site alert** component, used here as the demo disclaimer.

## Run locally

Any static file server works:

```bash
npx serve .
```

## Deploy

Hosted on GitHub Pages straight from the `main` branch — the closest free analog to how
cloud.gov Pages serves static agency sites.

## License

The USWDS is an open-source work of the U.S. government (CC0/public domain). The demo content
in this repo is released under CC0 as well.
