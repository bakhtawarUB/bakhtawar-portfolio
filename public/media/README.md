# Media

- `photo.webp` — portrait used by the ID card in the About section
  (`src/components/about/IdCard.tsx`). Converted from a square source with
  sharp; cropped with `object-fit: cover`. Keep it under ~150 KB.
- `og-image.png` — 1200×630 social share card served through `og:image` /
  `twitter:image` in `index.html`. Rendered from `og-image.svg` with sharp:
  `npx sharp-cli -i og-image.svg -o og-image.png` (or any SVG→PNG tool).

Stack icons live one level up in `public/icons/` — vendored from
[devicon](https://github.com/devicons/devicon) (MIT).
