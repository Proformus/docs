# Proformus Docs

Published studies, plans and reports from [Proformus](https://www.proformus.com/), served as a static site with GitHub Pages.

Each document gets its own folder with a reader page, so links open under a Proformus address instead of a file host.

## Structure

```
index.html                 Library page listing every document
library.json               The same list for other pages to read, newest addition first
assets/                    Shared styles, logo, favicon
parking-study/
  index.html               Reader page: summary, contents, every page as an image
  required-parking-in-indianapolis.pdf
  pages/p-01.jpg ...       Page images, 1600 px wide
  cover.jpg                1200 x 630 social preview image
  thumb.jpg                Library card image
```

## Documents

| Folder | Title | Published |
| --- | --- | --- |
| `parking-study/` | Required Parking in Indianapolis | December 2026 |
| `transit-and-trails/` | Presentation // Central Indiana Cycling | November 22, 2026 |
| `housing-study/` | Indy Metro Housing Study | October 2026 |
| `transit-greenway-land-use/` | Indy Transit & Greenway Land Use Brief | October 2026 |
| `thinking-big/` | Thinking Big by Thinking Small | 2025 |
| `find-indys-donut/` | Find Indy's Donut (an article page with its maps, not a page-image reader) | December 2026 |

## Adding a document

1. Make a folder with a short lowercase name (`housing-study/`).
2. Put the PDF in it with a plain, stable filename. The filename becomes the public link, so don't put a version number in it.
3. Render the pages: `pdftoppm -jpeg -jpegopt quality=82,progressive=y -scale-to-x 1600 -scale-to-y -1 file.pdf pages/p`
4. Copy `parking-study/index.html`, then change the title, summary, contents links and page count.
5. Add a card for it in the root `index.html` and a row in the table above.
6. Add it as the first entry in `library.json`, with today's date as `added`. The ThinkLab panel on the proformus.com home page reads this file each time it opens and shows the documents in this order, so a document missing from it will not appear there.

To replace a document with a new version, overwrite the PDF and the page images. The links stay the same.

## Hosting

- GitHub Pages serves the `main` branch from the root folder.
- `.nojekyll` tells Pages to serve the files as they are.
- The site is served at `docs.proformus.com` (set in the `CNAME` file). All links inside the site are relative.
- DNS: a CNAME record for `docs` at the domain registrar points to `proformus.github.io`.

## Fonts

Pages ask for DIN and Century Schoolbook by name and fall back to Barlow and Georgia. Licensed font files must not be committed to this public repository.
