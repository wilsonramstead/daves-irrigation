# Dave's Irrigation — demo site

Demo website built by Wilson Innovations for **Dave's Irrigation** (irrigation & sprinkler repair), St. Petersburg, FL.

- **Live demo:** https://wilsoninnovations.net/daves-irrigation/
- **Business phone (GBP):** (727) 327-7708
- **Address:** 2010 Union St S, St. Petersburg, FL 33712 (Pinellas)
- **Rating shown:** 4.8 (17 Google reviews)
- **Tier:** 1 (Clean Slate)
- **Fonts:** Secular One (display) + Heebo (body)
- **Palette:** deep emerald-green + warm sandy-tan base with bright sky-blue accent (distinct from irrigation siblings: sky-tears spring-green/rain-blue, h2o-pros grass-green/water-teal, heads-up, coastal)
- **noindex** demo (remove noindex + DEMO comment when live).

## Name note
GBP legal `displayName` is "Dave's Inc." but the branded service van and photos read **"Dave's Irrigation Inc."** (van: "Wells · Sprinklers · Pumps · Licensed & Insured · (727) 327-7708"). Site uses **"Dave's Irrigation"** per manifest. Van phone matches GBP — no exclusion needed.

## Photos — ALL owner GBP photos (no stock / no Unsplash)
Pulled via Google Places API (place: Dave's Irrigation, St. Petersburg). No Unsplash images used, so no global dedup IDs to record.

| Asset | Source photo | Author attribution | Content |
|-------|--------------|--------------------|---------|
| hero.jpg | p0 | Dave's Irrigation Inc. | lush lawn + sprinklers among trees |
| feature.jpg | p2 | Dave's Irrigation Inc. | branded service van (Wells/Sprinklers/Pumps) |
| g1.jpg | p3 | Steve Borgwardt (customer) | new pump + valve manifold install |
| g2.jpg | p5 | Dave's Irrigation Inc. | sprinkler head spraying green grass |
| g3.jpg | p4 | Dave's Irrigation Inc. | golden-hour lawn watering by home |
| band.jpg | p6 | Dave's Irrigation Inc. | wide lawn, multiple sprinklers running |

All re-encoded with PIL, ≤350KB, progressive JPEG.

### Phash collision check (MANDATORY — irrigation is collision-heavy)
Perceptual-hashed (imagehash.phash) all 6 assets vs sibling asset folders: coastal-irrigation (UNKNOWN self-hosted IDs), h2o-pros-irrigation, heads-up-sprinklers, sky-tears-sprinklers, john-irrigation-repair, mac-irrigation-services, waterboys-irrigation (41 baseline images). **Overall minimum Hamming distance = 18** (≤10 = same image, ≤16 suspicious). Two closest pairs visually confirmed distinct. No collisions.

## Content / facts
- All reviews are real Google reviews, verbatim (light normalization), attributed first name + last initial (Steve B., Bernard H., Kate L., Lowry C., Matthew J.). No fabricated review cards.
- Owner "Dave" referenced factually only (owner-operated). No owner-personality section.
- Hours Mon–Sat 8AM–5PM, Sun closed (from GBP; normal schedule).
- "Licensed & Insured" claim sourced from the business's own service van lettering.
- Facts intentionally left out: specific license numbers visible on the van (not asserted in text); street address shown as service area only (service-area trade), address kept in JSON-LD.
