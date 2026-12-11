# Build Your Birdy

An interactive web configurator for building your own Birdy folding bike. Pick a model, frame colour, wheelset and accessories, and see the bike update in real time — with a running price and weight total.

![Build Your Birdy](preview.png)

## Features

- **Live preview** — the bike updates instantly as you change options, with markers showing where each upgrade part goes
- **Two views** — traced SVG illustration or real photo, both recolourable
- **Frame colour picker** — mask-based recolouring with a multiply-blended shading layer, so the frame keeps its highlights and shadows in every colour
- **Models, wheelsets, parts and accessories** — each with price and weight, summed in a configuration summary
- **Random build** — one click generates a random configuration
- **Download PNG** — export a picture of your build
- **Copy configuration** — copy the full parts list as text
- **Responsive** — works on phones and desktops, with dark mode and reduced-motion support
- **No build step** — plain HTML/CSS/JavaScript, no dependencies, no backend

## Quick start

Serve the folder with any static file server (opening `index.html` via `file://` works for browsing, but PNG download needs `http://`):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

It is a static site, so it can be hosted anywhere:

- **Cloudflare Pages** — `npx wrangler pages deploy . --project-name=build-your-birdy`, or upload the folder in the dashboard under **Workers & Pages → Create → Pages → Upload assets**. The included `_headers` file sets security headers and long-lived caching for the image assets.
- **GitHub Pages** — push this repository and enable Pages in the repository settings. Note that GitHub Pages ignores `_headers`.

## Project structure

```
index.html        the whole app: markup, styles and logic
traced.opt.svg    bike illustration traced from a photo with vtracer
bikePhoto.webp    real photo of the bike
frame-mask.png    frame mask used for recolouring
frame-shade.png   shading layer blended over the recoloured frame
_headers          Cloudflare Pages security and caching headers
robots.txt
```

## How it works

- The illustration was traced from a photo with [vtracer](https://github.com/visioncortex/vtracer) (colour spline mode, 16 colours)
- Frame recolouring overlays a mask-shaped colour layer plus `frame-shade.png` in multiply blend mode, since the traced frame colour is spread across many similar fills and cannot be changed by editing a single `fill`
- The photo view recolours the same way, using an SVG mask and duotone filter
- The only external request is Google Fonts; offline, the page falls back to system fonts

## Customising

Models, colours, parts, prices and weights are plain JavaScript data objects near the top of the `<script>` block in `index.html` — edit them to match your own catalogue. To use a different bike, replace the image assets with your own illustration, photo, frame mask and shading layer.

## License

The code in this repository is released under the [MIT License](LICENSE).

The bike illustration, photographs and other image assets are **not** covered by the MIT License; see [NOTICE.md](NOTICE.md). "Birdy" is a trademark of its respective owner. This is an independent fan project and is not affiliated with or endorsed by Pacific Cycles or Riese & Müller.
