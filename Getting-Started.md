# Getting Started

## Use the hosted site

Open [charcoal.daystack.space](https://charcoal.daystack.space). Nothing to install, and no account.

To run your own copy, see [Building from Source](Building-from-Source).

## The four screens

Charcoal is one sheet with four screens that slide sideways. Move between them with the rail at the bottom, the mouse wheel or trackpad, or the Left and Right arrow keys.

| Screen | What happens |
|---|---|
| Specimen | Add an image and choose Drawing or 3D animation |
| Kiln | The image is processed. Each stage is listed as it runs, with a temperature gauge for progress |
| Easel (Drawing) or Maquette (3D animation) | Adjust the result live |
| Fixative | Download or copy the result |

When processing finishes, Charcoal moves on from Kiln to the Easel or Maquette screen by itself. Press **Done** there to go to Fixative.

## Add an image

On the Specimen screen, any of these works:

- **Choose image** opens a file picker for JPEG, PNG, WebP, GIF, AVIF and BMP files.
- Paste an image from the clipboard.
- Drop an image file anywhere on the sheet.
- **Try the sample** loads a sample photo with settings suited to it.

The image is kept at full resolution, on your device only.

### Very large images

Charcoal caps the number of pixels it processes so the browser does not run out of memory: 16 megapixels on touch devices and 64 megapixels on others. When an image is larger, a notice offers **Convert at N MP**, which scales a copy down to the cap, or **Cancel**. Your original file is not changed.

## Drawing or 3D animation

The **What to make** switch on Specimen picks the route:

- **Drawing** makes a single ASCII image. See [Converting an Image](Converting-an-Image).
- **3D animation** estimates depth and makes a looping animation. See [3D Animation](3D-Animation).

Switching routes with an image already loaded sends it back through the Kiln to the other screen.
