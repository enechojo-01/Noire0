# NOIRÉ — Luxury Fashion Brand Website

A production-quality, editorial luxury fashion e-commerce experience built with Next.js.

## Brand

**NOIRÉ** — Form. Presence. Distinction.

Contemporary pieces shaped by restraint, precision, and an uncompromising eye for detail.

## Design System

### Colors (strict)
- **Black Olive** `#3D402F` — dominant background
- **Pearl** `#FCF9D8` — primary text & surfaces
- **Lilac** `#C99FCD` — accent only

### Typography
- Primary display: **Quffer**
- Place licensed font files in `public/fonts/`:
  - `Quffer-Regular.woff2`
  - `Quffer-Medium.woff2`
  - `Quffer-Bold.woff2`

Until the real files are added, a serif fallback is used.

## Tech Stack

- Next.js 16 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- Framer Motion
- Lucide React (icons)

## Getting Started

```bash
cd noire
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Features

- Cinematic full-viewport hero with scroll parallax
- Editorial featured collection
- Interactive asymmetric product gallery with expand-to-detail modal
- Working shopping bag (add / remove / quantity / size / total / localStorage persistence)
- Atelier & Signature product sections
- Journal
- Newsletter with validation
- Premium responsive navigation (desktop + full-screen mobile drawer)
- Accessibility: semantic HTML, focus states, reduced-motion support, ARIA
- Performance-conscious image loading via `next/image`

## Project Structure

```
src/
  app/
    layout.tsx
    page.tsx
    globals.css
  components/
    Navbar.tsx
    Hero.tsx
    FeaturedCollection.tsx
    ProductGallery.tsx
    BrandStatement.tsx
    AtelierSection.tsx
    SignatureProduct.tsx
    Journal.tsx
    FinalCTA.tsx
    Footer.tsx
    Cart.tsx
  context/
    CartContext.tsx
  data/
    products.ts
public/
  fonts/          ← place Quffer font files here
```

## Notes

- Checkout is a functional UI placeholder (state fully works).
- Images are high-quality Unsplash editorial fashion photography (optimized via Next.js Image).
- All interactive elements (nav, gallery modal, cart, size selection, newsletter) are fully wired.
