# Derby Draw — Project Notes for Claude

## What this is

A static, single-page web app for drawing Kentucky Derby horses among a group of friends. Each player gets randomly assigned one or more of the horses in the field. Originally built for the 2026 (152nd) Kentucky Derby.

## Architecture (read this first)

**Single self-contained `index.html` file.** This is intentional. The app should remain:

- Openable directly from disk by double-clicking
- Hostable as a static file with no build pipeline
- Free of npm dependencies, bundlers, transpilers

The file currently contains:

- All HTML markup
- All CSS in one `<style>` block (CSS variables at the top)
- All JavaScript in one `<script>` block at the bottom
- Two raster images embedded as base64 WebP data URIs (the jockey caricature used in the trotting animation, and the "Tequila Jockey" headshot used in the header medallion)
- An inline SVG that draws the Churchill Downs scene (sky, twin spires, grandstand, crowd, trees, infield, track)
- A separate SVG-as-data-URI for the picket fence, tiled via `background-image: repeat-x`
- The 19 horses for the 2026 Derby hardcoded as `const HORSES = [...]`

If you refactor to split files, keep the build-step requirements minimal — plain ES modules served statically, or Vite at the heaviest. Do **not** introduce React, Vue, Svelte, or any UI framework unless explicitly asked.

## Visual style

- Display font: **Cinzel** (Roman serif)
- Italic accents: **Cormorant Garamond**
- Body: **Lora**
- All from Google Fonts CDN
- Palette via CSS custom properties: `--cream`, `--parchment`, `--rose`, `--gold`, `--turf`, `--ink`
- Aesthetic: classic Derby race program — parchment paper, oxblood roses, gold accents, with playful cartoon touches in the scene

Avoid generic "AI startup" aesthetics: no Inter, no Roboto, no purple-on-white gradients, no rounded-everything material design.

## Notes for future edits

- The trotting horse caricature faces left, so the trot animation moves right-to-left. If the image is ever flipped horizontally, reverse the keyframe direction to match.
- The picket fence sits in front of the horse on purpose. The parallax — horse's legs visible between picket gaps as it trots — is the whole point. Don't move the fence behind the horse.
- The header medallion uses `object-fit: cover` with `object-position: 50% 42%` to keep the face and bottle centered. Tune the position rather than re-cropping the source image.
- Don't add analytics, ads, or any third-party scripts.

## Horse data

The `HORSES` array reflects the **2026 field after scratches as of race morning** (Renegade, Albus, Intrepido, Litmus Test, Commandment, Danon Bourbon, So Happy, Wonder Dean, Incredibolt, Chief Wallabee, Potente, Emerging Market, Pavlovian, Six Speed, Further Ado, Golden Tempo, Great White, Ocelli, Robusta).

For future Derbies, replace the array with the new field. The official source is the post-position draw published by Churchill Downs, typically the Saturday before the race.

## Open ideas (for inspiration, not commitments)

- Persist players + most recent draw in `localStorage`
- Mark the winning horse after the race; surface which player(s) had it
- Print stylesheet for sharing the draw on paper
- Multi-year support — split `HORSES` into a per-year JSON file
- Sound effect on draw (bugle "Call to the Post"), gated behind a user gesture
