# Trekking Miles — Kerala Temple Finder

## Changelog — dataset pushed to 264 temples (second expansion pass)

- **Dataset expanded again, from 56 to 264 temples** (208 new), after the founder asked to push toward statewide coverage. A live Google Places/Business API and Google Maps scraping were both ruled out again for the same reasons as the first pass (see below) — instead this batch was sourced from **official/semi-official Devaswom board temple registers**: the Malabar Devaswom Board's own published Shiva-temple list, the Cochin Devaswom Board's published temple list, and several public district-wise temple surveys covering the Travancore Devaswom Board's territory (Thiruvananthapuram, Kollam, Alappuzha, Kottayam districts). These are real, currently-administered temples, not generated or guessed.
- **Two honest limitations of this batch, worth knowing before you use it:**
  1. **Coordinates are taluk-level, not town-level.** With 208 places to place on a map, each entry uses its administrative taluk's headquarters coordinates rather than an individually verified pin — a coarser approximation than the original 20 (town-level) or the first 36 (also town-level). Cards will cluster by taluk on the map view until each is individually verified. This is flagged the same way as everything else — `verified:false` — but treat it as a lower confidence tier than the flagship batch.
  2. **Blurbs are short and structural, not hand-researched**, e.g. "A Shiva temple in Ottapalam, administered by the Malabar Devaswom Board." Writing a unique, factual, non-generic sentence for 208 temples individually isn't something that could be done honestly in one pass — inventing a "distinguishing fact" for each would have crossed into fabrication, which this project's guardrails explicitly rule out. So this batch trades depth for breadth: real name, real place, real administering board, safe default entry/dress/timing copy — same as every other unverified entry — but no editorial voice yet.
  3. Two deity categories skew this batch: most Malabar-board entries are Shiva-only (that board's published list only covers Shiva temples), and many Cochin-board and district-survey entries had no deity indicated in the source, so they're tagged `Multi-Deity` rather than guessed. Expect the category filter to look Shiva/Multi-Deity-heavy until specific deities are confirmed for those entries.
- **Geographic spread:** all districts gained temples except Pathanamthitta and Idukki, which stayed thin — Idukki genuinely has few major Hindu temples (hill/plantation district), and Pathanamthitta's board-list source didn't return usable data this pass; both are candidates for a follow-up search rather than a gap in effort.
- **Recommendation:** treat this batch as a *discovery layer*, not launch-ready content. Before public promotion, prioritize in this order: (1) the original flagship four, (2) the first 36 (already town-level, richer blurbs), (3) this 208 — likely spot-checking a sample per district rather than all 208 individually, given the scale.

## Changelog — golden vintage redesign, dataset expansion, suggest-a-temple (first pass)

- **Visual redesign — golden vintage.** All CSS variable *values* in `:root` were reworked to a warm parchment / antique-gold / oxblood palette (variable *names* are unchanged, so this is a drop-in override, not a rewrite — revert by restoring the old hex values if needed). Primary dark surfaces (header, Coming Soon band, footer, day-planner tray) moved from forest-teal to a deep oxblood-walnut brown; the raw "cyan" accent role now carries an antique-gold glow; card surfaces moved from pure white to warm ivory; body background got a very subtle warm vignette texture. The Trekking Miles logo, WhatsApp green, and overall layout/functionality are untouched. Text-on-dark and small-text colors were tuned to keep ≥4.5:1 contrast (WCAG AA) — see the `--muted` and `--cyan-deep` comments in the CSS for the exact values chosen.
- **Category colors** in `DATA.cats` were also shifted to the same antique palette, and two new deity categories were added — `Ganapathy` and `Rama` — since several newly-added temples are primarily Ganapathy or Rama shrines and didn't fit the existing categories honestly.
- **Dataset expanded from 20 to 56 temples**, adding 36 more well-known temples across all districts, compiled via web research (Wikipedia's *List of Hindu Temples in Kerala*, Kerala Tourism department listings, and several established Kerala-travel publications — see sources below). Every new entry follows the exact same safety convention as the original 20: `added:true`, `verified:false`, coordinates are approximate town/village-level (not yet pinpoint-verified), and `entryNote` / `dressCode` / `timings` all use the same safe default copy — no new entry asserts a specific rule that wasn't already established for the flagship four. Most new entries have `bookable:false` since they haven't been personally vetted, matching the pattern already used for 17 of the original 20.
  - This was a deliberate scope call: a live Google Places/Business API integration was **not** used, since it would reverse the project's locked "no Maps API key" decision and — more importantly — even a legitimate business-listing API only returns name/address/geo, not entry policy, dress code, or darshan timings, which is where this project's real risk sits. Scraping Google Maps listings directly was also ruled out as a Terms-of-Service violation.
  - Sources used: [Wikipedia — List of Hindu temples in Kerala](https://en.wikipedia.org/wiki/List_of_Hindu_temples_in_Kerala), [Iris Holidays — Famous Temples in Kerala](https://irisholidays.com/keralatourism/famous-temples-in-kerala/), [StylesAtLife — Historical Temples in Kerala](https://stylesatlife.com/articles/temples-in-kerala/), [LiveKerala — Famous Temples in Kerala](https://livekerala.com/blog/famous-temples-in-kerala/). These are general travel/reference sources, not Devaswom board primary sources — treat every fact in the new 36 entries (not just coordinates) as needing a verification pass before public promotion, same as the original 20.
- **New "Suggest a missing temple" feature.** A dedicated section (`#suggestSection`, right after the guide-request form) lets a visitor submit a temple name, district, and optional notes. It reuses the existing WhatsApp lead-capture pattern (no backend, no database) — submitting opens a prefilled WhatsApp message to the same number as every other CTA. Nothing is added to `DATA.attractions` automatically; every suggestion is meant to be researched and added manually, same as the founder's own process. A shortcut link also appears in the empty search-results state and in the footer. New GA4 event: `suggest_temple_submit`.
- **Coming Soon band confirmed to 3 items** (was 4 placeholders pending confirmation): **Offerings & Bookings**, **Stays near Temples**, **Pilgrimage Tours**. "Festival Calendar" was dropped as not committed. `notifyAllMsg()` and the "Notify me about everything" WhatsApp message were updated to match.

---

A single-file, location-aware web app. Guests set their district (or use GPS) and see
nearby Kerala temples sorted by proximity, with one-tap Google Maps directions and
honest, verify-before-you-go notes on entry policy, dress code and darshan timings.

Cloned from the Trekking Miles Munnar Attractions Finder — same architecture, adapted
for a statewide, more sensitive content domain. See `PROJECT_INSTRUCTIONS.md` and
`01_PRD_Kerala_Temple_Finder.md` for the full reasoning behind what changed and why.

## Deploy to Vercel (no build step)

**Recommended path (GitHub web UI → Vercel, auto-redeploys on every change):**
1. Create a new GitHub repository (e.g. `kerala-temple-finder`), public or private.
2. Upload `index.html` and this README via the GitHub web UI (Add file → Upload files).
3. Go to vercel.com/new, sign in with GitHub, and import that repository. Framework preset: **Other**, no build command, output directory: root.
4. Deploy. Vercel gives a temporary URL like `your-project.vercel.app` — check everything works there first.
5. From now on: edit `index.html` in the GitHub web editor (or upload a replacement), commit, and Vercel redeploys automatically.

Either way, Vercel serves it over HTTPS, which the GPS feature requires.

## Going live on your real domain

Same recommendation as Munnar Finder: a subdomain of trekkingmiles.com (e.g. `temples.trekkingmiles.com`), not a separate domain — inherits existing trust/SEO, guests recognize it as genuinely Trekking Miles, costs nothing extra.

1. Vercel project → Settings → Domains → Add `temples.trekkingmiles.com`.
2. Vercel shows a DNS record to add (typically a CNAME to `cname.vercel-dns.com`).
3. Add that record wherever trekkingmiles.com's DNS is managed.
4. Wait for DNS to propagate; Vercel auto-issues HTTPS once it resolves.

## Editing content — two ways

**A. Edit in-file (default).** All data lives in the `DATA` object near the top of the `<script>` block:
- `attractions[]` (temples): name, corridor (district — also used for Maps disambiguation, don't leave blank), cats, blurb, lat, lng, timings, entryNote, dressCode, added, verified, bookable, photo (optional)
- `bases[]`: the 14 district "You are here" dropdown options
- `cats{}`: deity/tradition category → colour (now 12 categories, including `Ganapathy` and `Rama`)
- `guideInterests[]`: options shown in the "Need help planning a temple visit?" form
- `whatsapp`: E.164 number without '+' — currently reusing the Munnar Finder number as a placeholder; confirm before public launch
- `sheetCsvUrl`: leave empty to use in-file data (below)

**B. Live from a Google Sheet (no redeploy to change content).**
1. Open `temples_seed.csv` (in project files) in Google Sheets. Columns: `name, corridor, categories, blurb, lat, lng, bookable, added, verified, photo, entryNote, dressCode, timings` (`categories` separated by `|`).
2. File → Share → **Publish to web** → choose the sheet → **CSV** → copy the URL.
3. Paste that URL into `sheetCsvUrl` in `index.html` and redeploy once.

A blank `entryNote`/`dressCode`/`timings` cell in the Sheet falls back to the same safe "confirm locally" default copy used in-file — it never silently becomes "no restriction" or "open to all."

## Content verification — release gate (read before promoting publicly)

Every seed temple ships with `verified:false` and a `NEW` tag — same convention as Munnar Finder, but the stakes are higher here, and the list is now 56 temples instead of 20:
- **Coordinates** are approximate at town/landmark level. Verify via Google Maps (right-click → copy coordinates) before promoting any specific temple.
- **Entry policy, dress code, and darshan timings** default to honest "confirm locally" copy. Do not replace these with a specific claim unless it comes from the temple's own materials, the relevant Devaswom board, or another citable, dated source.
- Prioritize verification by traffic, not alphabetically — Guruvayur, Sabarimala, Padmanabhaswamy and Vadakkunnathan are still the highest-visibility entries and the top verification priority. The 36 newly-added temples are a second-tier priority behind those four.

## Lead capture & bookings

- Spots with `bookable:true` show a green **Plan / Enquire** button (prefilled WhatsApp).
- A floating **Need help planning a temple visit?** button (WhatsApp) is always visible.
- Guests can **＋ Day** temples and **Send to WhatsApp** — that message is a qualified lead.
- The guide-request section collects date/group size/interest/language and sends a structured WhatsApp request.
- **New:** the "Know a Temple We Are Missing?" section (`#suggestSection`) collects a suggested temple name/district/notes and sends a structured WhatsApp request the same way.

## Analytics

Same setup as Munnar Finder — see that project's README for the full walkthrough. Short version: Vercel Web Analytics is toggle-on (Project → Analytics → Enable, cookieless, no code needed). GA4 event tracking is off until you set `DATA.ga4MeasurementId`; once set, a cookie-consent banner gates it. Event set now includes `suggest_temple_submit` in addition to the original list.

## ⚠️ Before going public

- This is now a **56-temple set** across all 14 districts, not a fully verified statewide directory — the 36 newest entries are freshly researched and unverified; say so in any public-facing copy until verification catches up.
- Coordinates are **approximate seeds** (`verified:false`). Verify each lat/lng before promoting a temple publicly.
- Entry policy, dress code and darshan timings default to "confirm locally" — do not overwrite with specifics you haven't sourced.
- Distances shown are **straight-line**; the Directions button gives the real route.
- Confirm whether this project gets its own WhatsApp number before public launch.
