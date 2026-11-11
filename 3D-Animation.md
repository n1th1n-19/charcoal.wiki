# 3D Animation

Choose **3D animation** on the Specimen screen to make a looping animation instead of a still drawing. Charcoal estimates the image's depth with Depth Anything V2 Small, builds a relief from it, and renders each frame as ASCII. Every preset loops seamlessly: the last frame flows into the first.

The depth model (27 MB) downloads from Hugging Face the first time and runs in your browser. The browser keeps a copy for later.

The Maquette screen plays the animation and holds its controls. On phones, the controls sit behind **Adjust**.

## Presets

| Preset | Motion |
|---|---|
| Turntable | Swings left and right |
| Nod | Tilts up and down |
| Orbit | Small circular wobble |
| Parallax drift | Camera slides in a figure-eight |
| Dolly zoom | Moves in while the view widens |
| Emerge | Relief rises and sinks |
| Ripple | A wave runs across the surface |
| Sweep light | The light circles the subject |

Turntable is the default.

## Sliders

| Control | Range | Default | What it does |
|---|---|---|---|
| Depth | 0 to 1.5 | 0.8 | Height of the relief. 0 is flat |
| Cut background | 0 to 0.8 | 0.15 | Anything farther than this depth, from 0 to 1, counts as background and is left empty |
| Motion | 0.2 to 1.5 | 1 | Scales how far the preset moves |
| Speed, fps | 4 to 24 | 12 | Frames per second |
| Loop, frames | 12 to 96, in steps of 6 | 48 | Frames in one loop |
| Columns | 40 to 200 | 120 | Characters per row |
| Gamma | 0.4 to 1.8 | 0.8 | Same as on the Easel |
| Contrast | 0.6 to 2 | 1.05 | Same as on the Easel |

## Other controls

- **Color**, **Ground**, **Invert** and **Remove background** work as on the Easel. See [Converting an Image](Converting-an-Image).
- **Play / Pause** stops the preview on the current frame.
- **Undo** and **Redo**, with the same keyboard shortcuts as the Easel.
- **Done** goes to the Fixative screen. See [Exporting](Exporting).

If the depth model fails to load, Charcoal shows an error asking you to check your connection and try again.
