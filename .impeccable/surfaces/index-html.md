---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface: index.html (the compressor tool)

Mode: Operate. Audience: anyone shrinking a PDF to fit an upload or email limit, often non-technical. Task: choose PDF, choose size, download. Constraints: single static HTML file, no build, engine (pdf-lib + pdf.js) unchanged, everything client-side.

## Direction contract

THESIS: The category standard played straight at the craft of iLovePDF, Smallpdf and Squoosh: one centered card, one path, nothing else competing. Refuses the incumbent "studio" dashboard: stat tiles, telemetry log, jargon strategies, auto-loaded fake document.

OWN-WORLD: Cool grey ground #f3f4f6, white rounded cards (12-16px) with soft offset shadows, ink #111827, secondary #4b5563, one blue #2563eb for action and selection, green for "fits", amber for "could not reach". System UI sans, tabular figures for sizes. 2px-stroke line icons drawn in SVG.

STORY: The visitor sees it is free and private, drops a PDF, picks a size from presets or types one, presses Compress, sees before and after sizes with a clear fits / does-not-fit verdict, downloads. Optional: compare a page before and after, Squoosh style.

FIRST VIEWPORT: Slim header (name left, GitHub link right). Centered H1 "Compress a PDF to an exact size" plus one sub line. Below, the card: a large dashed drop area with a blue "Choose PDF" button as the primary action and "Your file never leaves this device". Under the card, three numbered how-it-works steps in one line.

FORM: canon (the category standard, chosen by the user over the roll); benchmarks iLovePDF, Smallpdf, Squoosh. seed:5906fad8d6b51854

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
