# Troubleshooting

## Messages and what they mean

| Message | Cause | What to do |
|---|---|---|
| "... is not an image. Use JPEG, PNG, WebP or GIF." | The file is not an image type | Pick an image file |
| "This browser could not read ... Try saving it as JPEG or PNG." | The browser cannot decode the format | Convert the image to JPEG or PNG |
| "... is N MP, more than this device can safely process." | Over the pixel cap (16 MP on touch devices, 64 MP otherwise) | Press **Convert at N MP**, or resize the image yourself |
| "This device could not resize ..." | The scaled-down conversion failed | Resize the image in another tool and try again |
| "This image is too large for this device to read" or "to process" | The browser ran out of memory | Use a smaller image |
| "The background model did not load (...). Everything else still works without it." | The U-2-Net download or check failed | Check your connection and turn **Remove background** on again |
| "The depth model did not load (...). Check your connection and try again." | The depth model download or check failed | Check your connection and try again |
| "The image worker stopped: ..." | The processing worker crashed | Reload the page |

## The model downloads every time

Charcoal stores models in the browser's Cache Storage. Private windows, blocked site data or full storage prevent that, so the model downloads again on each visit. It still works.

## Large SVG files

The Fixative screen warns above 1 MB and 5 MB. Lower **Columns**, use **Smaller file, fewer colors** in Original colors mode, or for 3D use a shorter loop.

## The terminal player exits at once

The terminal is narrower than the animation. Widen it to at least the number of columns the script prints, then run it again. On Windows, run it from Git Bash or WSL.

## A local build does nothing

Module workers do not run from `file://`. Serve the `out/` folder over HTTP. See [Building from Source](Building-from-Source).
