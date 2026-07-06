# The Cork Plumber — website redesign

A complete redesign of [cork-plumber.vercel.app](https://cork-plumber.vercel.app/), built as a fast, dependency-free static site.

## Design direction — "Rebel Red"

Almost every plumber's website is blue, boxy and template-built. This redesign leans into the brand's **actual** colours (the red/black logo) and Cork identity:

- **Palette:** Cork red `#D5232A`, warm ink `#17130E`, cream `#F6F0E4` — no plumber blue anywhere.
- **Type:** Anton (poster headlines) + Instrument Serif italics (editorial accents) + Inter (body).
- **Animation:** hero word-mask reveal, fanned photo cards, trust marquee, scroll-staggered reveals, hover-following image previews on service rows, draggable before/after slider, animated 5.0 rating counter. All GPU-friendly (transform/opacity only) and fully disabled under `prefers-reduced-motion`.
- **Wrench cursor** (desktop only): a red wrench replaces the pointer, "grips" (rotates + grows) over anything clickable and turns like it's tightening a bolt on click. Steps aside for text fields so typing still shows the caret. Disabled for touch devices and reduced-motion users.
- **Pipe descent background:** three parallax layers scroll past at different speeds as you move down the page — like descending through pipework. Two grids of vertical pipes sit at the back, and in front of them one big hero pipe snakes in S-curves across the page (with bolted couplings and a red flange), drawn bolder and moving at nearly double the speed of the layers behind it. Light sections are slightly translucent so the pipes ghost through; dark sections stay solid. Motion is compositor-driven via CSS scroll-driven animations (buttery on mobile), with a JS fallback for older browsers. Static under reduced motion.
- **Conversion:** call CTA above the fold on every device, sticky call bar on mobile, phone number in header/emergency band/contact/footer, quote form that opens a prefilled email.

All bathroom photography is the business's real project photos (carried over from the old site — no stock).

## Files

- `index.html` — the whole site: HTML, CSS and JS all inlined (self-contained on purpose — the page keeps its design even if opened without the folder), logo embedded as a data URI
- `images/` — the real project photos (referenced relatively, so deploy the folder, not just the file)

## Run locally

```sh
python3 -m http.server 4173
# open http://localhost:4173
```

## Deploy to Vercel

From this folder:

```sh
npm i -g vercel   # once
vercel --prod
```

…or push this folder to a Git repo and import it in the Vercel dashboard. No build settings needed — it's plain static files.
