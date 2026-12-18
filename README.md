# WorldAgent

Bilingual research website for *WorldAgent: Toward Executable and Event-Driven Interactive Worlds*.

## Preview

Open `index.html` directly or serve this directory from a static HTTP host. No build is needed. Add `?lang=zh` for Chinese. Section anchors are `#overview`, `#abstract`, `#harbor`, `#method`, `#results` and `#authors`. The three public resource buttons link to external sites. The review manuscript is separate from the website.

## Interaction

- Select Explore in 3D on the cover to open the harbor. Rotate it with the pointer or keyboard arrows. Home resets the camera. Markers explain the radio station, lock and headland. The large view closes with Escape. Sound is off by default.
- In Abstract, move the vertical divider to compare the model with its technical drawing. The slider also accepts arrow keys. View arrows switch camera positions.
- Mist Harbor illustrates a successful crossing and two alternative outcomes. Earlier steps remain available on the timeline. This is a simplified presentation of the paper, independent of the benchmark engine.
- In Method, choose a track, then select a diagram or use the previous and next buttons. Keyboard arrows, Home and End work within each group.
- Results initially shows Deduction. Select a column heading to sort the eight DSH entries, reverse their order or return to the manuscript order. Expand a model for averages and usage. The external Claude Code run stays separate.
- Select an author to highlight their institutions or an institution to highlight its authors. Select it again to clear the highlight.

## Files

- `index.html`, `style.css` and `atlas.css` contain the document, shared styles, chapter layouts and motion. `world.js` links the chapters, camera, language and scenario controls.
- `method.js` and `method.css` contain the bilingual Figure 2 walkthrough and inline SVG diagrams. `results.js` and `results.css` contain the Table 2 comparison. Six challenge cases contribute to the Reconstruction results, drawn from 42 available cases. The Deduction comparison covers six cases.
- `model/stage.js` is loaded directly and handles geometry, lighting, camera transitions and the blueprint shader. `assets/stage.js` contains the local Three.js library subset. `model/three.js` is the entry point for refreshing that library with the package build script.
- `model/harbor.py` is the Blender source. A geometry bake produces both `assets/mist.mesh` for HTTP and `assets/mesh-local.js` for direct local access. The latter is a base64 copy of the same compressed mesh. Environments without WebGL 2 or gzip stream support use the local poster and an image-based comparison.
- The eight authors and three numbered affiliations follow the supplied credit list. The public preprint has different authorship, title and protocol. The site identifies it as an earlier version.

Three.js is distributed under MIT, see `assets/THREE-LICENSE.txt`. DM Sans is distributed under SIL OFL, see `assets/fonts/dm-sans-LICENSE.txt`.

## Harbor palette

The background in `assets/harbor-wash.webp` comes from the Mist Harbor demo's `src/jacket.webp`. The layered sky, paper texture, ink and clay accents are defined in `harbor.css`. The scene controller in `model/stage.js` applies a blue water gradient, terracotta roofs and surface pigment variation without changing the source mesh.
