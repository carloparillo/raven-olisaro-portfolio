# Raven Olisaro — The Trace Archive

Static GitHub Pages package for **The Trace Archive**, designed as a coherent photographic project rather than a generic portfolio.

## Main refinements in this package

- stronger curatorial positioning in the hero and archive introduction
- dedicated **Project Grammar** section to make the photographic direction explicit (merged with the Grammar / Direction section in v6)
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
4. Gallery: 33 works in `assets/images/` (numbering 01–38; 07, 11, 18, 21 and 37 are not used), each with a `-thumb.jpg`. Icons are in `assets/icons/`; only `favicon.ico` is kept at the root.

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

## Curatorial revision (2026-11-27)

- gallery re-ordered by editorial evaluation (composition, light, moment, technique, coherence): strongest images first
- cover (hero, Open Graph, Twitter) changed to `01-threshold-green.jpg`
- removed the two weakest images: `37-small-departure` and `21-venus` (files and thumbnails)
- archive count corrected to 33 (it previously read 38); intro, sequence and filter texts rewritten to match the new order
- JSON-LD image list updated to the first ten images of the sequence

## Curatorial revision v4 (2026-11-27)

- selection threshold applied to the whole archive: only works scoring 7.5 or above on the editorial evaluation remain (10 existing works kept, 9 new works added, 19 in total)
- new cover (hero, Open Graph, Twitter): `39-crescent-hour.jpg`
- new works: `39-crescent-hour`, `40-two-lakes`, `41-the-reader`, `42-wet-square`, `43-stone-frame`, `44-stepping-stones`, `45-clearing`, `46-steam-and-shadows`, `47-enclosure` (2048 px on the long edge, thumbnails up to 900 px, metadata stripped)
- removed 23 works below the threshold (files and thumbnails): 02, 03, 04, 05, 08, 09, 12, 14, 15, 16, 17, 19, 20, 22, 25, 26, 29, 30, 31, 32, 33, 34, 36
- archive count set to 19; intro, sequence, filter and category texts rewritten to match the new set
- the two secondary images that pointed to removed works (project direction panel, sequence card) now use `38-arc-light` and `13-blue-fog`
- JSON-LD image list updated to the first ten images of the new sequence

## Curatorial revision v5 (2026-11-27)

- eight new works scoring 7.5 or above added and ranked among the existing ones: `48-violet-wall`, `49-frame-in-the-fog`, `50-closed-line`, `51-road-to-the-light`, `52-oval-stair`, `53-tower-through-the-alley`, `54-snorkel-room`, `55-glass-wolf` (2048 px on the long edge, thumbnails up to 900 px, sRGB, metadata stripped)
- cover unchanged: `39-crescent-hour.jpg` still ranks first
- archive count set to 27; filter, category and sequence texts adjusted
- JSON-LD image list updated to the first ten images of the new sequence
- no file removed in this revision

## Curatorial revision v6 (2026-11-28)

- no work added, removed or re-ranked: 27 works, same order, cover unchanged (`39-crescent-hour.jpg`); image files are the ones received in v5
- lightbox: previous/next buttons, left/right arrow keys, swipe, `NN / NN` counter that follows the active filter and the ranking, `aria-modal`, background made inert while open, neighbour preloading
- filters: `aria-pressed` state, dynamic counter ("27 selected works" / "7 of 27 works"), shareable state in the URL (`?category=places`)
- removed the dead "spatial" depth code (scroll listener and CSS layers overridden by `!important`); gallery CSS consolidated in one block without `!important`; the wall layout is visually unchanged
- hero image: explicit width/height, `fetchpriority="high"`, `decoding="async"`
- metadata: `og:image:width/height/type`, `og:site_name`, `twitter:image:alt`, `color-scheme`
- contrast: `--dim` raised from `#7a7468` (about 4.1:1) to `#8f897c` (at least 4.8:1 on the page backgrounds)
- skip link, focus outlines on links, `scroll-margin-top` for the fixed header, reduced-motion respects smooth scroll
- both forms carry a short privacy note (Formspree); wording to be validated by the owner
- reading note above the wall rewritten (the previous "spatial reading" text was stale)
- `sitemap.xml`: `lastmod` 2026-11-28 and the 27 full-size images listed
- icons: `apple-touch-icon.png` and the other icons are in `assets/icons/`; a copy of `favicon.ico` and of the logo stays in the root
- not changed on purpose: cookie banner and consent logic, Google Analytics ID, Formspree endpoint, CNAME, JSON-LD (first ten images), cookie rejection after acceptance does not unload an already-loaded GA (open item)

## Curatorial revision v6 (2026-11-28)

