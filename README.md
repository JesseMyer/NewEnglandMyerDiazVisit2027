# Myer x Diaz Holiday Extravaganza

The plan for Alyssa and Rich's visit, December 30, 2026 to January 9, 2027.

One page, `index.html`, plus the `vendor/` folder of animation libraries. No build step.

## Test it locally first

Unzip, then double-click `index.html`. It runs straight from disk; nothing needs a server.

To check every picture in one pass, open `index.html?check` (type `?check` after the file name in the address bar). After a few seconds a panel lists how many pictures loaded and the address of each one that failed. Fix or remove those before pushing.

## Publish with GitHub Pages

```sh
git init
git add index.html README.md images vendor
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
| Icons | Icons8 (free PNG; the footer carries the required credit link) | Icon is removed |
| Photographs and Rockwell paintings | Wikimedia Commons | A green title card |

## What ships in `vendor/`

These load from the site itself, so they work offline and from disk.

| Library | Version | Does |
| --- | --- | --- |
| GSAP, with ScrollTrigger and Physics2D | 3.15.1 | Curtain-up on the masthead, parallax hills, calendar and date-stamp reveals, marching map route, snowballs when you click the margins |
| Lenis | 1.3.29 | Smooth scrolling |
| tsParticles | 2.12.0 | Gold glitter |
| canvas-confetti | 1.9.3 | Confetti and fireworks |
| vanilla-tilt | 1.8.1 | Tilt and glare on frames and photos |
| Open-Meteo (live data, not a file) | free API | The snow strip in the menu bar, limited to the visit dates (East Haddam Dec 30 to Jan 9, Okemo in Vermont on the Jan 2 snow day). Until those dates enter the 16-day forecast it shows the same dates last winter from the archive API. The strip hides itself if the request fails |
| Leaflet | 1.9 | The interactive map. Map tiles come from OpenStreetMap at view time; if they fail, the drawn map shows instead |
| Fonts in `vendor/fonts/` | SIL Open Font License | Playfair Display (headings), EB Garamond (text), Pinyon Script (script), IM Fell English (labels) |

The falling snow is a small canvas script inside `index.html`: three depths that move at different speeds as you scroll and lean with the pointer. GSAP is free to use under its standard license; the rest are MIT.

All motion is switched off for visitors who ask their device for reduced motion.

## Pictures

- **Rockwell:** ten covers and illustrations published 1913 to 1927, public domain in the United States. Later Rockwell work is still under copyright, so the footer links to the Norman Rockwell Museum.
- **Places:** Wikimedia Commons photos under free licenses; each links to its file page for author and license.
- **Cover and home photos:** the family's own pictures, in `images/home-*.jpg`. They were resized and re-saved without camera metadata, so no GPS location travels with them.
- **Background:** *Winter in the Country* by George Henry Durrie of New Haven (1857, public domain), loaded from Wikimedia Commons. The bands between sections are details from public-domain Rockwell works, and the figures that peek in from the edges are public-domain Santas by Nast, Leech, Leyendecker and Rockwell.
- **Restaurant photos:** `grano-*.jpg`, `farm-*.jpg`, `sd-*.jpg`, `pepe-*.jpg` and `gris-*.jpg` are the restaurants' own photographs, supplied by the site owner and credited in their captions. They are not freely licensed; remove one if its owner asks.
- **Okemo photo:** `okemo-lift.jpg` was supplied by the site owner; it is resort photography and is not freely licensed.
- **Mystic photos:** `mystic-*.jpg` and `mistick-*.jpg` were also supplied by the site owner from other photographers and are not freely licensed. The seaport photo carries its photographer's signature.
- **Painted bands:** besides Rockwell, public-domain winter paintings by Frederic Church, Régis Gignoux, George Henry Durrie, Thomas Birch and Walter Launt Palmer.
- **Shops:** one photo per town. Shop names link to the shop's own site where one was confirmed, otherwise to a Google Maps search.
- **Logos:** the flight cards show the United Airlines mark from Icons8; it is United's trademark, used only to say which airline. Icons8 has no marks for L.L.Bean, Sorel, Pendleton or Burton, so the gear cards carry plain winter icons. No product photos.

## Editing

- Days: one `<li>` each inside `<ol class="timetable">`. Add `class="north"` for a green stamp; the `<span class="work">` pill marks a working morning.
- Calendar chart: each bar is a `<div class="bar ...">` placed with `grid-column` (column 2 is Dec 30, column 12 is Jan 9).
- Places: one `<article class="place">` each. Shops: the three `<div class="town">` blocks.
- Colors and fonts: CSS variables at the top of the `<style>` block.

## Privacy

First names, dates and venues only: no confirmation codes, addresses or contact details. The page sets `noindex`, but a public repository is still public.

## Where it lives

- Site: https://jessemyer.github.io/NewEnglandMyerDiazVisit2027/ (served from the `gh-pages` branch, which mirrors `main`).
- If the address shows a 404, turn Pages on once: repository Settings, Pages, Source "Deploy from a branch", branch `gh-pages`, folder `/ (root)`.
- Renaming the repository changes the address. If you rename it, update the three `og:` addresses near the top of `index.html` to match.
- The page carries `noindex`, so search engines are asked not to list it. Anyone with the link can still open it.

## Postcard

`images/postcard.jpg` is the picture phones show when the link is texted. `images/postcard-portrait.jpg` is a taller version to send as a picture message.

## Privacy

The repository and the site are public. The page shows the house, the town, the travel dates and the nights everyone is away. Make the repository private, or remove the house photos, if that is more than you want public.
