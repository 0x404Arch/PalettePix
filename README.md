<div align="center">

![PalettePix Landing Page](public/landing.png)

# PalettePix: Image Color Picker

PalettePix is a browser-based image palette extractor built with Next.js. Upload an image, drag and drop a file, or choose one of the built-in sample scenes, then extract a curated set of dominant colors and copy them with a single click.

</div>

---

## What it does

- Upload or drag-and-drop images in common formats such as PNG, JPG, WebP, GIF, SVG, and AVIF (up to 20 MB)
- Display the selected image in a polished preview stage
- Extract a six-color dominant palette using a Canvas-based algorithm that runs entirely in the browser
- Show each color as a swatch with its HEX and RGB values
- Copy an individual color or the entire palette to the clipboard
- Save favorite palettes locally in the browser with a searchable bookmark drawer (rename or remove saved palettes; data stays on your device via localStorage)
- Explore curated inspiration samples for quick palette ideas

## Tech stack

- Next.js 16 (App Router, Turbopack)
- React 19
- TypeScript
- Tailwind CSS v4
- Geist fonts (via `next/font/google`)
- lucide-react

## Getting started

Install dependencies:

```bash
npm install
```

Run the app locally:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

Other available scripts:

```bash
npm run build   # Production build
npm run start   # Start the production server
npm run lint    # Run ESLint
```

## Project structure

```bash
app/
  globals.css        # Tailwind imports + brand theme tokens
  layout.tsx         # Root layout with Navbar and Footer
  page.tsx           # Picker page (dropper + extracted view)
components/
  image/
    ExtractedImageView.tsx   # Image stage + palette + bookmark actions
    ImageDropper.tsx         # Drag-and-drop upload zone
    InspirationGallery.tsx   # Curated sample scenes
  layout/
    BookmarksDrawer.tsx      # Searchable saved-palettes dialog
    Footer.tsx               # Site footer
    Navbar.tsx               # Top navigation + bookmarks drawer trigger
  palette/
    ExtractedPaletteView.tsx # Six swatch cards with HEX/RGB + copy
    PaletteStrip.tsx         # Reusable color strip (samples, bookmark rows)
hooks/
  useImageDropper.ts         # File handling, extraction, sample/bookmark selection
lib/
  bookmarks.ts               # localStorage-backed saved palettes (add/rename/remove)
  color-extractor.ts         # Canvas-based dominant color extraction
  inspiration-samples.ts     # Curated sample scenes with preset palettes
  palette-selection.ts       # Event bus for opening saved palettes from the drawer
types/
  image.ts                   # ExtractedColor, UploadedImage, InspirationSample
public/
  samples/
    coastal-escape.jpg
    desert.jpg
    greenery.jpg
  landing.png
next.config.ts
tsconfig.json
eslint.config.mjs
```

> Built with curiosity. Your images never leave your device — everything is extracted client-side.

---
