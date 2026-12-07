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

# BeeWell v4.4 — Client material REV 2026 (2026-12-07)

Source: `BEE WELL WEB REV 2026-20261207T113907Z-1-001.zip`. Backup of v4.3 HTML kept outside the repo.

- Home: "How we work" placeholder replaced with the Infinite Resources → Bee Well → School Well-being diagram (`assets/how-we-work.png`, white margins cropped).
- About: CEO message "From The Heart of Bee Well" (Irma Nasution, CEO) and photo; Little Earth Guardians gallery (4 Wellington photos); "Who we work with" list replaced by the supplied logo set (Nafas, EST, Wellington College Independent School Jakarta, Erudio School of Art, BUNDA, UN Global Compact Network Indonesia).
- Events: BeeCon 2026 poster; special guest line; ticket link now https://goers.co/beecon2026.
- Partners: Programme partners = Magnaka Psikologi, Brawijaya Hospital & Clinic, BUNDA; Supporters: UNGC logo replaced by IGCN logo; partner story photo added.
- Community: "What members get" photo (resized to 1800px).

Still pending: WhatsApp group URL (Join the Hive), Home logo pack (folder in zip was empty), Partners page school logos.
