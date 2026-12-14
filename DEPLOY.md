# DEPLOY — Lucky 13 Smokehouse

Built 2026-12-14, card t_27ef12ae (websites board). BBQ, 900 Broad St, Johnstown, PA 15906 (Cambria City). Opened late Nov 2026 — Tribune-Democrat 2026-12-14 press pull is the fact source; no invented menu/prices; geo omitted (no reliable coords found).

## Stack
Template v2 clone of backbone-farmhouse-kitchen-thomas (proven 12-07). 10 pages: index, menu, catering, prime-rib, about, visit, contact, privacy, thanks, 404. Hand-rolled CSS (charcoal/ember smokehouse palette), node server.js (railpack node pin — staticfile trap avoided), Brevo HTTP relay (BREVO_API_KEY var), OPEN/CLICK/CONTACT funnel lines, pixel.gif SHA256 693d949d8c3fdc7fd4ace7c340b5f177a9f0c5be7bafee8bc93a7d88b7523d75, noindex on every page + x-robots-tag.

## Railway
- Project d26b7ebe-7e42-4325-90b8-0d5a9c8479ff (onsmalltalk-fleet-5 — emptiest at build)
- Service ab98f946-32fa-4f87-a639-87eced86d8a7
- Domain 1634380d-0912-404e-b23b-a4900ceef1e1 → lucky-13-smokehouse-demo.up.railway.app
- Deploys: f8a5a1f3 (first, SUCCESS) → 6a8b1cef (gallery inject) → weight-compress → h1 semantics → 7a7b6b24 → b0ea8092 (grid 2x2) → 314bcf1e (btn contrast) → 47c64bbf (h1 cream on dark, FINAL SUCCESS)
- GitHub: gnaritas/lucky-13-smokehouse (public)

## White-label preview
https://lucky-13-smokehouse.onsmalltalk.com via wildcard-router (fleet-3, map.json entry commit 1e540f9, router redeploy 58a23f60 SUCCESS). Wildcard subdomain curl 200 + correct title 2026-12-14.

## Photos
GBP harvest 6/10, fid 0x89cb1700501d0c3d:0x94ff636fc51d39e1, receipt photos/photos_receipt.json (source google-maps-listing, matched_name 'Lucky 13 Smokehouse', addr 900 Broad St). Vision-checked all 6: photo-1 storefront sign reads LUCKY 13 SMOKEHOUSE exactly; no other-business signage anywhere. 4 injected (public/assets/shop/lucky-13-smokehouse-{1..4}.jpg), compressed to 58/110/63/37 KB = 272 KB total (weight gate <500 KB/page). photo-3 contains the shop's own prop figures (skeleton, mascot) — their decor, kept.

## Gates (final state, deploy 47c64bbf)
- _verify.py: PASS, 0 fail, maxw 277.6 KB
- Live walk: all 10 pages 200, /nope 404, /healthz 200, POST /contact → 303 /thanks, utm click 200, x-robots-tag noindex,nofollow
- Render-sweep: 10 pages × desktop 1280 + mobile 390 full-page (sweep3 final), RESULT PASS, 0 overflow. Shots: shots/ (20 png).
- Sweep defect fixes: 4-in-3 grid empty cells → 2×2; cream-on-cream outline buttons → context colors; h1 semantic regression → cream rules for dark sections; menu copy grammar.
- Vision misreads rejected with curl proof: all 8 index buttons labeled; footer 1.3/1/1 spacing intentional; bottom bands = fullPage capture artifacts; Cambria City ⊂ Johnstown both correct.

## Pitch
Seat t_4822cf26 parked 2026-12-15T07:30:00-05:00 — v7 subject "Website demo for Lucky 13 Smokehouse", founder bundle plink_1Ub6jJLvO6Vx44saHD4Vb037 ($249 + $39/mo, 31d trial), recipient luckysmokehouse13@gmail.com (FB Page intro block, provenance on card body). Registry 0 hits both sides as of 2026-12-14. TZ America/New_York seeded.

## Bookkeeping
lane.db deploys + services rows set; export/verify 5× IDENTICAL 2026-12-14. tz seeded via tz_gate.py set.