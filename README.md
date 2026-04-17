# Grizzati · Mad Goose Studio — site

Single-file static site. Drop in your GLB, open in a browser.

## Folder layout

```
grizzati-site/
├── index.html              ← the whole site
├── README.md               ← you are here
└── assets/
    └── models/
        └── header.glb      ← PUT YOUR GLB HERE (this exact filename)
```

## How to use

1. **Place your header GLB** at `assets/models/header.glb`
   - The file MUST be named `header.glb` (or edit the `MODEL.path` line near the
     top of the `<script>` block in `index.html`).
   - The model is auto-centered and auto-scaled to fit — it will look right
     whatever size/orientation it was exported at. If it loads rotated wrong,
     tweak `MODEL.rotation` in the same config block.

2. **Serve the folder locally.** Browsers block `fetch()` of local GLB files
   over `file://` — so you need a quick static server:

   ```bash
   # Python (almost always installed)
   cd grizzati-site
   python3 -m http.server 8000
   # → open http://localhost:8000

   # or with Node
   npx serve .
   ```

3. **Open it.** If the GLB is missing or fails to load, the site falls back to
   a procedurally-generated phone booth so you always see something.

## The TARDIS float

The header model runs four overlapping motions:

| Effect        | What it does                                                  |
|---------------|---------------------------------------------------------------|
| Float & sway  | gentle bob on Y, subtle drift on X — always on                |
| Slow spin    | constant Y rotation, wobbles on X                             |
| Pulsing glow  | a warm point light that breathes, plus a CSS drop-shadow pulse|
| Phase shift   | every ~9s: scale flickers, opacity dips, expanding ring emits |

You can drag the model to re-orient it; release and the auto-spin resumes.

## Tweaking the look

Near the top of the inline `<script>` in `index.html`:

```js
const MODEL = {
  path: 'assets/models/header.glb',
  targetHeight: 3.8,      // world units — bigger = model appears larger
  rotation: [0, 0, 0],    // radians, applied after auto-center
  position: [0, 0, 0],    // offset if you want it off-center
  phaseEvery: 9,          // seconds between phase-shift events
  glowColor: 0xF2C14E,    // taxi yellow by default
};
```

All site colors live in CSS variables at the very top of `<style>` — the
Athens palette (`--taxi`, `--red`, `--pink`, `--purple`, etc).
