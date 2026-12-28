# CLAUDE.md — drigo.landing

The public landing site at **drigo.com**. Pure HTML/CSS/JS — **no build system, no Docker.**

## Deploy

> This repository is **public**. Never write server addresses, logins, key locations or secrets
> here. Server access is described in the private workspace `CLAUDE.md`.

**Today (2026-11-17): manual.** On the server, in the site's folder:
`git fetch origin main && git reset --hard origin/main`. nginx serves that folder directly —
nothing to build or restart. Never edit files on the server.

**CI is written but DISABLED** (`disabled_manually`, Ravan: "CI/CD later"). Turn it on with
`gh workflow enable deploy.yml -R ravanzakaryali/drigo.landing`; from then on every push to `main`
deploys. `.github/workflows/deploy.yml` does the same fetch + reset over SSH.

- Docs-only pushes (`**.md`) do not deploy. **Run workflow** (`workflow_dispatch`) is the manual
  deploy button: `gh workflow run deploy.yml -R ravanzakaryali/drigo.landing`.
- A commit message containing `[skip ci]` pushes without deploying.
- The deploy secrets are already set in the repository's GitHub Actions settings.
- Terms work happens on `dev`; to ship it: merge `dev` into `main`, bump the "Last updated" date in
  15.1 of both `privacy.html` and `privacy-ar.html`, push `main`.
- `ops/nginx/drigo.com.conf` is the versioned copy of the live nginx site config. CI
  does **not** apply it — nginx changes are still copied, `nginx -t`-ed and reloaded by hand.

## Layout

| Path | What |
|------|------|
| `index.html` | Home page (2026-10 redesign: 3D Dubai map hero, GSAP scroll). Its "For business" section replaced `business.html`; nginx 301s `/business` → `/#business` |
| `privacy.html`, `privacy-ar.html` | **Terms & privacy — the live source of truth for T&C text** (English and Arabic) |
| `exit-survey.html` | Exit-survey landing page linked from support emails |
| `app/index.html` | App landing/redirect page (self-contained, own inline styles) |
| `css/style.css`, `map-experience.css`, `hero-night.css`, `site.css`, `mobile.css` | The design's own stylesheets, in its load order (copied from the designer's build; font URLs point at `assets/fonts/`) |
| `css/app-screens.css` | The phone screens drawn in HTML (see `app-screens.js`) |
| `css/legal.css` | Header, Terms typography and footer for privacy, privacy-ar and exit-survey (loaded after `style.css` + `site.css`) |
| `js/site/app.js` | Homepage behaviour: menu, reveals, scroll choreography, map controls, partner form + phone codes |
| `js/site/loading.js` | The loading screen. **Never longer than 3 s** (Ravan, 2026-10-19): the page is shown first and the 3D city fades in over the static `city-preview-*.webp` once built |
| `js/site/landing-data.js` | One shared `GET /api/landing` request + `getJSON` / `formatPrice` helpers |
| `js/site/cars.js` | "The cars" rows — live from `/api/landing` (`models`), HTML ships a fallback. The 3D city's car labels read their prices from these rows |
| `js/site/app-screens.js` | Phone screens (booking, unlock, end rental, map sheet) drawn from live API data: `/api/cars/{id}`, `/included-services`, `/v2/tariff-packages`, `/discounts/v2/car-prices`. Never shows a plate or a car's location |
| `js/site/tracking.js` | Meta Pixel `Lead` + CAPI (`POST /api/landing/track`) on every App Store / Google Play click |
| `js/site/city.js` + `city-people.js`, `rooftop-*.js`, `traffic-network.js`, `dubai-*.js` | The Three.js city (OpenStreetMap data); `js/site/vendor/` holds three 0.186.1 minified |
| `js/site/mobile.js` | Phone helpers: floating "Get the app" button, trip-card counter |
| `js/vendor/` | GSAP 3.15 + ScrollTrigger (+ licence) |
| `assets/images/site/` | The redesign's images (WebP), icon sprite `icons.svg`, loader SVGs |
| `SEO.md` | SEO notes and keyword work |
| `README.md` | Repo readme |
| `sitemap.xml`, `robots.txt`, `site.webmanifest`, `favicon.ico`, `llms.txt` | Served metadata |

ES modules import each other with `?v=N` — bump it in the importing file too when a module
changes, or Cloudflare can serve an old copy of the imported file. The `modulepreload` links in
`index.html` must use the exact same URLs as the imports.

⚠️ `privacy.html` is the **canonical Terms & Conditions text**. The API snapshots it
(`snapshot-live-terms` Hangfire job → `TermsSnapshot`), and the support bot answers contract
questions from it. Changing the wording here changes what customers are legally shown — treat it
as a product change, not a copy tweak.

`llms.txt` is a served file for crawlers, not internal documentation.
