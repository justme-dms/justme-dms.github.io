# justme-dms.github.io

The public website for **JustMe Digital Marketing Services**, served by GitHub
Pages at **https://justme-dms.github.io**.

## What this is

A single static page. No build step, no dependencies, no framework, no
JavaScript — two files and a marker:

| File | Purpose |
|---|---|
| `index.html` | The entire page |
| `styles.css` | The entire stylesheet |
| `.nojekyll` | Tells Pages to serve the files as-is instead of running Jekyll |

That is deliberate. A marketing site that needs `npm install` to change a
sentence is a site that rots. This one can be edited by anyone who knows HTML,
renders identically offline, and has no supply chain to compromise.

## Constraints any change must preserve

1. **No external requests.** No CDNs, no web fonts, no remote images, no
   analytics, no scripts. Graphics are inline SVG or CSS; the favicon is a
   `data:` URI. The page must render perfectly with the network switched off.
2. **The design commits to a single dark look** — the deep indigo the logo is
   set on. It does not follow `prefers-color-scheme`, and that is deliberate:
   CSS cannot distinguish "chose light on purpose" from "never touched the
   setting", since both report light. A dark default expressed as a media query
   would therefore show light to nearly everyone. If a light theme is ever
   wanted back, it needs an explicit toggle, not a media query.
3. **Accessible.** Semantic markup, correct heading order, visible focus, WCAG AA
   contrast in both themes, and `prefers-reduced-motion` respected.
4. **Responsive** from 360px to 2560px with no horizontal scrolling on the body.
5. **Claims must be true.** This page is read by prospective clients and
   engineers. Do not describe a practice the team does not actually follow.

## Disclosure boundary — non-negotiable

This repository is public. It must never contain:

- Client or tenant names
- Cloud project, service, or resource identifiers of any kind
- Internal or production hostnames
- Staff names
- Third-party integration vendor names
- Credentials or configuration of any kind

Tenants are described abstractly. The example tenants in the architecture
diagram (`acme`, `bravo`, `cirrus`) are placeholders and the figure caption says
so. An automated check in our internal tooling greps the published content for
these categories — run it after any change here.

## Deploying

Push to `main`. GitHub Pages rebuilds automatically. The `main` branch carries a
ruleset blocking deletion and force-pushes.

## License

© 2026 JustMe Digital Marketing Services. All rights reserved.
