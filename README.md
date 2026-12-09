# Proformus Docs

Published studies, plans and reports from [Proformus](https://www.proformus.com/), served as a static site with GitHub Pages.

Each document gets its own folder with a reader page, so links open under a Proformus address instead of a file host.

## Structure

```
index.html                 Library page listing every document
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

## Adding a document

1. Make a folder with a short lowercase name (`housing-study/`).
2. Put the PDF in it with a plain, stable filename. The filename becomes the public link, so don't put a version number in it.
3. Render the pages: `pdftoppm -jpeg -jpegopt quality=82,progressive=y -scale-to-x 1600 -scale-to-y -1 file.pdf pages/p`
4. Copy `parking-study/index.html`, then change the title, summary, contents links and page count.
5. Add a card for it in the root `index.html` and a row in the table above.

To replace a document with a new version, overwrite the PDF and the page images. The links stay the same.

## Hosting

- GitHub Pages serves the `main` branch from the root folder.
- `.nojekyll` tells Pages to serve the files as they are.
- All links inside the site are relative, so it works at `proformus.github.io/docs/` and at a custom domain.
- For a custom domain, add a `CNAME` file containing the domain (for example `docs.proformus.com`) and point a DNS CNAME record for that name at `proformus.github.io`. Then update the `og:url` and `og:image` addresses in each page.

## Fonts

Pages ask for DIN and Century Schoolbook by name and fall back to Barlow and Georgia. Licensed font files must not be committed to this public repository.
