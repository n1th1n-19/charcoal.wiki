# Tips for Good Results

## Match Invert to the ground

With **Invert** on, bright parts of the image get dense characters. On the dark ground, dense characters read as bright, so the drawing looks like the photo. This is the default.

For a dark subject on a pale background, turn **Invert** off and set **Ground** to White. Dark parts then get dense characters, like ink on paper. The sample image uses these settings.

## Start with Burn

Burn moves Gamma, Contrast and CLAHE strength together. Find a level you like first, then fine-tune the individual sliders. Moving Burn again overwrites them.

## Clean up the background

- Raise or lower **White floor** to control how much of the light area turns into blank space.
- For a busy background, turn on **Remove background**. The removed area becomes blank.
- PNG images with transparency are treated the same way without the model.
- In 3D, **Cut background** leaves the farthest parts of the scene empty.

## Detail versus file size

- More **Columns** give more detail, but larger SVG and text files.
- In Original colors mode, **Smaller file, fewer colors** shrinks SVG exports.
- For 3D, fewer columns or fewer loop frames shrink every export.

## Pick the export for where it goes

| Destination | Export |
|---|---|
| A GitHub README or profile | Animated or still SVG, or the 3D animated SVG |
| Chats, docs and sites that accept images | PNG, or GIF for 3D |
| A terminal | Text, or the 3D terminal player |
| Your own tools | Plain text, or 3D text frames |

## Phones

Phones get a lower pixel cap (16 MP). Large photos are offered a scaled-down conversion. The controls are behind **Adjust**, so the art keeps most of the screen.
