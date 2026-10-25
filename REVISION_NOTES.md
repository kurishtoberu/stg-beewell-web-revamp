# BeeWell revamp — prototype source baseline

This project is based on `beewell-website-main.zip`, retaining the prototype HTML and inline styles. The 2026 client brief has been applied to five pages.

## Pending client material
- Partner logo pack and school logos
- Replacement Infinite Resources diagram
- Ibu Riri founder message and approved photo
- Little Earth Guardians programme gallery
- BeeCon 2026 and partner-story replacement photos
- Official ticketing and WhatsApp links
- Final contact CTA destinations

Visual placeholders are intentionally present where the brief specifies unpublished assets; no fabricated images or URLs were used. The official ticket CTA is disabled pending URL. Contact uses existing published mail address provisionally.

## Known copy questions from brief
- 'Safe environment' pillar remains unchanged as specifically instructed.
- Copy grammar including 'Bee Well work with schools' preserved verbatim.
- Awards wording follows supplied client text.
- Hero/event copy punctuation follows client brief.

## Run
Unzip and use `python -m http.server 3000` then visit http://localhost:3000; no npm dependencies needed.

## Security
`support.js` comes from the prototype and has not been independently security audited. No claim of penetration-tested production readiness. Review CSP, dependencies, external scripts, and deployment policies prior to going live.

## Confirmed decision — Our Pillars (2026-10-25)
- Home `#system` now has exactly three cards: Community Health, Healthy School Culture, Sustainable Impact.
- Removed Safe environment from the HTML (not hidden).
- Responsive grid: 3 desktop / 2 tablet / 1 mobile; existing descriptions and icon treatments retained.
- No change to other sections, pages, or assets in this focused revision.
