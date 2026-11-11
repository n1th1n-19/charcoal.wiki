# Converting an Image

The Easel screen shows the drawing and its controls. Every change redraws the drawing live, with a progress bar under it. On phones, the controls sit behind the **Adjust** button.

## Sliders

| Control | Range | Default | What it does |
|---|---|---|---|
| Burn, C | 200 to 900 | 550 | One dial that sets Gamma, Contrast and CLAHE strength together. See below |
| Columns | 40 to 400 | 240 | Characters per row. More columns give more detail. Rows follow from the image's aspect ratio |
| Gamma | 0.4 to 1.8 | 0.8 | Curve applied to brightness before it is mapped to characters |
| Contrast | 0.6 to 2 | 1.05 | Stretches tones away from the image's mean brightness |
| White floor | 0.4 to 1 | 0.8 | Brightness at or above this level becomes a blank space. Lower values leave more of the drawing empty |
| Sharpen | 0 to 300 | 140 | Strength of an unsharp mask, in percent. 0 turns it off |
| CLAHE strength | 0 to 6 | 2.6 | Clip limit for local contrast equalization (CLAHE, on an 8 by 8 tile grid). 0 turns it off |

### Burn

Burn moves three settings at once. At 550 it leaves them at their base values. Turning it up lowers Gamma and raises Contrast and CLAHE strength. Turning it down does the opposite.

Moving Burn overwrites any values you set by hand for Gamma, Contrast and CLAHE strength. Adjust those sliders after Burn if you want both.

## Other controls

| Control | Options | Default | What it does |
|---|---|---|---|
| Invert | On or off | On | Inverts brightness before mapping, so bright areas get dense characters. Toggling it also reapplies Burn |
| Color | Mono, 16 colors, Green, Amber, Original colors | Original colors | How each character is colored. See below |
| Ground | Dark, White | Dark | Background color, and the ink color used for Mono |
| Remove background (176 MB once) | On or off | Off | Removes the background with an on-device model. See below |

### Color modes

| Mode | Character color |
|---|---|
| Mono | One ink color: light gray on the dark ground, black on the white ground |
| 16 colors | The nearest of the 16 standard ANSI terminal colors to the image under each character |
| Green | Green (`#33ff66`) |
| Amber | Amber (`#ffb000`) |
| Original colors | The image's own color under each character |

### Background removal

Turning this on downloads the U-2-Net model (176 MB) from Hugging Face the first time, then runs it in your browser. The Kiln shows download progress. The browser keeps the model, so later uses do not download it again.

The removed background turns white before characters are chosen, so it ends up as blank space.

If the model fails to load, Charcoal shows an error, turns the option off, and everything else keeps working.

Images that already have transparency use their own alpha channel the same way, without the model.

## Characters

Charcoal uses one fixed set of 24 characters, from blank to densest:

```text
 .`':,-~=+*ixcoszSXO#%8@
```

There is no option to choose a different character set.

## Undo and redo

The Easel has Undo and Redo buttons. The keyboard shortcuts are Ctrl+Z (Cmd+Z on macOS) to undo and Ctrl+Shift+Z (Cmd+Shift+Z) to redo. One slider drag counts as one step.

Loading a new image clears the undo history.

## When you are done

Press **Done** to go to the Fixative screen. See [Exporting](Exporting).
