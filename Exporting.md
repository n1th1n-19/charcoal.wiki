# Exporting

The Fixative screen offers the downloads for whatever you made. All files are created in your browser when you press a button. File names start with your image's name followed by `-charcoal`.

Exports use the Color and Ground chosen on the Easel or Maquette.

## Drawing exports

### SVG

| Button | File | Contents |
|---|---|---|
| Download animated | `name-charcoal-animated.svg` | The drawing reveals itself row by row, with a cursor running along each row. Plays on GitHub |
| Download still | `name-charcoal.svg` | The finished drawing, no animation |

Each button shows the file size. Both SVGs are text, so they scale to any size.

Options:

- **Add frame** adds a 20 px margin and a rounded border around the art.
- **Smaller file, fewer colors** appears only in Original colors mode. It writes each color with three hex digits instead of six, which makes the file smaller.

Above 1 MB the card warns that the file is large. Above 5 MB it warns that GitHub and browsers may struggle with it. Fewer columns or **Smaller file** reduce the size.

### PNG

**Download PNG** saves `name-charcoal.png`. Each character cell is 8 by 15 pixels at 1x. The **Scale** menu offers 1x to 4x and shows the pixel size of each. Scales that would make a side larger than 16384 pixels are left out. Scaling repeats pixels, so characters stay crisp.

### Plain text

- **Copy text** copies the drawing to the clipboard.
- **Download text** saves `name-charcoal.txt`.

Text has no color, whatever the Color setting.

## 3D animation exports

| Export | File | Contents |
|---|---|---|
| Animated SVG | `name-charcoal-3d.svg` | Loops forever with no JavaScript. Plays on GitHub. Has the same **Add frame** and **Smaller file, fewer colors** options as the drawing SVG |
| GIF | `name-charcoal-3d.gif` | An animated GIF with one shared palette of up to 255 colors. Encoding takes a few seconds for a long loop |
| Terminal player | `name-charcoal-3d.sh` | A POSIX shell script that plays the loop in a terminal |
| asciinema | `name-charcoal-3d.cast` | An asciicast v2 recording, for `asciinema play` and web players |
| Text frames | `name-charcoal-3d.txt` | Every frame as plain text, separated by form feeds. No color |

The animated SVG card warns above 1 MB and 5 MB. Fewer columns or a shorter loop reduce the size.

### Playing the terminal player

```sh
sh name-charcoal-3d.sh
```

- Press Ctrl+C to stop.
- To play a set number of loops, set `CHARCOAL_LOOPS`:

  ```sh
  CHARCOAL_LOOPS=3 sh name-charcoal-3d.sh
  ```

- The terminal must be at least as wide as the animation. If it is narrower, the script says how many columns it needs and exits.
- On Windows, use Git Bash or WSL.

In 16 colors mode the script and the asciinema file use the standard 16 ANSI color codes. Other color modes use 24-bit color codes. Mono writes no color codes.
