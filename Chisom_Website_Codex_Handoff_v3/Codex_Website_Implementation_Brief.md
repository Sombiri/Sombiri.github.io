# Codex implementation handoff: Chisom Anyabolu academic website

Repository: https://github.com/Sombiri/Sombiri.github.io
Current site: https://sombiri.github.io/
Target branch at time of audit: master
Handoff date: 2026-10-28 (v3: embedded CV viewer and approved-source ActionCue/sentiment visuals)

## Goal and scope

Implement the website improvements that the site owner has approved during an extended content and design review. This is an UPDATE to the existing AcademicPages / Minimal Mistakes-derived Jekyll website, NOT a rewrite or a new site framework.

Keep the existing five navigation destinations and URLs:

- Home: `/`
- Research: `/research/`
- Projects: `/projects/`
- Publications: `/publications/`
- CV: `/cv/`

Work in a new branch, inspect the current code before editing, build and test locally, and present a diff and screenshots for approval. Do not push, publish or merge without an explicit request.

The site owner prioritizes substantive scientific accuracy, readable short prose, clean visual communication, and her existing blue website theme. She explicitly rejected the research sidebar/tab layout and favours the ORIGINAL four-node connected research map. She also rejected replacing existing project logos with paper screenshots. These are firm design decisions, not suggestions for further brainstorming.

## Included reference files (read all before editing)

- `content/about.md`: exact approved homepage text and preserved Jekyll front matter.
- `content/cv.md`: proposed CV-page body with embedded PDF viewer, opening/download links, and preserved front matter.
- `content/projects_copy.md`: concise project descriptions, grouping, contribution and image policy.
- `content/publications_checks.md`: minimal publication metadata fixes.
- `design/research-map-original-blue.html`: WORKING STANDALONE DESIGN REFERENCE, not a page template.
- `design/Research_Map_Original_Blue_Constraints.md`: detailed interaction, visual and responsive constraints.
- `design/research-map-blue-desktop.png` and `design/research-map-blue-mobile.png`: approved direction for visual comparison.
- `assets/Chisom_Anyabolu_CV_Current.pdf`: updated 3-page academic master CV to serve at the existing stable CV PDF URL.
- `assets/ActionCue_interface_from_owner_slide.png`: genuine ActionCue interface screenshot extracted from the owner's earlier `ZKI-PH5_AnyaboluC_ActionCue(2).pptx`; recommended Projects-card image.
- `assets/ActionCue_comparison_diagram_from_owner_slide.png`: genuine two-part score-only/interval/ActionCue versus oversight-flow diagram extracted from the owner's earlier `ActionCue_research_highlight_public_health.pptx`; optional wider project-detail image, not a logo.
- `assets/Sentiment_Figure3_treemap_detail_card.png`: focused excerpt from the owner's presentation copy of published WASSA 2024 Figure 3 (the May-August 2020 treemap, retaining the paper's original color legend); recommended for the compact card.
- `assets/Sentiment_Figure3_treemaps_full.png`: the full three-period treemap figure as extracted from the owner's slide; retain for the original context and link/open-full if practical.
- `design/ActionCue_and_Sentiment_Visuals_Preview.png`: editorial comparison of these two projects' figure options.
- `content/project_figure_sources.md`: image provenance, proposed alt text, caption/credit and exact copy targets.

## Repo files to inspect before changes

These are verified current paths as of this handoff:

```
_pages/about.md
_pages/research.md
_pages/projects.md
_pages/publications.md
_pages/cv.md
_publications/*.md
_includes/project-visual.html
_includes/publication-entry.html
_includes/publication-details.html
_includes/author-profile.html
_sass/_research-pages.scss
_sass/_publications.scss
_sass/_variables.scss
assets/css/main.scss
_data/navigation.yml
_config.yml
files/pdf/Chisom_Anyabolu_CV_Current.pdf
images/software/
```

Current site palette is defined in `_sass/_variables.scss`:
- `$info-color: #52adc8`, and `$link-color: $info-color`
- `$gray: #7a8288`
- white background, system sans-serif text

For the research map, `#52ADC8` is the blue accent. Use the darker `#17627A` for legible small accent text, `#EAF6FA` for restrained selection fill, `#A0D3E0` for inactive connectors. Avoid green or purple accents. Do not modify the global theme or typography.

## Task 1 - Home / About Me

Replace the body prose of `_pages/about.md` with the content from `content/about.md`. Preserve the exact approved wording, header, author profile, links and redirects. Do not add a large marketing slogan, generic AI keywords, biography timeline, personal mission statement or research bullet list. Keep the simple academic page layout.

