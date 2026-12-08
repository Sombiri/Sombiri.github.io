# Codex brief — Keep the original connected research map

## Goal
Use the **original connected-map concept** (`research-map-original-blue.html`) for the Research page of my existing website, `Sombiri/Sombiri.github.io`. The original layout and interactions are intentional. I explicitly **do not want** the later design with a left-hand theme menu and a large explanation panel on the right.

The page should remain short, visual and research-oriented. Work locally on a branch and show a preview before any commit/merge/publish.

## Preserve the concept exactly
- A short introduction and the heading **“What shapes a scientific conclusion?”**
- A **central oval hub**, **“What does a result depend on?”**
- Four research-theme cards arranged **around** the hub in a connected 2-by-2 map:
  1. Evidence & assumptions
  2. Evaluation & reliability
  3. Visual analytics & oversight
  4. Computational biology
- **Visible connecting lines** from the four cards to the centre.
- On selection, **the card and its connecting line are highlighted**, and the **compact explanation BELOW the map** changes. Do not move details into a side panel.
- Keep the content of each detail panel concise: the research question, 1–2 explanatory sentences, grounded examples. No CV-style career chronology, extra categories, or invented technical claims.
- Do not introduce more than one new visual feature without discussing it first. In particular, do not replace the radial/connected map with tabs, a sidebar, flowchart, dashboard or carousel.

## Match the existing site — verified from its SCSS
The live site is an AcademicPages/Minimal Mistakes-derived Jekyll site. The existing variables are defined in `_sass/_variables.scss`:
- `$info-color: #52adc8` and `$link-color: $info-color` — current blue-cyan link/accent
- `$gray: #7a8288` — neutral grey
- `$background-color: #fff` — white page
- Site-wide typeface is a system sans-serif stack

Use a **coherent blue-only palette**, not the original teal-green:
- `#52ADC8` for connector selection, small visual accents and borders
- `#17627A` for legible accent text and selected-state text (the brighter blue alone lacks sufficient contrast for small text on white)
- `#EAF6FA` for subtle active-card fill
- `#A0D3E0` for inactive connector lines
- `#203746` for the central hub and main text accents
- White / very pale blue background, soft grey-blue borders

Do not recolour the site globally; scope map styles to the Research page.

## Actual repository integration
- The current Research page is `_pages/research.md` (`layout: archive`, `author_profile: true`, `permalink: /research/`).
- The research-specific SCSS is `_sass/_research-pages.scss` imported by `assets/css/main.scss`.
- Implement the **map component only** (not the standalone prototype's `<!doctype html>`, header, navigation, global `body` CSS or duplicate `<main>`).
- Keep existing site navigation, profile sidebar, footer, publications, project URLs and site typography.
- Use a scoped Jekyll include (e.g. `_includes/research-map.html`) if helpful; write scoped SCSS and a small page-specific JavaScript asset. Reuse Jekyll base URLs for links.
- Watch the **content width** inside the AcademicPages layout. The central oval and cards must not overlap at intermediate widths. Use container-responsive rules: at narrower widths, retain the central question as a small hub above the four cards instead of hiding it.
- Keep keyboard-accessible buttons, clear focus/pressed states, and `prefers-reduced-motion` support. Map remains informative if JavaScript is disabled.
- No private GitHub repository URLs; do not invent research outputs or imply that DFG proposal funding was awarded. Do not reintroduce removed ML/multi-omics work at Marburg.

## Quality checks before presenting work for review
1. Run `bundle exec jekyll build --safe --trace` and `bundle exec jekyll doctor` in the repository; follow the Ruby/Bundler versions in README.
2. Inspect the result **within the existing Research page** at desktop, ~900px tablet, ~700px content width, and 375px mobile.
3. Test switching every card: active-card highlight, active connector line and correct detail text. Test keyboard operation and no-JS fallback.
4. Verify no sideways scrolling, hub/card overlap, clipped text or styles leaking into Projects/Publications.
5. Present desktop and mobile screenshots with a concise description of the changed files before committing or publishing.

The file `research-map-original-blue.html` is a **standalone visual/interaction reference**, not a replacement for the whole website template.
