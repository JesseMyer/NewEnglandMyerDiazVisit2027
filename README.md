# Myer x Diaz Holiday Extravaganza

The plan for Alyssa and Rich's visit, December 30, 2026 to January 9, 2027.

One page: `index.html`. No build step.

## Publish with GitHub Pages

```sh
git init
git add index.html README.md images
git commit -m "New Year visit plan"
git branch -M main
git remote add origin https://github.com/JesseMyer/NewEnglandMyerDiazVisit2027.git
git push -u origin main
```

Then in the repository: Settings, Pages, deploy from branch `main`, folder `/ (root)`.

## What loads from elsewhere

Everything degrades quietly if a source is unreachable.

| What | From | If it fails |
| --- | --- | --- |
| Fonts: Bodoni Moda, Cormorant Garamond, Great Vibes, Mountains of Christmas | Google Fonts | System serif and script faces |
| Gold glitter drifting behind the page | tsParticles 2.12.0, jsDelivr | No glitter |
| Confetti and fireworks on New Year's Eve | canvas-confetti 1.9.3, jsDelivr | Button does nothing |
| Tilt and glare on frames and photos | vanilla-tilt 1.8.1, jsDelivr | Flat frames |
| Icons | Icons8 (free PNG; the footer carries the required credit link) | Icon is removed |
| Photographs and Rockwell paintings | Wikimedia Commons | A green title card |

All motion is switched off for visitors who ask their device for reduced motion.

## Pictures

- **Rockwell:** ten covers and illustrations published 1913 to 1927, public domain in the United States. Later Rockwell work is still under copyright, so the footer links to the Norman Rockwell Museum.
- **Places:** Wikimedia Commons photos under free licenses; each links to its file page for author and license.
- **Grano Arso:** no free photo exists. Save one you have the right to use as `images/grano-arso.jpg` and it appears automatically.
- **Brands:** the gear section uses names and links only; no brand logos or product photos.

## Editing

- Days: one `<li>` each inside `<ol class="timetable">`. Add `class="north"` for a green stamp; the `<span class="work">` pill marks a working morning.
- Calendar chart: each bar is a `<div class="bar ...">` placed with `grid-column` (column 2 is Dec 30, column 12 is Jan 9).
- Places: one `<article class="place">` each. Shops: the two `<div class="town">` blocks.
- Colors and fonts: CSS variables at the top of the `<style>` block.

## Privacy

First names, dates and venues only: no confirmation codes, addresses or contact details. The page sets `noindex`, but a public repository is still public.
