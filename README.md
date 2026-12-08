# Vastrapur Residence 3D

An interactive 3D viewer for the Vastrapur Residence: a ground + 2 floor house with a terrace on a 516 m² plot, modelled in Blender from the architectural drawings.

**Live:** https://pikapi-code.github.io/vastrapur-residence-3d/

## Using it
- Drag to orbit, right-drag (or two fingers) to pan, scroll or pinch to zoom.
- **Show up to** hides the floors above the one you pick, so you can see into each level.
- **Go to** flies the camera to the front, an aerial view, the double-height living room or the terrace pergola.

## How it's built
- A static site with no build step: `index.html` loads [three.js](https://threejs.org) r160 from jsDelivr.
- `house.glb` (desktop) and `house_m.glb` (phones) hold the model. The house, furniture and site are baked in Blender Cycles (daylight, bounced light, soft shadows, real materials) into one texture per floor; glass, water and trees are lit live.
- Each object carries a `level` tag (`site`, `facade`, `GF`, `1F`, `2F`, `TF`), which drives the floor toggles.

## Deploy
It's deployed on GitHub Pages from the `main` branch root. Any static host works too: Netlify, Vercel or Cloudflare Pages, with no build command and `.` as the output directory. To run it locally:

```bash
python3 -m http.server 8000
```