The approved opening is: "I am a computer scientist and postdoctoral researcher at the Robert Koch Institute..." The four paragraphs conclude with her background in computational biology, scientific software development and data visualization. Do not reinsert the older prose about every career stage.

## Task 2 - Research page: preserve the ORIGINAL connected map

Source Jekyll page: `_pages/research.md` (currently layout: archive, permalink: /research/, author_profile: true).

The reference is `design/research-map-original-blue.html`, together with `design/Research_Map_Original_Blue_Constraints.md`.

Required appearance and behaviour:
- Short introductory text, not multi-paragraph CV-like sections.
- Prominent question: "What shapes a scientific conclusion?"
- Central hub: "What does a result depend on?"
- Four connected cards in the original 2-by-2 surrounding map:
  1. Evidence & assumptions
  2. Evaluation & reliability
  3. Visual analytics & oversight
  4. Computational biology
- Four visible curved or straight connecting lines to the central hub.
- When the visitor clicks or keyboard-selects a card, it becomes highlighted, its connector becomes highlighted, and the SMALL description BELOW THE MAP changes.
- The below-map description contains a specific scientific question and 1-2 short explanatory sentences, with grounded examples.
- No left-hand tab rail, right-hand explanation panel, secondary dashboard, additional animations, large walls of text, chronological job summaries, or invented project content.
- Preserve the central question on phones; reorganize card placement responsively without hiding the hub or letting lines overlap text.

Integration requirements:
- Extract a component from the reference. Do NOT inject its full `<!doctype>`, `<html>`, `<head>`, `<body>`, prototype header, navigation, or global CSS into Jekyll.
- A scoped include such as `_includes/research-map.html`, scoped styles in `_sass/_research-pages.scss`, and a small page-specific JS file are suitable. This is a technical suggestion, not a requirement for new dependencies.
- Keep existing Jekyll layout, sidebar, footer and site navigation.
- Make cards true buttons with visible focus and active/pressed states, accessible labels, and reduced-motion support.
- The map must be useful without JavaScript: at minimum show the default detail and all theme labels. A small `noscript` fallback is acceptable.
- Use stable relative URLs for any project links, and test at desktop, 900px, approximately 700px page-content width, and 375px mobile.

## Task 3 - Projects page: revised hierarchy, EXISTING LOGOS

Source: `_pages/projects.md` and `_includes/project-visual.html`.

Follow `content/projects_copy.md` for short, content-correct descriptions. The page should remain readable in seconds and distinguish individual software development from collaborative participation.

Three groups:

1. Featured Projects: ActionCue, UNACORM, DNAsmart (prominent visual hierarchy; a three-column grid only if space permits, otherwise responsive stack).
2. Other Research Software: CAPT and GeAnnotate (shorter, compact treatment).
3. Collaborative Research: MetaMP and Hierarchical Text Clustering and Sentiment Analysis (small, clearly credited collaborative entries).

Image policy is critical:
- KEEP the existing real logos/images, including `images/software/unacorm.png`, `dnasmart.webp`, `metamp.png`, and `capt.png` or whichever existing variant is currently in use.
- The owner wants the existing logos, NOT paper screenshots substituted for them.
- ActionCue is NO LONGER an unresolved image placeholder. The owner has explicitly asked us to reuse the existing ActionCue figure from this project. Use the genuine prototype screenshot supplied as `assets/ActionCue_interface_from_owner_slide.png` (recommended) as the ActionCue project visual; the owner's genuine original two-panel overview figure, `assets/ActionCue_comparison_diagram_from_owner_slide.png`, is also included for review. For the compact three-featured-project layout, the screenshot is easier to read because the diagram is unusually wide. If there is an existing established ActionCue logo in the live repo, do not delete it; evaluate its placement and preserve it where appropriate. Do not fabricate a new visual.
- Hierarchical Text Clustering and Sentiment Analysis is NO LONGER a missing-figure placeholder. The published treemap has been located inside the owner's earlier presentation. Use `assets/Sentiment_Figure3_treemap_detail_card.png` as the readable overview-card visual, copied to the site's `images/software/` directory. It is a crop of the MIDDLE panel of Figure 3 in Wehrli et al., WASSA 2024, with the unmodified sentiment-scale legend. Clearly caption it as a Figure 3 excerpt; link to the paper and optionally the full extracted Figure 3. See `content/project_figure_sources.md` for exact provenance, alt, caption and destination. Keep the full source image unchanged; do not claim this cropped panel is all of Figure 3 or the entire year. The publication is https://aclanthology.org/2024.wassa-1.13/ .
- For GeAnnotate, prefer a scientific diagram grounded in the actual pipeline workflow, but only after inspecting accessible owner-provided documentation. The code is private and must not be exposed or linked on the public site. If actual source material is not available, keep a placeholder rather than guessing.
- Do not replace other existing assets and do not add decorative illustrations.

