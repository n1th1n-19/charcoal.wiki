# Architecture

Charcoal is a static Next.js export with no server. A Web Worker does the image processing and caches the output of each stage, so a change reruns only the stages it affects.

## Project layout

| Path | Holds |
|---|---|
| `app/` | Next.js pages: the app, privacy and terms pages, manifest, robots and sitemap |
| `components/App.tsx` | The app shell: the four screens, drag and drop, and route switching |
| `components/stations/` | The screens: Specimen, Kiln, Easel, Maquette and Fixative |
| `components/ui/` | Smaller shared interface parts |
| `hooks/` | App logic: engine, history, stations, canvases, story animation |
| `lib/pipeline.ts` | The image pipeline, with no DOM, so tests can run it in Node |
| `lib/worker.ts` | The worker: stage cache, background and depth models |
| `lib/render.ts` | Rasterizes a character grid to pixels, and the color modes |
| `lib/exports.ts` | SVG and text output for drawings |
| `lib/scene3d.ts` | 3D renderer and presets |
| `lib/exports3d.ts` | 3D exports: animated SVG, terminal player, asciinema and text frames |
| `lib/gif.ts`, `lib/gifWorker.ts` | GIF encoder, run in its own worker |
| `lib/models.ts` | Verified, cached model downloads |
| `lib/config.ts` | Shared constants and defaults |
| `lib/site.ts` | Site URL, name and description |
| `public/ort/` | ONNX Runtime Web files, served by the site |
| `test/check.ts` | Tests |
| `designed.md`, `tokens.json` | Design rules and values |

## Pipeline

`lib/worker.ts` runs these stages in order. Each stage's result is cached with a key built from the settings it depends on.

| Stage | Depends on | Notes |
|---|---|---|
| Remove background | Remove background | Only when the option is on. Runs U-2-Net once per image |
| Grayscale | Mask | Uses the model mask, or the image's own alpha if it has transparency |
| CLAHE | CLAHE strength | Skipped at 0 |
| Invert and lift | Invert | Optional inversion, then a fixed brightness lift |
| Composite | Mask | Feathers the mask and places the subject on white |
| Sharpen | Sharpen | Unsharp mask |
| Contrast | Contrast | |
| Resample | Columns | Lanczos resize to one value per character cell |
| Sample color | Columns | Resizes the original colors to the same grid |
| Map to glyphs | Gamma, White floor | Picks a character from the ramp for each cell |

The 3D route shares the stages up to Contrast, then runs Estimate depth, Resample, Sample color and Build frames. It samples at three times the cell resolution so characters change only when the surface under them changes.

The pipeline follows OpenCV and Pillow rounding and edge handling, so its output can be compared with a Python reference. The README states it matches on 99.99% of cells, given the same mask.

While a slider moves, the worker drops every request but the newest, so dragging cannot queue up work.

## Models

`lib/models.ts` loads ONNX models in the worker. Each model URL is pinned to a commit and checked against a SHA-256 hash. Downloads are kept in Cache Storage (`charcoal-model-v1`), because the host's redirect prevents ordinary HTTP caching. A failed load is forgotten, so the next attempt starts fresh.

## Saved art

`public/loader.webp` is a saved render, used by the loader and the Specimen screen. It does not update by itself if you change that art.
