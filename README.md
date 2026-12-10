# Color Palette Generator

A browser tool for generating five-color hex palettes. Lock colors you want to keep and regenerate the others until you have a palette worth copying.

[Open Color Palette Generator](https://color-jagratahuja.vercel.app/)

## What it does

- Generate five random hex colors and preserve any locked swatches on the next generation.
- Copy one hex value or the whole palette to the clipboard.
- Step back through up to five earlier generations, including their saved lock states.
- Press Space or Enter to generate from the keyboard when focus is outside the controls.

## Implementation

[`src/App.tsx`](src/App.tsx) holds the React state for swatches and recent snapshots. Generation builds a six-digit hex value, and copy actions use the browser Clipboard API. The frontend uses TypeScript, Vite, Tailwind CSS and Lucide icons. The [changelog](CHANGELOG.md) records the v2 redesign and feature work.

## Run locally

Use Node.js 18 or later and npm.

```bash
npm ci
npm run dev
```

Open the address Vite prints. Use `npm run build` for a production bundle or `npm run typecheck` to check TypeScript.

## Status and limitations

The current version is a working frontend tool. Palette history is kept in memory and cleared on reload. Generation is random and does not evaluate contrast or color harmony. Clipboard support depends on the browser and context. Contrast checks and persistent named palettes would be useful extensions.

## Author and license

Jagrat Ahuja. [MIT license](LICENSE).
