# Build Your Birdy

An interactive web configurator for building your own Birdy folding bike. Pick a model, frame colour, wheelset and accessories, and see the bike update in real time — with a running price and weight total.

**Live:** https://birdy.bike  
**Source:** https://github.com/build-your-bike/build-your-birdy

![Build Your Birdy](preview.png)

## Features

- **Photo-first live preview** — the 2000×2000 transparent studio photo is recoloured with a duotone / luminance curve, so the frame keeps its highlights, shadows and decals
- **Optional traced illustration** — the vtracer SVG view is still available; its 1.5MB assets are lazy-loaded only when you switch to it
- **Frame colour picker** — six colours, including Pearl White, all rendered with the same luminance mapping
- **Models, wheelsets, parts and accessories** — each with price and weight, summed in a configuration summary with per-item weight breakdown
- **Shareable URL state** — builds sync to URL query parameters (`?model=...&color=...`) so configurations survive reloads and can be shared
- **Random build** — one click generates a random configuration
- **Download PNG** — export a 2000×2000 picture of your build
- **Copy configuration** — copy the full parts list with weights and shareable link as text
- **Responsive** — works on phones and desktops, with dark mode and reduced-motion support
- **No build step** — plain HTML/CSS/JavaScript, no dependencies, no backend

## Models

The default build is a **Birdy Touring**; the transparent 18″ photo is the shared base image for all four cards. R20, EVO and GV Plus are spec presets on that base and are marked **示意** on the stage badge — their wheel size, drivetrain, weight and price are corrected, but their model-specific appearance is not yet shown. For visually exact variants, the base photo, frame mask and overlay coordinates need per-model versions.

| Model | Wheel | Drive | Weight (est.) | From (USD est.) |
|---|---|---|---|---|
| Birdy Touring | 18″ | Shimano Sora · 3×8 24-speed | 11.8 kg | 2,299 |
| Birdy R20 | 20″ | Shimano 105 · 11-speed | 10.2 kg | 2,999 |
| Birdy EVO | 18″ | Shimano Tiagra · 10-speed | 11.5 kg | 2,399 |
| Birdy GV Plus | 18″ | SRAM X5 · 10-speed | 11.0 kg | 2,499 |

The base photo is a bare bike. The rear rack, fenders, front rack, lights, bottle, kickstand and upgrades are overlay layers. Choosing Touring turns the rear rack and fenders on by default; choosing another model turns those two off, and they can still be toggled manually. Prices and weights are prototype estimates, not official quotations.

## Quick start

Serve the folder with any static file server (opening `index.html` via `file://` works for browsing, but PNG download needs `http://` or `https://`):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

The site is live on **Cloudflare Pages** at https://birdy.bike, connected to this repository. Pushing to `main` triggers a production deploy.

For a manual deploy:

- **Cloudflare Pages** — upload this folder in the dashboard under **Workers & Pages → Create → Pages → Upload assets**, or run `npx wrangler pages deploy . --project-name=build-your-birdy`
- **GitHub Pages** — enable Pages in the repository settings; note that GitHub Pages ignores `_headers`

`_headers` sets security headers and long-lived caching for the image assets.

## Project structure

```
index.html           the whole app: markup, styles and logic
bikePhoto.webp       transparent 2000×2000 studio photo
frame-mask.png       frame mask used for duotone recolouring
traced.opt.svg       optional vtracer illustration (lazy-loaded)
frame-shade.png      shading layer for the traced view (lazy-loaded)
og.png               1200×630 social sharing image
favicon.ico          favicon
favicon.png          32×32 favicon
apple-touch-icon.png 180×180 touch icon
_headers             Cloudflare Pages security and caching headers
robots.txt           crawler policy (currently Allow: /)
preview.png          README screenshot
LICENSE              MIT (code only)
NOTICE.md            image assets and trademark notice
```

## How it works

- The default view uses the original transparent photo. A frame mask + SVG `feComponentTransfer` duotone curve recolours the frame in real time; `Pearl White` works because the shading is derived from the photo's luminance, not a multiply tint.
- The optional traced view uses a vector frame silhouette plus `frame-shade.png` in multiply blend mode. Its assets are fetched only when the view is first opened.
- The PNG export uses the same luminance LUT on a canvas, so the downloaded image matches the screen.
- The only external request is Google Fonts; offline, the page falls back to system fonts.

## Customising

Models, colours, parts, prices and weights are plain JavaScript data objects near the top of the `<script>` block in `index.html` — edit them to match your own catalogue. To use a different bike, replace the photo, frame mask and (optionally) traced assets.

## SEO / metadata

`index.html` includes a canonical URL (`https://birdy.bike/`), description, Open Graph and Twitter card metadata pointing at `og.png`. `robots.txt` currently allows indexing (`Allow: /`).

## License

The code in this repository is released under the [MIT License](LICENSE).

The bike illustration, photographs and other image assets are **not** covered by the MIT License; see [NOTICE.md](NOTICE.md). "Birdy" is a trademark of its respective owner. This is an independent fan project and is not affiliated with or endorsed by Pacific Cycles or Riese & Müller.
