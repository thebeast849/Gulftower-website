# GTT — Gulf Tower Trading Co.

Hardware supplier website for Gulf Tower Trading Co. LLC (Al Hudeeba, Ras Al Khaimah, UAE).

Built with **React 19 + TypeScript + Vite 7 + Tailwind CSS 4**, with a 3D hero scene rendered in three.js.

## Developing

```bash
npm install
npm run dev        # local dev server
```

## Building for production

```bash
npm run build      # outputs to dist/
npm run preview    # preview the production build locally
```

## Connecting to Lovable

Import this repository into Lovable, then set the **build command** to `npm run build` and the **publish directory** to `dist`. Lovable detects Vite automatically, so in most cases no manual configuration is needed.

## Project layout

```
public/
  gtt-mark.svg              Company emblem (also used as the favicon)
  images/
    storefront.jpg          Shop photo used in the About section
    cat-*.jpg               Studio product group shots
    products/*.jpg          Per-product photos (see src/assets/products/README.md)
src/
  App.tsx                   Page composition, quote state, toasts
  components/
    Header.tsx              Fixed nav with scrollspy + scroll progress
    Hero.tsx                Hero section with headline and CTAs
    HeroScene.tsx           three.js bearing assembly (drag to spin)
    Brands.tsx              Brand marquee
    Categories.tsx          Department grid
    Explorer.tsx            Product explorer (search, tabs, add to quote)
    About.tsx               About + stats
    Contact.tsx             Contact details + embedded Google Map
    QuoteDrawer.tsx         Quotation request panel
    GttLogo.tsx             Rotating company emblem
    ProductVisual.tsx       Resolves a product's image
    ui.tsx                  Shared primitives (reveal, tilt, counters)
  data/
    catalog.ts              Departments, products, brands, contact details
    visuals.ts              Maps product ids to images
  assets/products/          Drop your own product photos here
```

## Editing content

- **Departments and products** — `src/data/catalog.ts`
- **Phone numbers, email, address, hours, WhatsApp, map link** — the `CONTACT` object in `src/data/catalog.ts`
- **Product photos** — replace files in `public/images/products/`, or drop your own into `src/assets/products/` (naming rules in that folder's README)
- **Emblem** — `src/components/GttLogo.tsx`
