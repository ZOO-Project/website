# ZOO-Project website – Design system

Reference for anyone (human or AI assistant) changing the look of this site.
Read it before editing `themes/zoo-project/static/css/zoo-project.css` or the
theme layouts.

## 1. Stack and constraints

- Static site built with **Hugo**, theme in `themes/zoo-project/`.
- **Bootstrap 3.1** (local `css/bootstrap.css`, `js/bootstrap.js`) and jQuery.
  No React, no CSS preprocessor, no JavaScript build step: keep it that way
  unless the project decides otherwise.
- Icons: **Font Awesome 4.3** (CDN), the `zooFont` icon font (ZOO logo glyphs)
  and `cc_iconsregular` (Creative Commons icons).
- Site-specific styles live in a single file:
  `themes/zoo-project/static/css/zoo-project.css`.
  `themes/zoo-project/static/style.css` is not loaded by any layout.

## 2. Design tokens

Tokens are CSS custom properties declared in the `:root` block at the top of
`zoo-project.css`. **Use them instead of hard-coded values** in new or changed
rules.

### 2.1 Colours

| Token | Value | Main use |
|---|---|---|
| `--zoo-brown-900` | `#402703` | Footer background, dark gradient end |
| `--zoo-brown-800` | `#523204` | Dark gradient middle |
| `--zoo-brown-700` | `#663e05` | Brand brown: navbar, logo, hover states |
| `--zoo-taupe-800` | `#5c4a2e` | Home page: secondary text on light surfaces (passes AA, unlike taupe-500/600) |
| `--zoo-taupe-600` | `#97907d` | `h2` / `h3` headings |
| `--zoo-taupe-500` | `#9c8a71` | Subtitles, secondary text |
| `--zoo-sand-500` | `#aca38a` | Muted icons and text |
| `--zoo-sand-400` | `#c0b8a0` | Borders, decorative icons, menu hover, section bands |
| `--zoo-sand-200` | `#dcd3b7` | Heading text-shadow |
| `--zoo-sand-100` | `#ece3c8` | Home page: secondary text on `--zoo-brown-700` |
| `--zoo-cream-50` | `#fefdeb` | Main page background |
| `--zoo-cream-100` | `#fefcea` | Dropdown menus, gradients |
| `--zoo-yellow-100` | `#fcf7c7` | Light yellow surfaces |
| `--zoo-yellow-200` | `#fcf7b3` | Yellow gradient middle |
| `--zoo-yellow-300` | `#fff196` | Yellow gradient end |
| `--zoo-yellow-500` | `#ffc532` | Accent yellow |
| `--zoo-orange-400` | `#fdb042` | Orange surfaces |
| `--zoo-orange-500` | `#f0980c` | Links |
| `--zoo-grey-200` | `#e3e3e3` | Neutral borders |
| `--zoo-white` | `#ffffff` | White surfaces and text, text-shadow highlights |

Colours used only once or twice (for example `#663d05` on `a:hover`, `#d9eaf3`)
are still literal values. Map them to a token when you touch the rule.

### 2.2 Typography

| Token | Value | Use |
|---|---|---|
| `--zoo-font-display` | `'Days One', sans-serif` | Brand name, display headings (Google Fonts) |

Body text uses the Bootstrap 3 default stack (Helvetica Neue, Helvetica,
Arial, sans-serif).

## 3. Rules for changes

1. **No new hard-coded colours.** Add a token to `:root` first if the palette
   really needs a new value.
2. **Do not put `var()` in vendor-prefixed gradients** (`-moz-`, `-webkit-`,
   `-o-`, `-ms-`) or IE `progid` filters. They are legacy fallbacks: a
   `var()` there makes the declaration valid at parse time and changes which
   declaration wins in the cascade. Only the unprefixed
   `linear-gradient(to bottom, …)` line uses tokens. Prefer deleting the
   prefixed lines over editing them.
