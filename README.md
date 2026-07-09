# 💥 Comic Forge — Panel Editor Studio

A browser-based comic panel editor that lets you turn any image into a styled comic panel with text bubbles, effects, and precise export control.

**🔗 [Live Demo](https://mr-alpha10.github.io/comic-forge/)**

![Comic Forge](https://img.shields.io/badge/Comic_Forge-Panel_Editor-FFD700?style=for-the-badge&labelColor=1a1a2e)

## Features

### 🖼️ Image Control
- Drag & drop or upload any image
- Move, resize (aspect-locked), and reposition on canvas
- **Fit / Fill / Stretch / Original** fitting modes
- Manual X, Y, W, H position inputs

### 💬 Text Bubbles (6 Types)
| Bubble | Style |
|--------|-------|
| 💬 Speech | Classic rounded with directional tail |
| 💭 Thought | Ellipse with trailing dots |
| 💥 Shout | Starburst explosion |
| 🤫 Whisper | Dashed rounded border |
| 📜 Narration | Double-bordered box |
| 📌 Caption | Clean rectangular tag |

### 🔄 8-Direction Tail Control
Speech and thought bubbles support tail pointing in any direction:  
↖ ↑ ↗ ← → ↙ ↓ ↘

### 🎨 Full Styling
- **8 Comic Fonts** — Bangers, Comic Neue, Permanent Marker, Anton, Typewriter, Creepy, Pixel, Handwritten
- **Full color palette** — native color picker + hex input for text, bubble fill, and border
- Font size, border width, bold, italic, uppercase, text shadow
- Canvas background color customization

### 📐 Canvas Presets
Square (600×600) · IG Story (450×800) · IG Post (540×540) · Manga (450×680) · Webtoon (400×900) · Wide (750×380) · Custom

### ✨ Overlay Effects
- ⚫ Halftone dots
- 💨 Speed lines
- ⭐ Impact star burst
- 🔲 Vignette
- 📺 Film grain

### ✂️ Crop & Export
- Toggle crop mode with draggable, resizable selection area
- Rule-of-thirds grid overlay
- Export full canvas or cropped selection as **2x resolution PNG**
- Panel border styles: Classic, Rough, Double, Rounded

## Tech

Zero-dependency single HTML file. Uses React 18 via CDN with Babel standalone for JSX. All rendering (bubbles, tails, effects, text) is drawn to Canvas API on export for pixel-perfect PNG output.

## Usage

Just open `index.html` in a browser. No build step, no server needed.

## License

MIT



