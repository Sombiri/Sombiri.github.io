# Genuine research image assets for Projects page (v3)

These figures were extracted from project presentations that the website owner previously uploaded into this ChatGPT project. They are user-supplied research assets, not stock or generated illustrations. They are for the existing `Sombiri.github.io` academic website.

## ActionCue

Recommended project-card visual: `assets/ActionCue_interface_from_owner_slide.png` (1624x1332 PNG). Extracted without recoloring from embedded `ppt/media/image1.png` in `ZKI-PH5_AnyaboluC_ActionCue(2).pptx`. The screenshot shows a synthetic healthcare example: a missing oxygen-saturation input and a threshold-crossing uncertainty interval, which lead to the primary oversight cue COMPLETE at mandatory force. The screenshot is a research prototype, not an operational hospital product.

Suggested website destination: `images/software/actioncue-interface.png`. Suggested include: `{% include project-visual.html name="ActionCue" image="/images/software/actioncue-interface.png" alt="ActionCue prototype showing two uncertainty conditions, precedence checks, and the COMPLETE oversight cue at mandatory force" %}`. Do not mark it as `kind="logo"` (it's a screenshot).

Optional secondary visual: `assets/ActionCue_comparison_diagram_from_owner_slide.png` (719x190 PNG), a two-panel comparison of score-only/interval/ActionCue and precedence-to-oversight-flow. Extracted from embedded `ppt/media/image-1-1.png` of `ActionCue_research_highlight_public_health.pptx`. Because it is very wide and has fine text, it is less suitable as a thumbnail in a narrow three-column project grid; it is better suited to a wider project detail page or an expanded figure view if one is eventually created. Do not invent new wording or claim a completed human evaluation.

Paper link: https://arxiv.org/abs/2608.16428

## Hierarchical Text Clustering and Sentiment Analysis (WASSA 2024)

Recommended project-card visual: `assets/Sentiment_Figure3_treemap_detail_card.png` (620x460 PNG). This image uses only the central May-August (second quadrimester) treemap panel of Figure 3 and the original accompanying sentiment-color legend. The image is an excerpt, NOT a new analysis or figure for all of 2020. Content is not recolored or reinterpreted. The excerpt was produced from the full, original Figure 3 image `assets/Sentiment_Figure3_treemaps_full.png` (1249x448 PNG), which itself was embedded as `ppt/media/image1.png` in the owner-provided presentation `ZKI-PH5_AnyaboluC_UNACORM.pptx` (slide 1, the WASSA study). Full paper: https://aclanthology.org/2024.wassa-1.13/ .

Suggested website destination: `images/software/sentiment-treemap-figure3-detail.png`. Suggested include: `{% include project-visual.html name="Hierarchical Text Clustering and Sentiment Analysis" image="/images/software/sentiment-treemap-figure3-detail.png" alt="Treemap excerpt of hierarchical clusters about mask-policy demonstrations in May to August 2020; nested rectangles show subtopics and purple-to-green colors encode sentiment" %}`.

Suggested visible source credit: `Treemap excerpt from Figure 3, Wehrli et al. (WASSA 2024).` with a link to the paper. If opening the image to show the whole figure, use `Sentiment_Figure3_treemaps_full.png` and caption it `Figure 3: Topic and subtopic sentiment over three quadrimesters of 2020.` Do not treat the excerpt as a complete reproduction of Figure 3. Always preserve the color legend since it explains what the colors represent. This is a treemap (nested rectangles), not a conventional branching tree or dendrogram.

The owner's individual contributions to the WASSA project were analysis/interpretation and visualization; do not imply she trained the sentiment classifier.

## Remaining visual gap: GeAnnotate

The cassava annotation pipeline's code and documentation are private. Do not show a generic DNA image, infer the stages of the pipeline, or publish private material. Leave a neutral visual placeholder until the owner reviews a diagram based on the original documentation.

## General guidance

Use the existing image include and CSS in the Jekyll repository, preserve the live blue theme around the image, but do not recolor research figures, source-logo assets or the sentiment score. Use image `object-fit: contain` and accessible alt. Do not crop these bundled ready-to-use card images further. Check image readability in the actual site at phone and desktop widths. Preserve project contributor roles and keep the final site private until owner approves deployment.