3. **Check contrast.** Body text needs at least 4.5:1, large text
   (≥ 24 px, or ≥ 18.66 px bold) at least 3:1 (WCAG 2.1 AA).
4. **Check rendering** at 375 px, 768 px and 1440 px before and after the change
   (`hugo server`, then screenshots).
5. Keep changes in `zoo-project.css`; do not edit `bootstrap.css`.
6. **Home page** (`layouts/index.html`): its styles are the `zh-` block at the
   end of `zoo-project.css`. Links there use `--zoo-brown-700`, not the orange
   link colour, so that they pass contrast.
7. **Interior pages** (Resources, About, Code, Get involved): each layout wraps
   its sections in `<div class="zh zh-page zh-p-NAME">` and reuses the home
   page classes. Shared extras (`zh-grid`, `zh-table`, `zh-code`, `zh-pill`,
   `zh-logo-tile`…) are in the "Interior pages" block at the end of
   `zoo-project.css`, followed by one short block per page whose selectors all
   start with `.zh-p-NAME`.
8. **Events page map** (`layouts/about/event.html`): the "Next event" card
   sits on a full-width band with an OpenLayers map of the host city
   (OpenStreetMap tiles). Keep the visible "© OpenStreetMap contributors"
   credit, which the tile licence requires. For a new event, change the
   card, the pin label and the coordinates in the script at the end of the
   page; the script puts the city in the free space beside the card.
9. **OSGeo Project badge** (`images/osgeo-project.svg`, class `zh-osgeo`,
   under the home page title): OSGeo requires it on the home page of its
   projects. Do not remove it, and keep its own green and teal colours (no
   filter or recolouring).
10. **Conference logos** (`images/conferences/`): one file per event, named
    `EVENT-YEAR` (`foss4g-2022.png`, `foss4g-asia-2024.png`), shared by the
    Presentations and Workshops pages. They are decorative (`alt=""`), since
    the event name is written under each one. Use a transparent or white
    background, and put the file's real `width` and `height` on the `<img>`.

## 4. Known issues

### 4.1 Contrast (WCAG 2.1 AA)

| Pair | Ratio | Status |
|---|---|---|
| `--zoo-white` on `--zoo-brown-700` | 9.31:1 | OK |
| `--zoo-brown-700` on `--zoo-cream-50` | 9.07:1 | OK |
| `--zoo-taupe-800` on `--zoo-cream-50` | 8.27:1 | OK |
| `--zoo-taupe-800` on `--zoo-yellow-100` | 7.79:1 | OK |
| `--zoo-sand-100` on `--zoo-brown-700` | 7.26:1 | OK |
| `--zoo-yellow-500` on `--zoo-brown-700` | 5.89:1 | OK |
| `--zoo-taupe-500` on `--zoo-cream-50` | 3.25:1 | Large text only |
| `--zoo-taupe-600` on `--zoo-cream-50` | 3.10:1 | Large text only |
| `--zoo-orange-500` (links) on `--zoo-cream-50` | 2.22:1 | Fails |
| `--zoo-orange-500` (links) on `--zoo-white` | 2.28:1 | Fails |
| `--zoo-white` on `--zoo-sand-400` | 1.98:1 | Fails |
| `--zoo-sand-400` on `--zoo-cream-50` | 1.93:1 | Fails (fine for decoration only) |
| `--zoo-taupe-500` on `--zoo-sand-400` | 1.69:1 | Fails |

### 4.2 CSS defects (no visible effect today, kept as-is)

- `.spg` uses `text-shadow:#FFFFF …` (5-digit hex, invalid, ignored).
- One rule sets `background-image: #663e05;` (a colour is not a valid image, ignored).
- One gradient block uses the legacy unprefixed syntax
  `linear-gradient(top, …)`, which modern browsers ignore. Its prefixed
  `-webkit-linear-gradient` fallback is the one rendered.
- Media-query breakpoints are not consistent: 640, 768, 800, 980 and 1090 px
  sit next to the Bootstrap ones (768 / 992 / 1200 px).
