<a href="https://color-palette-generator-three-sand.vercel.app">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/readme/header-dark.png">
  <img src="brand/readme/header-light.png" alt="Color Palette Generator: Brand colors and fonts for founders who aren't designers.">
</picture>
</a>

**[Try it live →](https://color-palette-generator-three-sand.vercel.app)**

A palette and font picker for founders and generalists with no design background. Get to a shippable brand look fast.

## Screenshots

The website preview paints a sample startup homepage (Northwind, with placeholder copy). The Explore screenshot is from the October 6, 2026 scan.

![A five-color Earthy palette named Sunbaked Marigold, each color labeled with its job: text, primary, supporting, accent and background. Below it, the font pairing Merriweather Bold and Open Sans.](docs/screenshots/palette.jpg)

![The same palette painted onto a sample startup homepage, with a contrast check above it saying all 7 color pairings pass WCAG AA.](docs/screenshots/palette-preview.jpg)

![Explore: the most common moods and brand colors across 115 startup homepages in the October 6, 2026 scan.](docs/screenshots/palette-explore.jpg)

## What it does

- **Generate by vibe.** Seven vibes (including Earthy and Romantic) or a base color. Colors are built in OKLCH and tuned against a benchmark of curated palettes.
- **Describe your project.** Type a sentence and get a suggested palette.
- **Lock and regenerate.** Keep the colors you like, reroll the rest. Works with keyboard and touch.
- **Font pairings.** 25 curated Google Fonts pairs matched to the vibe.
- **Live landing-page preview.** Each color gets one of five roles: background, text, primary, accent, or supporting (any extra color).
- **Contrast checker.** WCAG AA/AAA badges with one-click fixes.
- **Export.** CSS variables, Tailwind v4 and v3, Google Fonts embed, PNG.
- **Share by URL.** The whole palette lives in the link. No backend, no database.
- **Explore.** Palettes from the 121 curated startup homepages in `scripts/sites.json`, rescanned weekly by a GitHub Action. Sites that block the scan or fail to load are skipped, so each scan reads fewer (102 in the December 15, 2026 scan).

## Stack

Vite 6, React 18, TypeScript (strict), Tailwind v4, shadcn/ui (Radix), `culori` for color math, Vitest. Hosted on Vercel.

## Run it

```bash
npm i
npm run dev        # start the dev server
npm test           # logic tests
npm run build      # typecheck and build to dist/
npm run scan       # refresh Explore data (Playwright)
```

## Notes

Started as a Figma Make export, then rebuilt feature by feature. Project conventions live in [CLAUDE.md](CLAUDE.md).

## Status

Live and working. No accounts and no backend: a palette is saved only in its share link. Logic (palette generation, roles, contrast, exports, share links) has 78 Vitest tests; the interface itself is tested by hand. Explore is only as current as the last weekly scan.

---

<p align="center"><a href="https://chaekim.vercel.app"><img src="brand/readme/seal.svg" width="10" height="10" alt=""> <sub>a Chae Kim build</sub></a></p>
