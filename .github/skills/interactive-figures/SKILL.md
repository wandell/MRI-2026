---
name: interactive-figures
description: Use this when creating, modifying, embedding, or debugging client-side interactive figures, WebAssembly (qMRust) simulations, Canvas/WebGL explainers (such as prf-explainer), or Manim animations in Quarto book chapters.
---

# Interactive Figures, Explainers, and Animations in Quarto

## Summary

This book embeds dynamic scientific visualizations directly into chapters (e.g., `sig-03-t1-relaxation.qmd`, `sig-06-inversion-recovery.qmd`, and `vis-03-discovery-of-multiple-maps.qmd`). All interactive computation runs entirely in the reader's web browser without a server-side kernel, and pre-rendered animations play locally without external streaming dependencies.

## Guiding Principle: Standardize the *Wrapper*, Not the *Engine*

**Do NOT force all visualizations into a single rendering or computation technology, and do NOT refactor one contributor's engine into another's.**

Because this is a static Quarto book with no shared backend, different chapters can safely use different client-side engines without conflicting. Each engine is just static files served from `chapters/interactive/` (or `chapters/images/`).

- **Do NOT rewrite Canvas/WebGL explainers (like `prf-explainer`) into `qMRust` + Plotly:** Plotly cannot match 60 fps custom animations, direct canvas dragging/scrolling, log-polar warps, or 40k-vertex WebGL cortical meshes, and pure-JS analytical math (`erf` + `Float64Array`) already runs at 60 fps without a Rust build chain.
- **Do NOT rewrite `qMRust` + Plotly figures into hand-rolled Canvas/JS:** `qMRust` is a verified, maintained quantitative MRI library from qMRLab; re-implementing it in JS creates maintenance drift and makes it harder to pull future qMRLab mOOC modules.
- **DO standardize the Quarto book wrapper across every visualization:**
  1. Assets are vendored locally under `chapters/interactive/` (offline-capable, no CDN dependencies).
  2. Every visualization is modularized in `chapters/includes/fig-<topic>.qmd` and embedded inside a Quarto figure div (`:::: {#fig-...}`) for unified numbering, captions, and `@fig-*` cross-references.
  3. Every include wraps interactive/video content in `when-format="html"` and provides a clean `when-format="pdf"` fallback.
  4. Every external contribution is logged in `THIRD-PARTY-NOTICES.md` and cited in `references.bib`.

## Choosing the Right Visualization Pattern

| Pattern | Example / Origin | Best For | Runtime Dependencies | Interaction Model |
|---|---|---|---|---|
| **Observable JS (`{ojs}`) + Plot** | `ch07-fig-t1-recover.qmd` | Simple closed-form 1D equations | Built into Quarto | Reactive `viewof` sliders/inputs |
| **Rust/Wasm (`qMRust`) + Plotly.js** | `sig-06-inversion-recovery.qmd` (Mathieu Boudreau / qMRLab mOOC) | Heavy MRI physics/fitting solvers, standard 2D plots & slice heatmaps | `qmrust_wasm_bg.wasm` (~1.35 MB) + `plotly-cartesian.min.js` (~1.36 MB) | HTML form controls + precomputed LUTs |
| **Vanilla JS + 2D Canvas / Raw WebGL** | `prf-explainer` (David Linhardt) | Custom animated narratives, direct-manipulation scenes, 3D cortical surfaces/meshes | Zero external JS libraries (pure browser 2D Canvas + WebGL) | Direct manipulation (drag, scroll, scrub) and/or stepped phases |
| **Manim (Pre-rendered Video)** | 3Blue1Brown-style scripted animations (future) | Scripted geometric explanations (Bloch precession, $T_2$ dephasing, spin echoes, Fourier/$k$-space, slice selection) | None at runtime (compressed `.mp4`/`.webm` + static PNG poster) | Play, pause, scrub (non-interactive playback) |

---

## Architecture 1: WebAssembly (`qMRust`) + Plotly.js

1. **WebAssembly (Wasm)**: Heavy MRI signal equations and fitting calculations are written in Rust (`qMRust`) and compiled to WebAssembly (`.wasm`). The binary runs at near-native speed directly in the browser.
2. **JavaScript ("Glue" Layer)**:
   - Initializes the Wasm module.
   - Precomputes lookup tables (LUTs) when per-voxel Wasm calls would be too slow for interactive dragging.
   - Sets up UI listeners (sliders, numeric inputs, buttons), calls Wasm/LUT helpers, and updates Plotly.
