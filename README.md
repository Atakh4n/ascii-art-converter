# ASCII Art Converter

A browser-based tool that converts any image into live ASCII art. Everything runs client-side in a single static HTML file — no build step, no backend, no external libraries.

## Preview

Control panel and grayscale ASCII output on the default sample image:

![ASCII Art Converter control panel with grayscale ASCII output](assets/Atakh4n-ASCII_CONVERTER1.png)

Color rendering mode:

![ASCII Art Converter color rendering mode](assets/Atakh4n-ASCII_CONVERTER2.png)

## Features

- Loads a default sample image automatically on page load
- Drag-and-drop or file-picker image upload (replaces the default image)
- Adjustable resolution slider for output density
- Four character sets (Standard, Detailed, Block, Minimal)
- Grayscale and color rendering modes
- Invert colors option
- Copy ASCII art to clipboard
- Download ASCII art as a `.txt` file
- Draggable split-panel layout (desktop) that collapses to a stacked layout on mobile

## Technologies used

- HTML5 (Canvas API, File API, Drag and Drop API)
- CSS3
- Vanilla JavaScript — no frameworks, build tools, or third-party libraries

## How to run locally

This is a static page — just open it directly in a browser, no server required:

```bash
# macOS
open index.html

# Windows
start index.html
```

The default sample image loads correctly this way. Browsers block canvas pixel access for images loaded from `file://` paths (a security restriction, not a bug in this app), so the app detects that case and loads an embedded copy of the same sample image instead of fetching `assets/test.png` from disk. When served over `http://` or `https://` (including GitHub Pages), it loads `assets/test.png` normally.

You can also serve it with any simple local server if you prefer, e.g.:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Usage

1. Open the page — a default sample image loads automatically and converts to ASCII art.
2. Drag and drop your own image onto the preview area, or click the upload (📤) button to replace it.
3. Adjust **Resolution**, **Character Set**, **Invert Colors**, and **Grayscale Mode** to change how the output looks.
4. Use **Copy ASCII Art** to copy the text output, or the download (📥) button to save it as a `.txt` file.
5. On desktop, drag the vertical divider to resize the control panel and preview area.

## Live demo

[View on GitHub Pages](https://atakh4n.github.io/ascii-art-converter/)

## Known limitations

- The default sample image is embedded directly in `index.html` as a base64 fallback for the `file://` case, which makes the HTML file itself around 300 KB. This keeps the page a single portable file with no server dependency, at the cost of a larger download than a typical HTML document.
- Conversion runs synchronously on the main thread, so very large images may briefly freeze the UI.
- Color-mode output quality is limited by monospace font rendering at small sizes.
- No automated tests.
- This project was adapted from an AI-generated starting point and subsequently cleaned up (branding removed, default remote image replaced with a local asset, accessibility and minor robustness fixes applied) for standalone, dependency-free use — it is not a from-scratch original implementation.

## License

MIT — see [LICENSE](LICENSE).
