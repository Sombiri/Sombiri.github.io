# Publications: minimal, factual corrections only

The site already has 10 publication records in _publications/*.md and a clean year-based page rendered by _pages/publications.md. Keep every record and its author list, year grouping, and publication title. Do NOT fabricate new papers or treat work in preparation as published.

1. In _publications/2026_actioncue.md add:
   link: "https://arxiv.org/abs/2608.16428"
   link_label: "Preprint"
   Keep the existing workshop venue and accepted status as bibliography metadata, but do not add this status into experience/project prose. Keep the existing permalink unchanged.

2. In the 2021 3'-Tag RNA-Sequencing record, distinguish the output type with a short visible notation: "Conference abstract / oral presentation". The EMBnet.journal source categorizes it under Oral Presentations. Use an optional metadata key such as publication_type and render it only when present; do not repurpose journal name or invent extra pages/volume details. Source: https://journal.embnet.org/index.php/embnetjournal/article/view/968

3. Keep UNACORM under review at Advanced Science, and its existing arXiv preprint link. Do not call it a published Advanced Science journal article.

4. Preserve the existing 2026 iScience and CSBJ records as published articles. Preserve names as recorded: Chisom Anyabolu on newer work, Chisom Ezekannagha on older papers. Keep prominent name styling.

5. No need to add article graphics, search/filter interfaces, cards, or new year sections. The existing ordering, headings and scoped _sass/_publications.scss are adequate. Fix link labels only if inconsistencies are identified in the actual Jekyll build.

6. The live page was inspected via its .publications markup: ActionCue appears ONCE. Do not attempt to remove an imagined duplicate introduced by a text extractor.

7. If updating the author's researcher links, do it as a separate site-wide footer/sidebar change and test every external URL.