3. **Plotly.js**: Vendored charting library (`chapters/interactive/plotly-cartesian.min.js`) for interactive 2D line and heatmap renderings with offline support.
4. **Quarto Includes**: Modularized in `chapters/includes/` (e.g., `fig-t1-equations.qmd`, `fig-qmrlab-demo.qmd`) and embedded into chapters using `{{< include "includes/fig-name.qmd" >}}`.
5. **Static Assets & Quarto Resources**: Assets live in `chapters/interactive/`. Because JavaScript loads `.wasm` files dynamically via runtime path strings, they must be registered in `_quarto.yml` under `project.resources`.

---

## Architecture 2: Vanilla Canvas / WebGL Explainers (`prf-explainer` Pattern)

External interactive explainers such as David Linhardt's `prf-explainer` use a zero-dependency vanilla JavaScript architecture that is well suited for rich pedagogical animations and 3D cortical visualizations:

1. **Zero External Runtime Libraries**: All 2D plots, timelines, and diagrams are drawn on HTML5 `<canvas>` (at `DPR = 2` for retina sharpness); 3D cortical surfaces (e.g., `fsaverage6` meshes with ~41k vertices) and real-time image warps use raw WebGL shaders rendered to offscreen canvases and blitted onto the scene's 2D canvas, with static-image fallbacks if WebGL is unavailable.
2. **Fast Pure-JS Analytical Math**: When the forward model admits a closed-form or low-cost expression (e.g., 1D `erf` Gaussian-bar overlap + `Float64Array` HRF convolution), pure JavaScript runs smoothly at 60 fps without needing a Rust/Wasm build chain.
3. **Offline-Exported `window.*` Data Bundles**: Real measurement datasets and cortical meshes are exported offline into plain `.js` files that attach to `window.*` (using quantized base64-encoded typed arrays for large meshes). Loading data as `<script>` tags rather than `fetch()` avoids CORS issues under `file://` and works seamlessly with standalone `embed-resources: true` HTML builds.
4. **Direct Manipulation**: Pointer events (`pointerdown` + `setPointerCapture`, `wheel`, `dblclick`) let readers drag receptive fields, adjust size, scrub timelines, or click candidate parameters directly on the canvas.

### Integrating a `reveal.js` Explainer into the Quarto Book

Explainers authored as Quarto `reveal.js` slide decks (like `prf-explainer`, which couples `js/prf.js` to `window.Reveal` slide/fragment events and a fixed 1920×1080 canvas coordinate space) can be integrated into the book in two ways:

- **Option A — Embedded / Linked Standalone Deck (Fastest, Preserves Choreography)**:
  - Place the self-contained rendered HTML deck (or its minimal asset folder) under `chapters/interactive/<explainer>/` (registered in `_quarto.yml` `project.resources`).
  - Embed it in a chapter inside a `when-format="html"` block using a responsive 16:9 `<iframe>` plus a direct "Open full-screen" link, and provide a static figure or descriptive fallback in `when-format="pdf"`.
  - **Best when** the click-by-click narrative, auto-animate transitions, and speaker notes are central to the pedagogy, or when rapid integration with zero refactoring risk is desired.
  - **Watch out for**: Large single-file bundles (e.g., ~10 MB with `embed-resources: true`) and institutional branding/trademarks (strip university logos not covered by the open license if rebuilding from source).

- **Option B — Decoupled Inline Book Figures (Best Native Book Experience)**:
  - Extract individual `<canvas>` scenes and their pure math/rendering functions into shared module(s) under `chapters/interactive/` and wrap each scene in a modular `chapters/includes/fig-<topic>.qmd` include.
  - **Decouple from `window.Reveal`**: Replace `Reveal` slide/fragment phase counters with explicit per-figure controls (step buttons, play/pause, sliders, or direct canvas interaction).
  - **Manage Animation Lifecycle**: Do not run unbounded `requestAnimationFrame` loops for all figures on a long chapter page; use `IntersectionObserver` to pause animations when a figure scrolls out of view.
  - **Responsive Sizing**: Render canvas backing stores at `DPR = 2` and scale display size with CSS (`width: 100%; height: auto; aspect-ratio: ...`), mapping pointer coordinates via `getBoundingClientRect()`.
  - **Image Assets**: Instead of `reveal.js` hidden DOM images (`data-src` lazy loading), load any canvas-composited images from `interactive/<explainer>/...` paths relative to the rendered book root.