- no work added, removed or re-ranked: 27 works, same order, cover unchanged (`39-crescent-hour.jpg`); image files are the ones received in v5
- lightbox: previous/next buttons, left/right arrow keys, swipe, `NN / NN` counter that follows the active filter and the ranking, `aria-modal`, background made inert while open, neighbour preloading
- filters: `aria-pressed` state, dynamic counter ("27 selected works" / "7 of 27 works"), shareable state in the URL (`?category=places`)
- removed the dead "spatial" depth code (scroll listener and CSS layers overridden by `!important`); gallery CSS consolidated in one block without `!important`; the wall layout is visually unchanged
- hero image: explicit width/height, `fetchpriority="high"`, `decoding="async"`
- metadata: `og:image:width/height/type`, `og:site_name`, `twitter:image:alt`, `color-scheme`
- contrast: `--dim` raised from `#7a7468` (about 4.1:1) to `#8f897c` (at least 4.8:1 on the page backgrounds)
- skip link, focus outlines on links, `scroll-margin-top` for the fixed header, reduced-motion respects smooth scroll
- both forms carry a short privacy note (Formspree); wording to be validated by the owner
- reading note above the wall rewritten (the previous "spatial reading" text was stale)
- `sitemap.xml`: `lastmod` 2026-11-28 and the 27 full-size images listed
- icons: `apple-touch-icon.png` and the other icons are in `assets/icons/`; a copy of `favicon.ico` and of the logo stays in the root
- not changed on purpose: cookie banner and consent logic, Google Analytics ID, Formspree endpoint, CNAME, JSON-LD (first ten images), cookie rejection after acceptance does not unload an already-loaded GA (open item)

## Curatorial revision v6 (2026-11-28)

- no work added, removed or re-ranked: 27 works, same order, cover unchanged (`39-crescent-hour.jpg`); image files are the ones received in v5
- lightbox: previous/next buttons, left/right arrow keys, swipe, `NN / NN` counter that follows the active filter and the ranking, `aria-modal`, background made inert while open, neighbour preloading
- filters: `aria-pressed` state, dynamic counter ("27 selected works" / "7 of 27 works"), shareable state in the URL (`?category=places`)
- removed the dead "spatial" depth code (scroll listener and CSS layers overridden by `!important`); gallery CSS consolidated in one block without `!important`; the wall layout is visually unchanged
- hero image: explicit width/height, `fetchpriority="high"`, `decoding="async"`
- metadata: `og:image:width/height/type`, `og:site_name`, `twitter:image:alt`, `color-scheme`
- contrast: `--dim` raised from `#7a7468` (about 4.1:1) to `#8f897c` (at least 4.8:1 on the page backgrounds)
- skip link, focus outlines on links, `scroll-margin-top` for the fixed header, reduced-motion respects smooth scroll
- both forms carry a short privacy note (Formspree); wording to be validated by the owner
- reading note above the wall rewritten (the previous "spatial reading" text was stale)
- `sitemap.xml`: `lastmod` 2026-11-28 and the 27 full-size images listed
- icons: `apple-touch-icon.png` and the other icons are in `assets/icons/`; a copy of `favicon.ico` and of the logo stays in the root
- not changed on purpose: cookie banner and consent logic, Google Analytics ID, Formspree endpoint, CNAME, JSON-LD (first ten images), cookie rejection after acceptance does not unload an already-loaded GA (open item)

## Curatorial revision v6 (2026-11-28)

- no work added, removed or re-ranked: 27 works, same order, cover unchanged (`39-crescent-hour.jpg`); image files are the ones received in v5
- lightbox: previous/next buttons, left/right arrow keys, swipe, `NN / NN` counter that follows the active filter and the ranking, `aria-modal`, background made inert while open, neighbour preloading
- filters: `aria-pressed` state, dynamic counter ("27 selected works" / "7 of 27 works"), shareable state in the URL (`?category=places`)
- removed the dead "spatial" depth code (scroll listener and CSS layers overridden by `!important`); gallery CSS consolidated in one block without `!important`; the wall layout is visually unchanged
- hero image: explicit width/height, `fetchpriority="high"`, `decoding="async"`
- metadata: `og:image:width/height/type`, `og:site_name`, `twitter:image:alt`, `color-scheme`
- contrast: `--dim` raised from `#7a7468` (about 4.1:1) to `#8f897c` (at least 4.8:1 on the page backgrounds)
- skip link, focus outlines on links, `scroll-margin-top` for the fixed header, reduced-motion respects smooth scroll
- both forms carry a short privacy note (Formspree); wording to be validated by the owner
- the two redundant grammar sections are merged into one ("Project grammar", after the archive): the four text-only cards are removed, their ideas live on in the direction text, the sequence cards and the hero notes; the archive now follows the hero directly
- reading note above the wall rewritten (the previous "spatial reading" text was stale)
- `sitemap.xml`: `lastmod` 2026-11-28 and the 27 full-size images listed
- icons: `apple-touch-icon.png` and the other icons are in `assets/icons/`; a copy of `favicon.ico` and of the logo stays in the root
- not changed on purpose: cookie banner and consent logic, Google Analytics ID, Formspree endpoint, CNAME, JSON-LD (first ten images), cookie rejection after acceptance does not unload an already-loaded GA (open item)

