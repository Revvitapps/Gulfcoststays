@AGENTS.md

# Gulf Coast Stays PWA

## 0. Status and decisions (update first)

- 2026-11-03: Prototype built from the brand kit; no live site existed. Island Retreat lives at `/island-retreat` on gulfcoaststays.co, not on its own domain (one domain collects reviews and search authority; future homes are more paths).
- 2026-11-03: Street address is not published on the site; it goes in the booking confirmation.
- 2026-11-03: Prices come only from `data/island-retreat.json` (the pricing plan). Change rates there, never in components. `npm run check:rates` guards the math.
- 2026-11-10: Matthew set $189 everywhere, the site included (decision card: same price on the site as Airbnb and Vrbo, no "save 15%" claim). The plan was scaled by 189/155 from the original: Nov weekend $189, weekday $165. The site and listings carry the same nightly rates; the site's book-direct case is no booking fee, a person not a platform, same home and calendar. Never claim a dollar or percent saving unless listing prices go above the site's.
- 2026-11-16: Matthew: stays of 30+ nights are 35% off (his range 30–40%), rent due on the 1st of each month. Weekly (7+) stays 10%. Discounts live in the plan (`weekly_discount`, `monthly_discount`, `monthly_min_nights`); launch pricing does not stack on a monthly stay.
- 2026-11-03: Booking is request-only until StayOS exposes availability and payment. `lib/booking.ts` is the adapter seam.
- 2026-11-18: Calendar sync lives in StayOS (Matthew: build it on StayOS, not standalone; StayOS PR Revvitapps/stayos#20). StayOS reads the Airbnb, Vrbo and Booking.com export links per unit, adds StayOS bookings, and serves each channel and Google its own feed. This site only reads `STAYOS_CALENDAR_URL/availability.json` (`lib/calendar.ts`, `/api/availability`, dates only); `STAYOS_CALENDAR_URL` = the unit's secret calendar base from the StayOS unit page (Vercel env, never the repo). The calendar UI on /book and /rates shows only when StayOS answers; overlaps can't be requested; booking emails carry a "Calendar:" line. Direct stays are entered as StayOS bookings. Requests are still confirmed by email; payment still manual.
- 2026-11-04: Look is rustic old-Florida, not resort: paper grain, ink rules, watercolor washes, flat buttons, matted photos (brief: project-files gulf-coast-stays/brand/hero/rustic-direction.md). Home hero is the ink-and-watercolor courtyard sketch (`public/brand/hero-sketch.jpg`), navy headline on paper, full stretch. Layout is full bleed: no content width cap.
- 2026-11-05: Customer-facing. No season or nightly prices anywhere until a guest picks dates (`components/quote-widget.tsx` on /rates, `QuotePanel` on /book). Every quote shows "Booking or service fee $0" and `DirectBenefits` runs on home, home page, rates and book. Placeholders are stripped from public copy by `lib/pub.ts`; the audit page still lists them. Five ink-and-watercolor sketches (`public/photos/wc-*.jpg`, `components/sketchbook.tsx`) are labelled as sketches, not photos.
- 2026-11-10: Public. Matthew decided to open the site to search. Production (`VERCEL_ENV=production`) indexes by default with no env var; previews, local builds and every `*.vercel.app` host stay noindex (robots `Disallow: /` + `X-Robots-Tag`). `SITE_INDEXING=off` is the kill switch, `=on` forces it. Logic in `lib/seo.ts` `indexable`, mirrored in `next.config.ts`.
- 2026-11-10: SEO/GEO/AEO pass. All page titles, descriptions, share images, crumbs and sitemap dates live in `pages` in `lib/seo.ts` (bump `updated` when a page's content changes). `/faq` answers only from facts already in the data files (`lib/faq.ts`). `/llms.txt` is generated from the same objects. The one-line `brand.description` is the home meta description, Organization/WebSite description, llms.txt summary and the home hero lede.

### Open questions for Matthew

See `content/AUDIT.md` → "Decisions needed": bed sizes, phone number, cancellation policy, pets, festival dates, LLC name.

## 1. Brief

Umbrella brand Gulf Coast Stays (LLC pending), collection Fort Walton Beach, home Island Retreat (371 Bluefish Dr Apt 1, Okaloosa Island). Direct-booking PWA that later connects to StayOS. Voice: talk like the dock, not the front desk; short sentences, real distances; no "luxury", no "paradise"; search words in titles, not home names.

## 2. Working rules

- Never invent facts, photos, reviews or prices. Missing facts render as `[PLACEHOLDER]` (see `.placeholder` class) and go in the audit.
- Keep the tab bar, install prompt and service worker shell intact; bump `VERSION` in `public/sw.js` when precached pages change.
- Run `npm run check`, `npm run check:seo` and `npm run shots` before handing over; look at the screenshots. (`shots` needs Playwright; locally `NODE_PATH=~/docuchase/node_modules npm run shots`.)
- No secrets in the repo. Webhooks and tokens live in Vercel env.

## SEO / GEO / AEO status (seo-launch skill)

Last audited 2026-11-10. Rerun `npm run build && npm run check:seo -- --built` after any page change (`npm run check:seo` alone builds as production and as preview and checks both).

| Item | Status |
|---|---|
| Hosting / domains | gulfcoaststays.co on Vercel (project gulf-coast-stays, team revvit-apps, production branch `main`). www 308s to apex; staygulfcoast.co and www.staygulfcoast.co 301 to https://gulfcoaststays.co/ with path and query kept (Cloudflare rule). Checked with curl 2026-11-10. |
| Previews noindex | robots `Disallow: /` and `X-Robots-Tag: noindex, nofollow` on previews, local builds and any `*.vercel.app` host (including the production deployment's own vercel.app URLs). Meta robots noindex everywhere but production. |
| robots / sitemap / llms.txt / RSS | `app/robots.ts` allows all, disallows /api/, /audit, /more, /thanks, names 14 search and AI answer crawlers, has the Sitemap line. `app/sitemap.ts`: 9 public pages (incl. /privacy) with lastmod and image entries. `/llms.txt` generated by `app/llms.txt/route.ts` with "Notes for accurate representation" and the FAQ. No RSS (no blog). |
| Titles / descriptions / headings | `check:seo` passing on the built HTML: titles <= 70, descriptions <= 165, one h1, no skipped levels, alt on every img, absolute canonical, page-specific og/twitter tags, no `[PLACEHOLDER]` text. |
| Schema | Organization + WebSite (every page, linked by `@id`), VacationRental (home and /island-retreat: photos, amenities, occupancy 6, 2 bed / 2 bath, check-in/out, pets and smoking false; no price, rating or street address), BreadcrumbList (inner pages), FAQPage (/faq and /area). `sameAs` stays empty until `NEXT_PUBLIC_AIRBNB_URL`, `NEXT_PUBLIC_VRBO_URL`, `NEXT_PUBLIC_FACEBOOK_URL` or `NEXT_PUBLIC_INSTAGRAM_URL` is set. |
| NAP | `lib/site.ts` (brand, contact). Name and email published; phone not set; street address deliberately unpublished (sent with the booking confirmation). Locality only: Okaloosa Island, Fort Walton Beach, FL 32548. |
| GA4 | Live once this deploys: property `gulfcoaststays.co` (p569033190, Revvit.io account a365392837 under matthew@revvit.io, Chicago time), web stream 16525115561, measurement ID `G-JQHGYN1H5Z` set as `NEXT_PUBLIC_GA_ID` (Production) in Vercel project gulf-coast-stays on 2026-12-10. `components/google-analytics.tsx` loads only when `VERCEL_ENV=production` and `NEXT_PUBLIC_GA_ID` is set (redeploy after changing it). staygulfcoast.co redirects here, so it is covered too. Events `booking_request` and `contact_submit` fire once the tag loads. Privacy page live at `/privacy` (2026-11-10, `app/privacy/page.tsx`; names Vercel Web Analytics and GA4, the `_ga` cookies and Google's opt-out add-on; linked in the footer and under the booking and contact submit buttons). Still needs: mark `booking_request` and `contact_submit` as key events in GA4 once they first arrive. |
| IndexNow | Key file `public/c67619e7dc74300afa482d5eb01420e2.txt`. `npm run indexnow` pings the live sitemap URLs. `.github/workflows/indexnow.yml` runs on Vercel's commit status (success, branch main), on `deployment_status` (Production) and by hand. Vercel reports this repo as commit statuses, not GitHub Deployments. |
| Search Console / Bing | Not done: needs Matthew's sign-in. Add a Domain property for gulfcoaststays.co, submit https://gulfcoaststays.co/sitemap.xml, request indexing for /, /island-retreat, /rates, /book, /area, /faq; import into Bing Webmaster Tools and submit the sitemap there. `NEXT_PUBLIC_GOOGLE_SITE_VERIFICATION` / `NEXT_PUBLIC_BING_SITE_VERIFICATION` meta tags work if DNS TXT is not used. |
| Email DNS | Not checked in this pass. |
| Google Business Profile | Not created. A rental with an unpublished street address may not qualify; Matthew's call. |

### FAQ questions the content cannot answer yet

Answer these, then add them to `lib/faq.ts` (they flow into /faq, FAQPage schema and /llms.txt).

- What are the bed sizes, and is there a sleeper or air mattress? (Branch `claude/project-thread-l0aykk` says "two queens plus an air mattress, sleeps 6"; not merged to main.)
- What is the cancellation policy?
- Is there a phone number to call or text?
- Is there room for a second car or a boat trailer?
- How many minutes' walk is it to the beach access and to the boat basin?
- Are there stairs up to the unit, and does it work for limited mobility?
- Is there a crib, pack-and-play or high chair?
- Is there a grill or an outdoor shower?
- Is there a security deposit, and how and when is payment taken?
- Is early check-in or late check-out free, or a fee?
- Minimum renter age?
- Airbnb and Vrbo listing URLs, Facebook and Instagram pages (they feed `sameAs`).
