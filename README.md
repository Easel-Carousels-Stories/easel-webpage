# Easel website

The page for Easel – Carousels & Stories, the carousel and story layout app
for photographers, for iPhone, iPad and Mac (in development): a landing
page, a support page with the feedback form, and their stylesheet. Static
HTML, no build step, no JavaScript framework.

## Published at

GitHub Pages serves `main` from the repo root at
<https://easel-carousels-stories.github.io/easel-webpage/>.

| Page | Address | Used as |
|---|---|---|
| `index.html` | `https://easel-carousels-stories.github.io/easel-webpage/` | Marketing URL in App Store Connect, once the app is listed |
| `support.html` | `…/support.html` | Support URL in App Store Connect, and the app's Support link |

**Planned custom domain:** `easel.mateoarenas.dev`, as Vale! and TrackPrint
have theirs. It needs a CNAME record at Porkbun, where `mateoarenas.dev` is
registered, pointing `easel` to `easel-carousels-stories.github.io`; only then
add a `CNAME` file here naming the domain, so the site never points at an
address that does not answer. After the move, the old address redirects page
for page. The app names these addresses in one place in the private app
repo: if a page is renamed or the site moves, change that in the same
release, and keep the old address answering until the builds that use it are
gone.

## Editing

- `index.html` is the landing page, `support.html` the support page,
  `style.css` the styles of both. Preview with `python3 -m http.server` in
  this folder and open `http://127.0.0.1:8000/`; check light and dark mode, a
  phone's width, and Reduce Motion.
- **The look:** paper and ink in light mode, a darkroom under a safelight in
  dark mode, after the enlarging easel the app is named for. The hero's
  carousel is drawn in CSS: three 4:5 slides on white mats, gradients where
  the photos go, the blueprint's margins dashed over them, and a caption in
  the same place on each. It develops in once, and holds still under Reduce
  Motion. The site shows no real photograph and no screenshot yet.
- **Fonts** are the system's (New York or another serif for headlines, San
  Francisco for text, SF Mono for measurements), so no font service ever
  sees a visitor; never link a font CDN.
- **Name only what is true.** Easel is in development: the pages say so, and
  describe what is planned as planned. When the app ships, add Apple's App
  Store badge and the Smart App Banner (as `trackprint-webpage` does),
  screenshots from sample photos only, and a link preview image.
- `favicon.svg` is a placeholder mark (a print held square by two L-shaped
  easel blades) until the app icon exists; then export the icon as
  `favicon.png`, `apple-touch-icon.png` and `icon-512.png`, as the other
  apps' sites do.
- `support.html` holds the questions people ask most, the contact email and
  the feedback form. The form posts to the same endpoint and contract as the
  app's Send Feedback will, documented in
  [easel-feedback](https://github.com/Easel-Carousels-Stories/easel-feedback),
  and the report becomes an issue in the app's private repo. It sends the
  version as `? via website`. The function only answers browsers from this
  site's origins (`https://easel-carousels-stories.github.io`, and the
  planned `https://easel.mateoarenas.dev`), so the form fails from a local
  preview, and until the function is deployed on Vercel.
- The footer links to the Impressum, privacy policy and terms of use in the
  public
  [easel-legal-docs](https://github.com/Easel-Carousels-Stories/easel-legal-docs)
  repo. If those pages move, update the links here too.
- `.nojekyll` makes Pages serve the files exactly as committed.
