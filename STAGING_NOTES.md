# BeeWell v4.3 — Staging notes

Baseline: v4.2 stable. No reordering or wrapping of prototype sections.

## Changes
- About Us: removed the remaining "10 partner schools" metric from hero.
- Added `404.html` with Bee Well styling for not-yet-available destinations.
- Events `Buy Tickets Here` and Community `Join the Hive` now route to branded 404 until approved URLs arrive.
- Founder, Little Earth Guardians gallery, missing Home diagram, BeeCon 2026 image and partner testimonial replacement photo show "Coming Soon" placeholders instead of misleading stock/reused photos or raw developer text.
- Existing functional links, Home contact mailto actions and real images are preserved.

## Deploy to Vercel staging
- Import the folder as a new Vercel project (Framework Preset: **Other**, Root Directory: repository root).
- Build Command: **none**; Output Directory: **.** (root).
- Or deploy with Vercel CLI from this folder: `npx vercel`.
- Vercel automatically serves `404.html` for genuinely missing paths on its static deployments; explicitly linked placeholders go to `404.html`.
- Enable Deployment Protection for private client review as needed, then share the preview URL.

## Before production
Replace pending content and link URLs; check mobile/Desktop browser rendering; audit `support.js` runtime, security headers, and accessibility. Static checks alone do not guarantee production security.
