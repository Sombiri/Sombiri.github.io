# Projects page: approved direction and short text

Preserve the owner's existing real project logos and visuals. This file is content guidance, not a replacement for complete Jekyll `_pages/projects.md`; keep Liquid image includes and link conventions. Keep the original visuals for UNACORM, DNAsmart, MetaMP and CAPT. The ActionCue screenshot and WASSA treemap figure are now provided as owner-sourced image assets under `assets/`; use them in their formerly empty visual slots, without inventing new imagery. GeAnnotate still needs a figure grounded in its private documentation; do not expose its repository. See `content/project_figure_sources.md` for provenance, credits and exact image names.

# Projects

Selected research software, computational methods, and collaborative research.

## Featured Projects

### ActionCue
**How should uncertainty influence human oversight?**

ActionCue makes visible how multiple uncertainty conditions are combined into an oversight response. It shows the reasoning behind that response without making the underlying domain decision.

**My contribution:** Research framework, interaction design, and visualization implementation.

Paper: https://arxiv.org/abs/2608.16428

### UNACORM
**How can DNA data-storage codecs be compared fairly?**

UNACORM provides a unified environment for benchmarking DNA storage codecs. It supports reproducible evaluation and reveals trade-offs across performance, reliability, and efficiency.

**My contribution:** Application and UX co-design, experimental evaluation, validation, and coordination of codec implementations.

Preprint: https://arxiv.org/abs/2608.09673

### DNAsmart
**How do evaluation criteria change the ranking of DNA data-storage systems?**

DNAsmart is an interactive visual-analytics tool for comparing DNA data-storage systems using multiple attributes. Users can adjust criteria and their weights to explore how rankings change.

**My contribution:** Research conceptualization, software implementation, visualization design, and expert evaluation.

Paper: https://doi.org/10.1016/j.csbj.2023.02.016
Code: https://github.com/Sombiri/DNAsmart

## Other Research Software

### CAPT - Context-Aware Phylogenetic Trees

An interactive tool linking evolutionary trees with taxonomic hierarchies to support the exploration and validation of biological classifications.

**My contribution:** Interface improvements and online implementation. Do not claim implementation of the core CAPT framework.

Paper: https://doi.org/10.3389/fgene.2022.891240
Code: https://github.com/ghattab/CAPT

### GeAnnotate

A computational pipeline developed to address incomplete gene annotations in the cassava genome.

**My contribution:** Pipeline design and implementation.

Private source repository: do not link or quote it publicly. If a visual is needed, prepare a simple workflow illustration after inspecting documentation locally. Present it for review before using it.

## Collaborative Research

### MetaMP

A platform for comparing membrane-protein annotations across databases, identifying disagreements, and supporting reproducible benchmarking and expert review.

**My contribution:** Benchmark interpretation, critical review, and manuscript review/editing. Do not claim to have developed the classifier or platform software.

Paper: https://doi.org/10.34133/csbj.0165

### Hierarchical Text Clustering and Sentiment Analysis

A study of German public discourse on face masks during COVID-19, examining sentiment patterns across topics and subtopics.

**My contribution:** Analysis of research outputs and visualizations supporting interpretation. Do not claim to have trained the sentiment model.

Paper: https://aclanthology.org/2024.wassa-1.13/
Visual: use the supplied genuine treemap excerpt from the published paper (Figure 3, May-August 2020) with a visible source credit: `assets/Sentiment_Figure3_treemap_detail_card.png`. Original full figure: `assets/Sentiment_Figure3_treemaps_full.png`. Do not label the excerpt as the whole annual analysis.

## Visual hierarchy

- Feature ActionCue, UNACORM and DNAsmart as the three prominent projects. Use the supplied ActionCue interface screenshot in its empty image slot and preserve the existing UNACORM and DNAsmart logos.
- Show CAPT and GeAnnotate more compactly as research software.
- Show MetaMP and the sentiment-analysis study under collaborative research, visually lighter than the featured software projects.
- Keep each description brief: research question, 1-2 sentences explaining the work, actual contribution, verified links.
- Use the site's current white/grey/blue styling and existing project-image conventions. Do not add decorative animations or make the Projects page a second interactive Research page.
- Do not insert FlowMDP or the unpublished AI/AMR preliminary experiments at this stage.
