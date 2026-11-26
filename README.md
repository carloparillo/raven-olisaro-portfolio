# Raven Olisaro — The Trace Archive

Static GitHub Pages package for **The Trace Archive**, designed as a coherent photographic project rather than a generic portfolio.

## Main refinements in this package

- stronger curatorial positioning in the hero and archive introduction
- dedicated **Project Grammar** section to make the photographic direction explicit
- more editorial archive sequencing
- filter descriptions for each category
- more precise **About the Archive** section
- integrated **Leave a trace** form using Formspree
- cleaned metadata, valid web manifest and updated sitemap
- fixed and simplified lightbox / filter / form JavaScript

## Included sections

- Hero
- Project Grammar
- Archive
- Grammar / Direction
- About the Archive
- Prints & licensing (enquiry form)
- Leave a trace

## Deployment

1. Upload all files to the root of the GitHub repository used for GitHub Pages.
2. Make sure GitHub Pages is pointing to the correct branch/root. The custom domain is set by `CNAME` (`ravenolisaro.com`).
3. Canonical URL, Open Graph URL/image, JSON-LD, `sitemap.xml` and `robots.txt` use `https://ravenolisaro.com/`; `manifest.json` uses `start_url` and `scope` `/`. If the domain changes, update these values in `index.html`, `manifest.json`, `robots.txt` and `sitemap.xml`.
4. Gallery: 35 works in `assets/images/` (numbering 01–38; 07, 11 and 18 are not used), each with a `-thumb.jpg`. Icons are in `assets/icons/`; only `favicon.ico` is kept at the root.

## Form endpoint

Both forms (Leave a trace, Prints & licensing) are configured to submit to:

`https://formspree.io/f/xkoeezdv`

If you change the form endpoint in the future, update the `action` attribute of both forms in `index.html`.

## Cookie consent and analytics update

This package integrates a minimal cookie consent system for Google Analytics.

Included:
- cookie banner matching the visual language of the site
- `Reject` and `Accept` buttons
- Google Analytics loaded only after explicit `Accept`
- consent saved in `localStorage` under `traceArchiveAnalyticsConsent`
- footer link: `Cookie settings`
- Google Analytics ID: `G-D6DJ2FY8TM`
- IP anonymization enabled in the GA config

## Latest archive update

Added a new image to the archive:

- `38-arc-light.jpg` — **Arc Light** — Ritual Spaces
- Caption: A corridor shaped by shadow and patient light.

Previous latest update preserved:

- `37-small-departure.jpg` — **Small Departure** — Human Traces
- Caption: A quiet passage through a rural edge.

## Spatial archive version

This package introduces a restrained 2.5D / spatial archive layer:

- static GitHub Pages compatible
- no WebGL dependency
- SEO, filters, lightbox, cookie consent and Formspree form preserved
- image panels arranged in depth using CSS perspective
- slow scroll-based depth motion
- mobile fallback to a clean single-column archive
- `prefers-reduced-motion` respected
- footer control: `Reduce motion` / `Enable motion`
- spatial preference saved in `localStorage` under `traceArchiveSpatialReduced`

## Spatial archive refinement

The first experimental 3D layout has been replaced with a controlled gallery-wall version.

Changes:
- removed floating / overlapping panel effect
- removed strong rotation and deep perspective
- restored a stable readable archive rhythm
- preserved a subtle sense of depth through hover / interaction only
- kept filters, lightbox, cookie consent, analytics-after-consent and Formspree form
- kept mobile layout clean and single-column
- kept reduced-motion support and footer motion control

## Maintenance update (2026-11-26)

- domain metadata aligned to `https://ravenolisaro.com/` (canonical, Open Graph, Twitter, JSON-LD, sitemap, robots, manifest)
- personal email removed from the page and from JSON-LD; contact goes through the forms
- new **Prints & licensing** section and nav link
- lightbox: focus moves to the close button on open, returns to the trigger on close, Tab is kept inside the dialog
- removed 58 unreferenced duplicate JPGs and misnamed icon copies from the repository root
