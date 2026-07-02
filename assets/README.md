# assets/ — Static Platform Assets

## Purpose

This folder holds all static assets that belong to the Installa platform — logos, fonts, icons, and any imagery used across apps. Centralising assets here ensures there is one canonical copy of each asset and prevents duplication across apps.

**Assets here are source files for designers and developers — not served directly at runtime.** Apps import what they need and bundle it during build.

---

## Folder Structure

```
assets/
  images/       # Logos, product photos, marketing imagery
  fonts/        # Font files (.woff2, .otf) if self-hosted
  icons/        # SVG icon source files (before import into the icon library)
```

---

## Folder Descriptions

### `images/`
Raster and vector images used across the platform. Subdirectories by type:
- `logo/` — primary logo, reversed variants, favicon, OG image
- `marketing/` — photography for landing pages and marketing materials
- `placeholders/` — empty-state illustrations

**File format guidance:**
- Prefer SVG for logos and icons (scalable, small)
- Use WebP for photographs (best compression with quality)
- Provide 1× and 2× variants for raster images used at fixed sizes

### `fonts/`
Self-hosted font files. Only add fonts here if they cannot be loaded from a CDN (Google Fonts, Fontshare, etc.) at build time. Self-hosted fonts are preferred for performance and privacy.

Include:
- `.woff2` (required — best compression, universal modern browser support)
- `.woff` (fallback — for older browsers if needed)

### `icons/`
SVG source files for the platform icon set before they are imported into the component library. These are the master files — do not edit the imported copies in `packages/ui`.

---

## Usage Rules

- Never reference assets from this folder with relative paths inside app code. Copy or import into the app's `public/` or `src/assets/` directory instead.
- All photography must be owned by Installa or properly licensed. Include a `LICENSE.md` in any subfolder containing licensed imagery.
- Optimise all images before committing (use tools like Squoosh, SVGO, or ImageOptim).