Accurate contribution guardrails:
- ActionCue: owner conceptualized and implemented the framework and interactive visualization.
- UNACORM: co-design, evaluation and validation, coordination of codec implementations; not sole developer of all codecs.
- DNAsmart: owner conceptualized and implemented visual-analytics tool and conducted expert evaluation.
- CAPT: owner improved interface and implemented online version; core original framework was developed by a collaborator.
- GeAnnotate: owner developed genome-annotation pipeline; code and docs in private repo.
- MetaMP: scientific review, benchmark interpretation, writing/review; NOT software or classifier author.
- Sentiment study: results analysis and visualization; NOT model implementation.

No FlowMDP manuscript, no public link to the private GeAnnotate repository, and no prematurely published preliminary AI study. Use the current website's blue and restrained white/grey card styling. Avoid more interactivity on Projects.

## Task 4 - Publications: minimal factual edits ONLY

Source: `_pages/publications.md` plus records in `_publications/` and display partials.

Use `content/publications_checks.md` for exact edits. The verified live page shows TEN existing records and exactly ONE ActionCue entry. Maintain existing year grouping, author lists, link styles and bibliography layout.

Required:
- Add `link: "https://arxiv.org/abs/2608.16428"` and `link_label: "Preprint"` to `_publications/2026_actioncue.md` so the user can reach the paper, not just its internal detail page.
- Distinguish the 2021 3'-Tag RNA-Sequencing record as an EMBnet.journal oral-presentation/conference abstract. A conditional `publication_type` metadata field, rendered by `_includes/publication-details.html`, is a minimal solution; do not alter venue citation text.
- Keep UNACORM as under review at Advanced Science with its arXiv preprint link; manuscript has received reviewer comments but is NOT yet published in that journal.
- Keep iScience and MetaMP published entries and all earlier article references.
- Preserve historical publication name Chisom Ezekannagha and current name Chisom Anyabolu as recorded; bold the user's name as the current theme does.
- Do NOT add graphics, cards, filters, auto summaries, missing manuscript claims, or artificial publication categories.
- No duplicate-removal changes needed: the current rendered DOM contains a single ActionCue item.

## Task 5 - CV page: INLINE PDF VIEWER + opening and download options

Source: `_pages/cv.md` and `files/pdf/Chisom_Anyabolu_CV_Current.pdf`.

The site owner explicitly wants the academic CV to be **readable directly on `/cv/`**, without requiring a download. This overrides the earlier download-only instruction. Preserve the existing site layout and add an embedded viewer, not a new CV component/system.

- Use `content/cv.md` as the source for the page body. It includes a native PDF `<iframe>` below two links: **"Open CV in a new tab"** and **"Download academic CV (PDF)"**.
- Copy `assets/Chisom_Anyabolu_CV_Current.pdf` over the existing website PDF at `files/pdf/Chisom_Anyabolu_CV_Current.pdf`. This is the site owner's approved three-page academic master CV version 3. Do not regenerate, rewrite, or change dates in the PDF.
- All three access paths (embedded viewer, new-tab link and download link) MUST reference the same stable URL: `/files/pdf/Chisom_Anyabolu_CV_Current.pdf`.
- Keep the existing `/cv/` permalink, `/resume` redirect, site header and author-profile sidebar.
- Keep the iframe within the current page's content width and scale it responsively. Use only minimal **scoped** CSS, e.g. `.cv-page__viewer` and `.cv-page__viewer iframe`, placed in the appropriate existing SCSS file. Suggested desktop height ~75-80vh with a usable minimum of 600px; on narrow screens reduce the height appropriately. Do not widen or restyle the whole site.
- Give the iframe a descriptive `title`. Preserve keyboard accessibility and browser-native zoom, page navigation and download controls. Do not invent a custom PDF viewer or import PDF.js or React.
- Mobile Safari and some other browsers may not display PDFs fully in an iframe. Keep the **open in new tab** and **download** links clearly visible ABOVE the embed as working fallbacks on every screen. Do not hide them behind the viewer or require PDF rendering before they appear.
- Test the viewer on desktop and mobile layout, and click both links. Confirm the PDF actually loads and is the current three-page document, not a stale cached copy. Check overflow, clipping and any unexpected Jekyll Markdown rendering artifacts.

