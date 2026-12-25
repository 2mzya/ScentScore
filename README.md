# ScentScore ♪

**Compose perfume like a symphony.** A complete bilingual (English/Arabic,
full RTL) perfume-composing studio that runs entirely in the browser — no
backend, no build step, no accounts, no tracking.

**Live canonical URL:** https://2mzya.github.io/ScentScore/
**Version:** 2026.12.01 · **BY MOHAMAD Z**

## The 9 modules

1. **Note library** — 72 fragrance notes (English + Arabic names) across
   10 families (citrus, floral, woody, oriental, green, fruity, spicy,
   musk, aquatic, gourmand), each with natural pyramid layer, intensity,
   typical longevity, indicative cost per ml and mood tags. Live search and
   family/layer filters.
2. **Pyramid composer** — top / heart / base layers with percentage
   sliders, per-note millilitres for your batch and concentration,
   move-between-layers, pyramid balance bar with a written verdict, and
   one-click normalize to 100%.
3. **Master presets & inspiration** — 8 ready classic structures
   (Nocturne No. 9, Muscat Dawn, Rose Conservatory, Citrus Sonata,
   Vanilla Library, Emerald Forest, Saffron Royal, Azure Aria) plus a
   mood-based random composer (romantic, fresh, dark, royal, cozy, wild)
   that invents a balanced formula and a name.
4. **Harmony & performance analysis** — a transparent model scoring
   family compatibility, pyramid balance and variety into a 0–100 harmony
   score, with estimated longevity, sillage, best season and time of day.
5. **Character profile & evaporation timeline** — freshness, warmth,
   sweetness, woodiness, florality and darkness meters, a generated
   character sentence, family composition bars, composer's warnings
   (dominant notes, citrus/spice cautions, thin layers) and a canvas
   chart of each layer's presence across 12 hours.
6. **Costing & pricing** — ingredient cost flows from the formula;
   add bottle, box and labour, set margin and wholesale discount, and get
   unit cost, retail, wholesale, profit per bottle and per batch.
7. **Batch sheet** — exact millilitres and cost of every note for any
   batch size and concentration, plus alcohol/carrier volume.
8. **Maceration planner & safety checklist** — concentration-aware rest
   schedule with dated milestones from mixing to sale, and an IFRA /
   patch-test / allergen / batch-record checklist.
9. **Label designer & library** — 6 label themes, house and city lines,
   live preview, print-ready SVG and PNG downloads; save / load / delete
   compositions in localStorage, JSON export/import, copy-formula and a
   printable recipe card.

Plus: full EN/AR toggle with RTL switching, a 9-card perfumery guide,
FAQ, two clearly marked ad slots, SEO meta / Open Graph / JSON-LD,
`sitemap.xml`, `robots.txt`, responsive and keyboard-accessible UI.

## Tech

Vanilla HTML/CSS/JS only — zero dependencies, no build step, no backend.
Google Fonts (Fraunces, Manrope, IBM Plex Sans Arabic — all SIL OFL) are
the only external assets. User data never leaves the device.

## Run locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Deploy

Push to `main` and enable GitHub Pages with **GitHub Actions** as the
source. `.github/workflows/pages.yml` checks out the repo, configures
Pages, uploads the site artifact and deploys it.

## Files

- `index.html` — page shell, SEO/OG/JSON-LD
- `assets/style.css` — design system (dark luxury, gold, RTL aware)
- `assets/app.js` — all 9 modules, 72-note dataset, i18n, analysis model
- `sitemap.xml`, `robots.txt` — canonical `https://2mzya.github.io/ScentScore/`
- `.github/workflows/pages.yml` — Pages deployment
- `LICENSE` — proprietary, all rights reserved (see sale exception)
- `SALES_LISTING.md` — sale details

## License

Proprietary — see `LICENSE`. Upon completed purchase, full ownership of
the codebase transfers to the buyer under the sale exception in `LICENSE`.

BY MOHAMAD Z
