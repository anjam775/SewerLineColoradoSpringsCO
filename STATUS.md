# STATUS: Springs Line Pros (sewerlinerepaircoloradosprings.us)

**Last updated:** 2026-12-22 · **Current build:** Build 5 complete · **Repo:** github.com/anjam775/SewerLineColoradoSpringsCO

Updated after every step and build. Every step is also logged in `RECORD_REGISTER.md`.

## Project at a glance

| Item | Value |
|---|---|
| Niche | Sewer line repair first, water line repair and replacement second |
| City | Colorado Springs, Colorado (El Paso County) |
| Brand | Springs Line Pros |
| Domain | sewerlinerepaircoloradosprings.us (available at Spaceship on 2026-12-22, $4.14; **not registered yet**) |
| Primary keyword | sewer line repair colorado springs: 210/mo, KD 11, CPC $46.69 (Semrush, Dec 2026) |
| Call routing | LeadSmart, referral wording |
| Phone | **Temporary (800) 555-0199.** Swap in `scripts/build.py`, `SITE`, before launch. 719 number preferred |
| Business type | Service-area business; no address, hours, email, license, years or 24/7 claims |
| Owner on legal pages | Anjam Javed |
| Hosting | Cloudflare Pages: no build command, output directory `public` |
| Form | `/contact/` to `/api/lead` to Resend. Needs `RESEND_API_KEY`, `LEAD_TO_EMAIL` (optional `LEAD_FROM_EMAIL`) |
| Criteria | "Local Service Site SEO Criteria & AI Prompt" (Claude doc) |

## Build tracker

| Build | Scope | Status |
|---|---|---|
| 0 | Niche check, keyword plan, name check | Done 2026-12-22 |
| 1 | Home, trust and legal pages, build system, records | Done 2026-12-22 |
| 2 | Services hub + 5 service pages | Done 2026-12-22 |
| 3 | 4 more service pages | Done 2026-12-22 |
| 4 | Locations hub + 5 location pages | Done 2026-12-22 |
| 5 | Guides hub + 3 guides, glossary | Done 2026-12-22 |
| 6 | Launch | **Next** |

## Previous step: Build 4 (done)
- Locations hub and 5 town pages: Fountain, Security-Widefield, Manitou Springs, Monument, Woodland Park

## Current step: Build 5 (done)
- Guides hub `/blog/`, "Guides" in the menu and footer, "Glossary" in the footer. On phones "Home" is hidden so the menu fits one row (the logo links home)
- 3 guides, about 1,610 to 1,700 words each: who is responsible for the sewer line, the water line leak notice, a sewer scope before buying a house
- Glossary with 66 terms. Terms link automatically from guides, service pages and town pages (up to 4 per page)
- "Helpful guides" cards on all 9 service pages; the guides are also linked in the text of the home page and 4 service pages
- Audit: 0 issues on 30 pages (29 sitemap URLs). No console errors or sideways page scroll at 360, 768 and 1280 px. Reading grade about 4.5 to 5.5
- Known gap: the blog criteria ask for 3 to 6 links to other guides per post. Only 3 guides exist, so each links to the other 2 plus the glossary. Fix when more guides are added

## Next step: Build 6 (launch)
1. Owner: register the domain and send the LeadSmart number and form inbox details (list below)
2. Swap the phone number in `scripts/build.py`, rebuild, audit
3. Connect the repo to Cloudflare Pages, add the domain and the Resend settings, test the form with a real send
4. Search Console, Bing Webmaster Tools and analytics; submit the sitemap
5. Work through "To recheck before launch"

## Needed from the owner
- [ ] Register the domain at Spaceship
- [ ] LeadSmart: are sewer and water line calls accepted in 809xx ZIPs, what is the payout and qualifying call length, and do sewer scope and cleaning calls count?
- [ ] LeadSmart tracking number
- [ ] Resend API key and the inbox for form leads

## To recheck before launch
- [ ] Call or email each town's provider to confirm sewer permit and ownership rules, above all Manitou Springs (sewer side not found online) and Triview
- [ ] Utilities water standards: look for an edition newer than 2023
- [ ] City Emergency Repair Program: confirm the $7,500 sewer limit and that funding is open (Brothers Redevelopment). The city page has no date
- [ ] Leak notice guide: ask Utilities whether it grants extensions and how it counts weekends
- [ ] Woodland Park engineering specifications: confirm the 2011 edition is still current

## Parked until real data exists
Business email · social profiles · owner bio · job photos and case studies · reviews · price ranges (until LeadSmart reviews the site)
