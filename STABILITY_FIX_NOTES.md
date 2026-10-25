# BeeWell v4.2 — Stability rollback and safe UX improvements

Restored the original HTML tree from v4 (three pillars). The v4.1 update modified the special `<x-dc>`/`<helmet>` structure and repositioned entire sections, which could break the website's rendering. This release does not use that transformation.

Kept: three pillars, client PDF content already applied to v4, 5 local pages, existing original prototype visuals.
Added cautiously: event status labels where exact heading matches, focused keyboard outline, reduced-motion preference, and two community benefits corrected against the brief.

Not included: destructive DOM rewriting or `main` injection; unverified ticket/WhatsApp URLs.

Pending: manual visual comparison at desktop/mobile and external ticket/WhatsApp URLs, founder content and assets. Security and runtime audit remain necessary before production.