---

## Architecture 3: Pre-Rendered Mathematical Animations (Manim)

Use **Manim** (Python, e.g., Manim Community) when the pedagogical goal is a short, polished, scripted geometric transformation with synchronized LaTeX equations—rather than live parameter exploration. Good candidates include 3D Bloch-sphere precession and rotating frames, $T_2$ dephasing and $180^\circ$ spin-echo refocusing, Fourier/$k$-space basis synthesis, and slice-selection gradients.

- **Keep source scripts out of the Quarto render path:** Store Python Manim scene scripts in `utility/` (or a companion repository like `teachmri`), and render clips offline so building the book never requires Python, FFmpeg, or LaTeX/Manim to be installed.
- **Commit only lightweight media outputs:** Export compressed `.mp4` or `.webm` clips alongside a crisp single-frame PNG poster/fallback image (using the book's `chNN-topic-description` naming convention).
- **Format conditioning:** Show `<video controls playsinline poster="...">` inside `when-format="html"` and display the static keyframe PNG inside `when-format="pdf"`.

---

## Authoring Rules & Patterns

### 1. HTML vs. PDF Format Conditioning
Interactive figures cannot run in PDF or print formats. Always wrap the include content in format-conditional blocks:

```qmd
::: {.content-visible when-format="html"}

<!-- HTML layout, Plotly divs, canvas scenes, or iframe here -->

:::

::: {.content-visible when-format="pdf"}
*Interactive figure — available in the HTML edition only.*
:::
```

### 2. Captions and Cross-References
- **Do NOT put captions inside the `.qmd` include file.** Placing a `<p class="caption">` or markdown caption inside the include will cause duplicate captions or broken numbering.
- **Always wrap the include in a Quarto figure div (`:::: {#fig-...}`) in the parent chapter file**:

```qmd
:::: {#fig-ch10-ti-contrast}
{{< include "includes/fig-qmrlab-demo.qmd" >}}

Left: longitudinal magnetization for three tissues... Right: the inversion-recovery image...
::::
```

### 3. Asset Paths in HTML and JavaScript
When referencing stylesheets, scripts, data bundles, or `.wasm` binaries inside an include file or script, use paths relative to the rendered book root (`interactive/...`), not `../interactive/` or `chapters/interactive/`:

```html
<link rel="stylesheet" href="interactive/figures.css">
<script src="interactive/plotly-cartesian.min.js"></script>
<script src="interactive/qmrust_wasm.js"></script>
```

```javascript
wasm_bindgen({ module_or_path: "interactive/qmrust_wasm_bg.wasm" })
```

### 4. Shared Asset Loading & Global Scope Protection
When multiple interactive figures appear on the same chapter page:
- `qmrust_wasm.js` declares `let wasm_bindgen` at the top level. Loading this file a second time on the same page triggers a JavaScript `SyntaxError` (redeclaration in global lexical scope) which will halt subsequent scripts.
- Only load shared libraries (`plotly-cartesian.min.js`, `qmrust_wasm.js`, `figures.css`, or shared `window.*` data files like `roadmap_data.js`) once per page, or share state through common helper modules like `chapters/interactive/ir-shared.js`.
- Wrap conventional `<script>` figure scripts in immediately invoked function expressions (IIFEs) `(function () { "use strict"; ... })();` to avoid polluting the global namespace. OJS chunks have a reactive dependency graph instead: use distinct, acyclic declarations rather than an IIFE with local variables.
- Namespace any `window.*` data globals and DOM element IDs per chapter/topic so multiple interactive modules never collide.

### 5. OJS Includes and Reactive Controls
- Keep OJS figures modular in shortcode includes by default. In Quarto 1.5.x, each included OJS fence can produce an `OJS block count mismatch` warning because source-line reporting is unreliable after expansion. The figure can still run, so normally accept this non-fatal warning; place the OJS fences directly in the consuming chapter only when accurate OJS source locations are more important than modular organization.
- Each `viewof` control must have a unique identifier. Defining `viewof t1` twice, for example, creates an invalid reactive definition rather than a replacement control.

---

## Step-by-Step Implementation Workflow

### For Wasm + Plotly Figures (`qMRust` pattern)
1. **Computation (Rust / Wasm)**: Implement or reuse MRI signal equations in Rust, compile with `wasm-pack build --target web --out-dir <output-dir>`, and place `.wasm` + loader `.js` in `chapters/interactive/`.
2. **UI & Shared Logic (JS & CSS)**: Put shared helpers in `chapters/interactive/<topic>-shared.js` and styles in `chapters/interactive/figures.css`.
3. **Figure Include (`chapters/includes/fig-<topic>.qmd`)**: Wrap HTML, Plotly target `<div>`s, and the IIFE orchestration script in format-conditional blocks.
4. **Quarto Configuration (`_quarto.yml`)**: Ensure `chapters/interactive/` is listed under `project.resources`.
5. **Chapter Embedding**: Wrap `{{< include "includes/fig-<topic>.qmd" >}}` inside `:::: {#fig-...}` with a descriptive caption.

### For Canvas / WebGL Explainers (`prf-explainer` pattern)
1. **Choose Integration Path**: Decide between embedding/linking the standalone `reveal.js` deck (Option A) or extracting decoupled inline scenes (Option B).
2. **Stage Data & Assets**: Place `window.*` data scripts, rendering JS/CSS, and any static fallback/composited images under `chapters/interactive/<topic>/` (covered by `chapters/interactive/` in `_quarto.yml` `project.resources`). Remove any third-party institutional logos or trademarked assets not covered by the open license.
3. **Build Include & Lifecycle Hooks**: Create `chapters/includes/fig-<topic>.qmd` with `when-format="html"` / `when-format="pdf"` blocks. For inline scenes, replace `Reveal` phase hooks with explicit controls and pause off-screen animations with `IntersectionObserver`.
4. **Verify Offline & WebGL Fallback**: Confirm the rendered chapter works without CDN access and degrades gracefully if WebGL is unavailable.
5. **Record Attribution & Licensing**: Add the source, license(s), and any modifications to `THIRD-PARTY-NOTICES.md`, cite the explainer and underlying scientific papers in `references.bib`, and include brief attribution in the figure caption.

---

## Source Material and Licensing

### qMRLab mOOC & `qMRust` (Mathieu Boudreau)
The Chapter 10 interactive figures and the underlying `qMRust` library were contributed by Mathieu Boudreau and are based on the qMRLab mOOC (Massive Open Online Course):
- **Source**: <https://qmrlab.org/mooc/> · <https://github.com/qMRLab/mooc> · <https://github.com/qMRLab/qmrust>
- **License**: CC BY 4.0 for mOOC text, figures, and course materials; MIT for `qMRust` code.
- **Attribution**: Include attribution in figure captions and retain notices in `THIRD-PARTY-NOTICES.md`.

### `prf-explainer` (David Linhardt)
*How the Brain Maps the Visual Field: Population receptive field (pRF) mapping, explained* by David Linhardt (Medical University of Vienna):
- **Source**: <https://github.com/dlinhardt/prf-explainer> · <https://dlinhardt.github.io/prf-explainer/>
- **Dual License**:
  - **CC BY 4.0**: Slides, text, figures, exported subject data (`index.qmd`, `figures/`, `js/*_data.js`, `docs/`).
  - **MIT**: Code (`js/prf.js`, `prf.css`, and `_extensions/muw/` excluding logos).
  - **Excluded (do not redistribute)**: Medical University of Vienna logos (`_extensions/muw/muw-logo*.svg`) are institutional trademarks.
- **Attribution**: Cite Linhardt (2026) along with Dumoulin & Wandell (2008) and Benson & Winawer (2018) when integrating scenes, and log all reused files and changes in `THIRD-PARTY-NOTICES.md`.

---

## Contributor Checklist (Before Committing Any New Visualization)

- [ ] Chosen the simplest engine that fits the pedagogy (`{ojs}`, `qMRust`+Plotly, Vanilla Canvas/WebGL, or Manim video) without unnecessarily rewriting upstream code.
- [ ] All runtime JS/Wasm/data/video assets are stored locally (no CDN links) and covered by `_quarto.yml` `project.resources` when loaded dynamically.
- [ ] Include file (`chapters/includes/fig-<topic>.qmd`) contains **no** internal caption; caption and `#fig-...` label live in the parent chapter's `:::: {#fig-...}` block.
- [ ] Both `when-format="html"` and `when-format="pdf"` blocks are present.
- [ ] Shared scripts/data are loaded once per page, custom scripts are wrapped in IIFEs with namespaced IDs/globals, and off-screen animations pause when not visible.
- [ ] External licenses, excluded trademarks (e.g., university logos), and citations are documented in `THIRD-PARTY-NOTICES.md` and `references.bib`.