## Task 6 - Small site-wide link fixes

The live site currently produces a malformed LinkedIn link, because:
- `_config.yml` has `author.linkedin: "https://www.linkedin.com/in/chisom-anyabolu"`.
- `_includes/author-profile.html` constructs `https://www.linkedin.com/in/{{ author.linkedin }}`.

Fix by storing the expected username (`chisom-anyabolu`) in the config, OR by making the include accept full absolute URLs consistently. Prefer the smallest compatible patch and inspect the existing external link conventions. Verify the final link is exactly `https://www.linkedin.com/in/chisom-anyabolu`.

Optionally normalize the X/Twitter username to remove the extra @ from its constructed URL if verified, but avoid unrelated sidebar restyling.

The site sidebar currently advertises an institutional RKI address; the new CV uses a personal Gmail address. Flag this for the owner's review rather than changing public contact details silently.

## Non-negotiable factual boundaries

- There was NO ML-based genomic-transcriptomic multi-omics integration at Marburg. No random-forest, SVM or multi-omics ML claims may be attributed to that role.
- FlowMDP has no manuscript yet; its repo is private/being made private. Do not present it as a publication or add a public code link.
- Preliminary neural-representation experiments and AMR-genomics feasibility work are research studies, not yet published results. Do not invent a grant award or journal citation.
- Do not call UNACORM a published Advanced Science article.
- Do not claim ownership of collaborators' core software implementations.
- Do not publish code, screenshots, internal diagrams, or documentation from private repos without explicit approval. The provided ActionCue slide graphics are owner-supplied figures for review, not extracts from a private repo; publish only after the final screenshot/site review is approved.

## Build, visual inspection and acceptance tests

Use the repository's README-specified Ruby/Bundler setup and run:

```
bundle install
bundle exec jekyll build --safe --trace
bundle exec jekyll doctor
bundle exec jekyll serve --safe --config _config.yml,_config.dev.yml
```

Check in the actual Jekyll layout (not the standalone map's browser tab):

1. Home: exact approved four paragraphs, functioning institutional hyperlinks; no duplicate headline or extra biography.
2. Research: original connected map, four clickable cards, matching selected line, BELOW-map text changes; 375px phone and intermediate content widths without clipping or sideways scroll; keyboard + no-JS fallback.
3. Projects: correct three groups and 7 project entries; existing UNACORM/DNAsmart/MetaMP/CAPT logos still used; genuine ActionCue project screenshot and a correctly attributed WASSA treemap excerpt now replace their placeholders; GeAnnotate may remain a placeholder pending private pipeline documentation; all contributions correctly represented.
4. Publications: all 10 entries and 5 year groups intact; working ActionCue preprint link; 2021 abstract type accurate; UNACORM marked under review; correct original author lists.
5. CV: original `/cv/` and `/resume` URLs work; the embedded PDF viewer displays the updated three-page CV; both **open in new tab** and **download** options work at the stable PDF URL; no stale version or mobile overflow.
6. Sidebar: LinkedIn, ORCID, GitHub, Scholar and email links resolve as expected; no unrelated template changes.
7. Test old public URLs and relative links, plus all external DOI/arXiv links as feasible.
8. Confirm no unintended changes under `_publications`, `_portfolio`, `_talks`, `_teaching`, project images, or generated `_site/` assets.
9. Prefer one scoped CSS adjustment over global colour overrides. Honour reduced-motion preferences. Do not add React, build-time dependencies or unrelated plugins.

Present a file-by-file change list, Git diff and screenshot previews (desktop + mobile Research and Projects, plus CV page) to the site owner. Ask for explicit approval before any commit/merge/publish. Do not treat "implement" as permission to deploy.

## Suggested work order

1. Inspect the current site, confirm branch state, document current screenshots.
2. Implement About and CV text, copy the approved CV PDF, fix LinkedIn link.
3. Integrate the original blue Research map inside the existing layout and test.
4. Reorganize Projects while preserving logos; add the two user-sourced figures described above and defer GeAnnotate illustration until the private workflow is checked.
5. Apply two minimal Publications metadata fixes.
6. Run all checks, inspect diffs and show previews for approval.

If any instructions conflict with the current code or available assets, preserve the agreed design decisions, document the uncertainty, and ask before making a substantive substitution.
