# Small fixes on EXISTING websites — Upwork niche measurement (live data, 29 Nov 2026)

Method and limits (read first):
- Source: Upwork MCP `find_jobs` (read-only). 13 successful title searches (verified payment, sort by recency, 10 results each) + 4 `get` calls. 27 calls used of 28; 10 of them were rejected by the shared rate limit, so no second page and no `proposals_max` / `budget_max` filtered searches were run.
- Snapshot window: about 22:40-23:20 UTC on 2026-11-29. Exact query times were not logged, so job ages are +-0.5 h.
- Title search needs the words in the title, so it undercounts. All "jobs per day" figures are lower bounds for that keyword only.
- "$/job" = client total_spent / total_posted_jobs. "Farm-like" = many posted jobs, under about $30 spent per job, often nearly one review per job, $5-20 budgets. This is a pattern label, not proof of intent.
- Job links: `https://www.upwork.com/jobs/~02<job id>`.
- Account facts seen in the responses: plan Freelancer Plus, Connects balance 97; the account has ALREADY applied (`applied: true`) to 3 Squarespace jobs and 1 Wix job in the samples.

## Q1. Which sub-niche has the most GENUINE small-fix jobs per week?

### Takeaway
WordPress has the largest absolute number of genuine small fixes (about 5-6 in 4 days across the keywords measured, roughly 9-10 a week as a lower bound), with Squarespace close behind (about 5-7 genuine small-scope update jobs in 77 hours) and with a much higher share of small jobs. Wix, Webflow, Framer and generic "CSS fix" each yielded 0-1 genuine small fix in the sample; page speed yields about 4-6 genuine jobs per 10 days.

### Cited Findings

Summary row per sub-niche (all numbers from the raw tables below):

| # | Sub-niche (keywords) | Posting frequency (title match) | Small fix on existing site, share | Genuine small fixes in sample | Clients: genuine / farm-like / new or $0 | Fixed budgets (median) | Hourly ranges | Proposals, median (all >= 1 day unless noted) | Jobs with a hire |
|---|---|---|---|---|---|---|---|---|---|
| 1 | WordPress/Elementor/Divi ("elementor", "wordpress fix") | 10 in 79 h and 10 in 83 h (about 3/day each) | elementor 2/10; wordpress fix 7/10 | 5-6 in about 4 days | elementor 6/1/3; wordpress fix 8/2/0 | $5,10,25,30,40,50,50,100,100,200,300,500 (median $50) | $5-11, $11-15, $12-24, $10-42, $30 | elementor 69; wordpress fix 30 | elementor 3/10; wordpress fix 6/10 |
| 2 | Shopify ("shopify fix", "shopify theme") | 10 in 117 h (2/day); 10 in 198 h (1.2/day) | 3/10 and 3-4/10 | 4-5 in 8 days | 7/2/1 and 7/1/2 | $5,10,10,10,30,125,175,200,2500 (median $30) | $10-20, $12-27, $16-32, $5-6, $25-40 | 33; 48 | shopify fix 5/10 (theme search: not returned) |
| 3 | Squarespace ("squarespace") | 10 in 77 h (3.1/day) | 7/10; 0 full builds | 5-7 in 77 h | 3/2/5 | $20,150,500 (median $150) | $10-15, $12-24, $15-30, $25-40, $12-55 | 27 | 1/10 (+1 offer out) |
| 4 | Wix ("wix") | 10 in 52 h (4.6/day) | 3/10 | 1 | 3/3/4 | $5,10,15,20,150,700,3000,8500 (median $85) | $18-80 | 24.5 (but 6 of 10 are under 8 h old) | 3/10 |
| 5 | Webflow / Framer ("webflow", "framer") | 10 in 82 h (2.9/day); 10 in 220 h (1.1/day) | 2/10; 3/10 | 0 and 1 | 2/3/5; 5/3/2 | Webflow $10,10,10,20,500,750 (median $15); Framer $10,20,40,250,600,750,1000,3000 (median $425) | $20-42, $25-47, $15-20 | 24.5; 29.5 | 1/10; 3/10 |
| 6 | Generic ("css fix", "website fix", "mobile fix", "responsive") | "css fix": 4 jobs in 30 days; "mobile fix": 7 relevant in 147 h (1.1/day); "website fix": 3 relevant of 10; "responsive": 0 relevant | mobile fix 7/10 | 2 (both WordPress) | of 7 relevant "mobile fix" jobs: 2 genuine / 5 farm-like | $10,10,10,20,20,25,25,30,50,50 (median $22.50) | $10-25 | 20 (mobile fix, relevant only) | 3/7 |
| 7 | Page speed ("page speed", "speed optimization") | "page speed": 2 jobs in last 3 weeks (8 since 7 Sep); "speed optimization": 9 relevant in 233 h (0.9/day) | 8/9 are speed work on an existing site | 4-6 in 10 days | 3 established / 2 farm-like / 4 new or under $150 spent | $5,20,40,200,500 (median $40) | $30, $40-70 | 29; the two "page speed" title jobs have 96 and 137 | 4/9 |

Raw data. Columns: title (client country) | type and budget | age in hours | proposals | client posted jobs / total spent ($ per job) | hired / invited to interview | class.

"elementor" — [newest job](https://www.upwork.com/jobs/~022127152966159574918)
- Elementor website refresh, small scope, keep style (AUS) | fixed $500 | ~1.3 | 73 | 6 / $429 ($72) | 0/0 | refresh, genuine
- SEO + GEO specialist (Portugal) | hourly | 28 | 37 | 6 / $973 | 0/34 | unrelated
- Quick update of 7 WP/Elementor pages + 2 HTML pages (France) | fixed $40, expert | 36 | 42 | 24 / $1,742 ($73) | 2/20 | small fix, genuine — [job](https://www.upwork.com/jobs/~022126625164743285984)
- WP dev and technical SEO, long-term (Israel) | $5-11/hr, expert | 40 | 34 | no history | 1/8 | ongoing
- Build bilingual site from template kit (Spain) | hourly, expert | 53 | 69 | 14 / $686 ($49) | 0/0 | full build
- Figma to WP landing page (US) | fixed $100 | 56 | 78 | 105 / $2,772 ($26), 102 reviews | 0/0 | build, farm-like ratio
- WCAG audit and fixes (Jordan) | fixed $50, expert | 65 | 23 | 7 / $615 ($88) | 1/1 | specialised
- WordPress and Elementor freelancer, ad hoc (Australia) | $11-15/hr, expert | 69 | 89 | no history | 0/0, 1 offer | ongoing small fixes
- Website restructuring (Canada) | $10-42/hr, expert | 77 | 116 | no history | 0/3 | rebuild
- WooCommerce dev: PHP plugin, speed, API (Ukraine) | $30/hr, expert | 81 | 96 | 11 / $1,100 ($100) | 0/4 | dev-heavy

"wordpress fix" — [newest job](https://www.upwork.com/jobs/~022126930619621317856)
- WooCommerce critical error fix (Canada) | fixed $30 | 16 | 41 | 1,241 / $51,785 ($42) | 1/4 | fix (PHP); mass micro-buyer with real spend
- Bricks: convert 37 pages (GBR) | fixed $200, expert | 27 | 28 | 21 / $2,969 ($141) | 0/21 | build
- WooCommerce technical auditor (US) | fixed $100 | 28 | 42 | 50 / $44,264 ($885) | 1/1 | audit
- Senior PHP developer, Shopify-Woo sync bug (US) | fixed $10 | 29 | 14 | 261 / $7,168 ($27), 268 reviews | 1/1 | farm-like
- Event website speed and fixes (Nigeria) | fixed $5, expert | 32 | 18 | 30 / $396 ($13), 24 reviews | 0/2 | farm-like
- WordPress website tweaks and UI fixes (AUS) | $12-24/hr | 58 | 126 | 134 / $9,895 ($74) | 0/2 | small fix, genuine
- WCAG audit (same job as above) | fixed $50 | 65 | 23 | 7 / $615 | 1/1 | specialised
- Final touches and fixes after previous developer (IND) | fixed $300 | 74 | 41 | 20 / $2,941 ($147) | 0/12 | medium, genuine
- MySQL / dedicated server WordPress problem (UK) | fixed $50 | 82 | 32 | 29 / $1,607 ($55) | 1/3 | server fix, genuine
- Need mobile device fixes for WordPress website, 14 pages (US) | fixed $25 | 99 | 20 | 166 / $37,363 ($225) | 1/0 | small fix, genuine — [job](https://www.upwork.com/jobs/~022125676601382733900)

"shopify fix" — [newest job](https://www.upwork.com/jobs/~022127001062221817734)
- Sales rep / lead generation, hire 15 (UK) | fixed $10 | 11 | 8 | 16 / $0 | 1/8 | unrelated
- Shopify to TikTok Shop sync quick fix (US) | fixed $5, expert | 29 | 8 | 261 / $7,168 ($27) | 0/1 | farm-like
- Senior PHP developer (same client, same job as above) | fixed $10 | 29 | 14 | 261 / $7,168 | 1/1 | farm-like
- CRO expert + FedEx/UPS (US) | fixed $2,500, expert | 78 | 91 | 4 / $2,399 | 1/0 | large
- Shopify developer for theme, page and tracking fixes (Australia) | $10-20/hr | 80 | 54 | 16 / $5,900 ($369) | 0/0 | small fixes, genuine — [job](https://www.upwork.com/jobs/~022125968303918539484)
- Shopify expert for bug fixing and theme customization (USA) | fixed $10, expert | 82 | 45 | 3 / $860 ($287) | 1/0 | small fix, placeholder budget
- CRO audit and fixes (IND) | $25-40/hr | 88 | 39 | 9 / $550 | 0/0 | CRO
- Meta Ads specialist (US) | hourly, expert | 96 | 58 | 57 / $8,503 | 0/0 | unrelated
- Google Ads conversion tracking cleanup (US) | fixed $175, expert | 102 | 27 | 6 / $764 | 0/0 | tracking
- Quick Shopify image fix, urgent (Vietnam) | fixed $30 | 129 | 23 | 122 / $8,508 ($70) | 1/1 | small fix

"shopify theme" (job_activity not returned for this search) — [newest job](https://www.upwork.com/jobs/~022127128439682813333)
- Theme redesign (Italy) | $16-32/hr, expert | 3 | 57 | 4 / $13,549 | redesign
- Theme troubleshooting, urgent sale (USA) | $12-27/hr | 53 | 38 | 2 / $0 | small fix, new client
- Theme, page and tracking fixes (Australia, same as above) | $10-20/hr | 80 | 54 | 16 / $5,900 | small fixes
- Bug fixing and theme customization (USA, same as above) | fixed $10 | 82 | 45 | 3 / $860 | small fix
- Developer and integration specialist, store setup (US) | $5-6/hr, expert, full-time | 110 | 65 | 52 / $70,314 | build
- B2B custom product store (USA) | $10-22/hr | 117 | 48 | 4 / $10,551 | full build
- Horizon developer, shared theme (Australia) | $12-27/hr | 120 | 82 | 22 / $18,830 | long-term
- Liquid developer for 9-figure brand (UK) | hourly, expert | 173 | 42 | 13 / $0 | long-term
- Finish themed website (CAN) | fixed $200, expert | 200 | 48 | 55 / $849 ($15) | finish build, low $/job
- Theme customization + app integrations (US) | fixed $125 | 201 | 27 | 296 / $103,148 ($348) | small/medium, genuine

"squarespace" — [newest job](https://www.upwork.com/jobs/~022127118290268331232)
- Mindbody app and Squarespace help (US) [already applied] | $12-24/hr | 3.7 | 13 | 9 / $3,100 ($344) | 0/3 | small integration, genuine
- Revamp Squarespace website, SEO and advice (Canada) | fixed $500 | 5 | 48 | no history | 0/5 | revamp
- Squarespace website update: design, layout and styling (Australia) [already applied] | fixed $150 | 22.6 | 32 | 14 / $1,710 ($122) | 0/0, 1 offer out | restyle of existing site, genuine — [job](https://www.upwork.com/jobs/~022126831476814065608)
- Squarespace web design, custom icons and layouts (US) | $15-30/hr | 31 | 26 | no history | 0/3 | customisation
- Squarespace designer needed for website improvements (Nigeria) [already applied] | fixed $20, expert | 37 | 8 | 32 / $504 ($16), 43 reviews | 0/3 | farm-like — [job](https://www.upwork.com/jobs/~022126611839695385168)
- Finish Squarespace website (USA) | $10-15/hr | 39-42 | 15 | no history | 1/1 | finish existing
- JavaScript and Squarespace code review (Australia) | $25-40/hr, expert | 42-45 | 32 | 5 / $0 | 0/3 | code review
- Squarespace ecommerce optimization (Canada) | $12-55/hr | 56 | 32 | no history | 0/5 | optimisation
- Squarespace update and minor homepage customization (Nigeria) | hourly, entry | 80 | 28 | 73 / $1,540 ($21), 74 reviews | 0/1 | farm-like
- Add two program pages to nonprofit site (US) | hourly | 80 | 20 | 3 / $1,498 ($499) | 0/0 | small update, genuine

"wix" — [newest job](https://www.upwork.com/jobs/~022127149124186676448)
- Shopify wholesale setup and Wix migration (Canada) | fixed $700 | 1.6 | 35 | no history | 0/1 | build on Shopify
- Expert Wix website designer: enhance existing site + new landing page (Canada) | hourly | 3.2 | 40 | 214 / $288,527 | 0/0 | genuine
- Wix website redesign (Algeria) | fixed $15, entry | 3.3 | 6 | 157 / $3,692 ($24), 140 reviews | 0/1 | farm-like
- Wix landing page (Nigeria) [already applied] | fixed $5, expert | 5-8 | 4 | 2 / $0 | 0/0 | new, $5
- Upload 5 products in Wix Studio (Pakistan) | fixed $10 | 6 | 4 | 3 / $0 | 1/0 | micro task
- Wix designer for mobile layout fix, one page (NGA) | fixed $20 | 7.5 | 16 | 2 / $42 ($21) | 0/1 | small fix, micro client — [job](https://www.upwork.com/jobs/~022127059682885160341)
- Fitness homepage design (Nigeria) | fixed $150 | 17 | 15 | 11 / $20 ($2) | 1/1 | farm-like
- No-code solution architect (US) | fixed $8,500, expert | 29 | 33 | no history | 0/0 | large
- One-page Wix site + Google Ads (US) | $18-80/hr, expert | 51 | 37 | 101 / $83,976 | 2/0 | build
- Premium chocolate brand site (USA) | fixed $3,000, expert | 53 | 88 | 5 / $425 | 0/0 | full build

"webflow" — [newest job](https://www.upwork.com/jobs/~022127119441045759878)
- Template into one-page landing (US) | $20-42/hr | 3.6 | 25 | 9 / $56 | 0/2 | small build
- Scheduling software (SWE) | $25-47/hr, expert | 7.2 | 78 | 5 / $0 | 0/0 | unrelated
- Lead-booking site build (US) | hourly, expert | 8.7 | 44 | no history | 0/0 | full build
- Architectural practice website redesign (Saudi Arabia) | hourly, expert | 10.3 | 88 | 199 / $40,396 | 0/0 | redesign
- Programmatic SEO + rebuild (Australia) | fixed $500 | 14.5 | 24 | 1 / $0 | 0/2 | build
- Webflow to Framer redirects (Nigeria) | fixed $20, expert | 15 | 10 | 37 / $470 ($13), 33 reviews | 1/0 | farm-like
- Update navigation links (Nigeria) | fixed $10, entry | 55 | 20 | 21 / $987 ($47), 58 reviews | 0/0 | farm-like
- Hero section (US) | fixed $10 | 66 | 15 | 63 / $393 ($6), 44 reviews | 0/0 | farm-like
- Figma to Webflow landing (Nigeria) | fixed $10 | 79 | 15 | 1 / $0 | 0/1 | new, $10
- Finsweet faceted navigation (UK) | fixed $750, expert | 85 | 69 | 13 / $60,384 | 0/0 | advanced dev

"framer" — [newest job](https://www.upwork.com/jobs/~022127029061344307078)
- Portfolio site revamp (US) | fixed $750 | 7.7-9.5 | 37 | no history | 0/1 | revamp
- Webflow to Framer redirects (same as above) | fixed $20 | 15 | 10 | 37 / $470 | 1/0 | farm-like
- Framer SEO and AEO audit (GBR) | fixed $40 | 80 | 22 | 82 / $2,264 ($28), 71 reviews | 1/0 | farm-like ratio
- Framer developer for ongoing website edits, dental agency (UK) | $15-20/hr | 85 | 64 | 31 / $5,781 ($186) | 0/4 | small fixes, genuine
- Framer site looks broken on mobile, fix navbar and hero (Nigeria) | fixed $10, expert | 95 | 12 | 31 / $406 ($13), 25 reviews | 2/1 | farm-like — [job](https://www.upwork.com/jobs/~022125738192803399756)
- Wix to Framer build (Pakistan) | fixed $250 | 109 | 15 | 3 / $0 | 0/3 | build
- 13-page site from wireframes (AUS) | fixed $1,000, expert | 138 | 44 | 1 / $318 | 0/5 | build
- Masterclass platform (UK) | fixed $600 | 147 | 38 | 56 / $6,930 | 0/3 | build
- Clinic redesign, WP/Webflow/Framer (UK) | fixed $3,000 | 153 | 305 | 43 / $28,742 | 0/1 | redesign
- Landing with scroll animations (South Africa) | hourly, entry | 229 | 22 | 11 / $544 | 0/4 | build

Generic keywords
- "responsive": title search matched "response" (sales, video editing, legal jobs). 0 of 10 relevant. Unusable keyword. — [example result](https://www.upwork.com/jobs/~022127170170917639037)
- "css fix": only 4 jobs in 30 days (hasMore=false). (a) Squarespace mobile responsiveness and custom CSS fixes, fixed $10, 17 proposals after 4.4 days, client 63 jobs / $393 ($6) — farm-like — [job](https://www.upwork.com/jobs/~022125581148840540187); (b) Quick HTML/CSS fix, mobile font scaling on a static landing page, fixed $30, 77 proposals, 0 hired after 19 days, client 77 jobs / $17,070 ($222) — genuine — [job](https://www.upwork.com/jobs/~022120287337497903574); (c) HTML/CSS/JS website fixes + technical SEO, fixed $50, expert, 10 proposals, client 76 jobs / $260 ($3) (6 Nov); (d) WordPress custom-theme bug fixes, fixed $50, 25 proposals, client 115 / $3,632 ($32), rating 3.8 (31 Oct).
- "website fix": 10 results in 47 h but only 3 relevant, all WordPress: Divi improvements and bug fixes, fixed $50, 21 proposals at 33 h, 1 hired, client 17 jobs / $155 ($9), 11 reviews — farm-like — [job](https://www.upwork.com/jobs/~022126680892978966472); the Nigeria $5 event-site job; "Software engineer to troubleshoot and fix an existing website", $10-25/hr, expert, full-time, 30 proposals, client 4 jobs / $0.
- "mobile fix": 10 results in 147 h, 7 relevant: Wix one-page mobile layout $20 (16 proposals at 7.5 h); Fix mobile contact form $10 (38 proposals at 52 h, client 45 / $461 = $10/job, farm-like) — [job](https://www.upwork.com/jobs/~022126391457670244230); Framer navbar $10 (farm-like); WordPress 14 pages $25 (genuine); Squarespace CSS $10 (farm-like); WordPress mobile responsiveness fix $25 (53 proposals at 4.8 days, client 26 / $343 = $13/job, farm-like) — [job](https://www.upwork.com/jobs/~022125418400653978373); Shopify mobile responsiveness fix $20, entry (32 proposals at 6.4 days, 1 hired, client 209 / $4,034 = $19/job, 198 reviews, farm-like) — [job](https://www.upwork.com/jobs/~022124835508727471867).

Page speed
- "page speed": 8 jobs since 7 Sep, only 2 in the last 3 weeks: WooCommerce dev incl. page speed ($30/hr, expert, 96 proposals at 81 h) and WordPress/Elementor Page Speed, Core Web Vitals and cookie consent (hourly, client 19 jobs / $41,985, 137 proposals at 6.1 days, 0 hired) — [job](https://www.upwork.com/jobs/~022124959793587123183). Older: WP home page speed (53 proposals, hired 1, client 138 / $4,517 = $33/job, 136 reviews); Framer page speed $50 (13 proposals, client 3 / $150); Shopify 95+ score (29, client 4 / $37); Webflow page speed $10-30/hr (47); Mallorca WP mobile speed (38); Cloudflare + Squarespace hreflang and speed $25-47/hr (5 proposals, hired 2).
- "speed optimization" (9 relevant, 19-28 Nov): WP small task fixed $5, entry, new client, 11 proposals; WordPress/Elementor speed for local service site, mobile Core Web Vitals, fixed $500, 53 proposals at 7.2 days, 0 hired, client 2 jobs / $363 — [job](https://www.upwork.com/jobs/~022124546625739350471); Senior Shopify Liquid build + speed $40-70/hr (24, hired 1); WP hosting/plugins/security/speed fixed $20, expert (8 proposals, client 176 / $2,567 = $15/job — farm-like); WP car rental SEO + speed fixed $200, expert (29, client 2 / $895); WordPress speed optimization expert fixed $40 (29, hired 1, client 209 / $4,034, 198 reviews — farm-like); Shopify speed + Core Web Vitals, hourly, expert (47, hired 1, new client); WP speed + local SEO, hourly, expert (30, new client); "Website speed optimisation", hourly (22, hired 2, client 2 jobs / $47) — [job](https://www.upwork.com/jobs/~022123256176933344910).

### Inferences
- Counting only non-farm clients and only small scope on an existing site: WordPress about 5-6 in 4 days (7-page update $40; ad hoc Elementor freelancer; UI tweaks hourly; 14-page mobile fix $25; WooCommerce error $30; MySQL $50), Squarespace about 5-7 in 3.2 days (Mindbody help, $150 restyle, add two pages, finish site, icons/layout customisation, ecommerce optimisation — 4 of these come from clients with no history, so their quality is unknown), Shopify about 4-5 in 8 days, speed 4-6 in 10 days, Framer 1, Wix 1, Webflow 0, generic static HTML/CSS 1 in 30 days.
- Per unit of time Squarespace is at least as productive as WordPress for small jobs, because 7 of 10 "squarespace" titles are small-scope edits and none is a full build, while the "elementor" keyword is 80% builds, SEO or long-term roles.
- Generic platform-agnostic "CSS fix / mobile fix" is not a real niche on Upwork by title: almost every such job names a platform, and the few generic ones are either farm-like or heavily contested (77 proposals for $30).

### Gaps
- Only page 1 (10 results) per keyword; true weekly volume is higher. Skill-tag or category searches were not run.
- Divi was not searched as its own keyword (one Divi job surfaced via "website fix").
- "Core Web Vitals" and "PageSpeed" (one word) were not searched separately.
- For clients with no history I cannot tell genuine from fake; they are counted as "new".

## Q2. In which sub-niche is competition lowest when a job is 0-60 minutes old?

### Takeaway
It could not be measured directly: no relevant job in any sample was under 1 hour old at query time. The youngest data points show WordPress and Wix/Shopify builds already at 35-73 proposals after about 1.5 hours, while Squarespace jobs had 13 proposals at 3.7 hours and 15-32 after 1-3 days, the lowest of any sub-niche among genuine clients.

### Cited Findings
- WordPress/Elementor refresh, fixed $500: 73 proposals at about 1.3 h. — [job](https://www.upwork.com/jobs/~022127152966159574918)
- Wix-to-Shopify migration, fixed $700: 35 proposals at about 1.6 h. — [job](https://www.upwork.com/jobs/~022127149124186676448)
- Shopify theme redesign, $16-32/hr: 57 proposals at about 3 h. — [job](https://www.upwork.com/jobs/~022127128439682813333)
- Wix designer for an established client ($288k spent), hourly: 40 proposals at 3.2 h. — [job](https://www.upwork.com/jobs/~022127125178376712784)
- Webflow template to landing page, $20-42/hr: 25 proposals at 3.6 h. — [job](https://www.upwork.com/jobs/~022127119441045759878)
- Squarespace + Mindbody help, $12-24/hr: 13 proposals at 3.7 h, 3 already invited to interview. — [job](https://www.upwork.com/jobs/~022127118290268331232)
- Squarespace revamp, fixed $500: 48 proposals at 5 h (higher budget attracts more). — [job](https://www.upwork.com/jobs/~022127098661054457734)
- Squarespace $150 restyle: 32 proposals at 22.6 h; bid amounts recorded: min $120, avg $189.85, max $650 (basis unspecified by the API). — [job](https://www.upwork.com/jobs/~022126831476814065608)
- Micro-budget farm-like jobs get very few proposals: Wix redesign $15: 6 at 3.3 h; Wix landing $5: 4 at 5-8 h; Squarespace improvements $20: 8 at 37 h; Framer mobile fix $10: 12 at 95 h. — [Wix $15 job](https://www.upwork.com/jobs/~022127122817229991880)
- Median proposals on jobs older than a day: elementor 69, shopify theme 48, shopify fix 33, wordpress fix 30, framer 29.5, speed optimization 29, squarespace 27, webflow 24.5, wix 24.5 (the last two are pulled down by $5-20 farm-like jobs). — raw tables in Q1
- Jobs above 20 proposals: 9/10 elementor, 7/10 wordpress fix, 10/10 shopify theme, 7/10 squarespace (all 3 below 20 are under 42 h old or farm-like). — raw tables in Q1
- External, vendor data (not verified, own methodology): UpHunt reports web/software dev fixed-price jobs reach 5 proposals in about 9 minutes with a median of 13 applicants in the first hour, and that about 59% of all proposals a job ever gets arrive in the first hour. — [UpHunt speed by category](https://uphunt.io/blog/upwork-proposal-speed-by-category-2026); [UpHunt proposals per job](https://uphunt.io/blog/how-many-proposals-upwork-jobs-get-2026)

### Inferences
- Any job with a normal budget ($100+) or an attractive hourly range passes 20 proposals within the first 1-3 hours in every sub-niche. In WordPress it appears to happen within the first hour (73 at 1.3 h).
- Squarespace small jobs with hourly ranges of $10-24 are the slowest to fill among genuine clients (13 at 3.7 h; 15 at about 40 h; 20 at 80 h), so a bid inside the first hour would likely be among the first 5-10.
- Low proposal counts on $5-20 jobs are not an opportunity signal; they reflect that experienced freelancers skip them.

### Gaps
- No direct 0-60 minute measurement. It needs repeated polling of the newest results (for example every 15 minutes for a day), which the call budget did not allow.
- `proposals_max` filtered searches were not run because of rate limits.
- Proposal tier and unanswered invites were returned as unavailable by the API.

## Q3. What does a genuine client actually set for a one-section / one-page fix?

### Takeaway
Genuine clients set $25-50 fixed for a single small fix and $100-200 for a multi-page restyle, or $10-24/hr for ad hoc work. Budgets of $5-20 came almost exclusively from farm-like or brand-new clients.

### Cited Findings
- $25 fixed for mobile fixes on all 14 pages of a WordPress site, 2-day deadline; client has 166 jobs, $37,363 spent, 88% hire rate; bids recorded min $15 / avg $23.81 / max $25; already hired 1. Client rating is 4.48 and one recent 1-star review alleges non-payment of an agreed amount. — [job](https://www.upwork.com/jobs/~022125676601382733900)
- $30 fixed for a WooCommerce critical error + cart layout (client 1,241 jobs, $51,785). — [job](https://www.upwork.com/jobs/~022126930619621317856)
- $30 fixed for a static HTML/CSS mobile font-scaling fix (client 77 jobs, $17,070). — [job](https://www.upwork.com/jobs/~022120287337497903574)
- $30 fixed for a Shopify image display fix (client 122 jobs, $8,508). — [job](https://www.upwork.com/jobs/~022125230308374305323)
- $40 fixed for updating 7 WordPress/Elementor pages + 2 HTML pages from a ready package; marked expert; 2 hired. — [job](https://www.upwork.com/jobs/~022126625164743285984)
- $150 fixed for restyling an existing Squarespace site from a written brief in 2 working days + 1 round of amendments; client 14 jobs, $1,710, 50% hire rate, 4.97 rating; bids min $120 / avg $189.85 / max $650 (basis unspecified). — [job](https://www.upwork.com/jobs/~022126831476814065608)
- Hourly small-fix roles from genuine or new clients: $10-15 (finish Squarespace site), $11-15 (Elementor ad hoc), $12-24 (WP UI tweaks; Squarespace + Mindbody), $10-20 (Shopify theme fixes; recorded bids min $6.99 / avg $13.77 / max $20), $15-20 (Framer edits). — raw tables in Q1; [Shopify job](https://www.upwork.com/jobs/~022125968303918539484)
- Farm-like budgets for the same kind of task: Framer navbar/hero mobile fix $10; Squarespace mobile + CSS fixes $10; Webflow nav links $10; WP mobile responsiveness $25; Shopify mobile fix $20; Wix one-page mobile fix $20; WP event site fixes $5. — raw tables in Q1; [Framer $10 job](https://www.upwork.com/jobs/~022125738192803399756)

### Inferences
- The market price for a one-page fix from a real buyer is about $25-50 fixed. At the freelancer's $10/hr rate that is 2.5-5 hours, so his rate is in line with, not below, what clients set.
- Budget alone does not separate genuine from farm-like ($25 appears in both groups); the $/job ratio and reviews-per-job count do.

### Gaps
- Final contract amounts are not visible; only posted budgets and unlabeled bid statistics.
- Only one genuine Squarespace fixed-price small job ($150) was observed, so a Squarespace "one-section fix" price from a genuine client is not established.

## Q4. Which sub-niches are dominated by review-farm-like clients or by full builds?

### Takeaway
Webflow, Framer and Wix are dominated by full builds at the top end and farm-like $5-20 posts at the bottom, with almost nothing genuine in between. The cross-platform "mobile fix" wording is the single most farm-saturated pattern (5 of 7 relevant jobs), and the same few client accounts post it across Framer, Squarespace, WordPress, Webflow and Shopify.

### Cited Findings
- Webflow: 5 of 10 full builds/redesigns, 3 farm-like, 0 genuine small fixes. Framer: 6 of 10 builds, 3 farm-like, 1 genuine small-fix role. Wix: 5 of 10 builds or large projects, 3 farm-like/micro, 4 new or $0 clients, 1 genuine. — raw tables in Q1
- Elementor keyword: 3 builds/rebuilds + 3-4 SEO or long-term roles out of 10; only 2 small fixes. — raw tables in Q1
- Verified farm-like example: client in Nigeria with 31 jobs posted, 27 contracts, $405.81 total spend (about $15 per contract), 84% hire rate, 25 reviews at 5.0. The $10 "Framer site looks broken on mobile" job was contracted twice (26-27 Nov and 27-28 Nov), each closed within about 1-1.5 days with 5 stars both ways. The same client simultaneously has open jobs for a WordPress event site ($5), a Squarespace 7.1 mobile layout fix and a GoHighLevel consultant, and earlier closed jobs in WordPress speed, virtual assistance and Instagram design. Bids recorded min $8.50 / avg $9.88 / max $10. — [job](https://www.upwork.com/jobs/~022125738192803399756)
- Other repeat farm-like accounts seen in more than one niche: US client 261 jobs / $7,168 / 268 reviews (Shopify-TikTok fix $5, PHP bug $10); US client 209 jobs / $4,034 / 198 reviews (WordPress speed $40, Shopify mobile fix $20); US client 63 jobs / $393 / 44 reviews (Webflow hero $10, Squarespace CSS fixes $10). — [example 1](https://www.upwork.com/jobs/~022126733133042613677); [example 2](https://www.upwork.com/jobs/~022124835508727471867); [example 3](https://www.upwork.com/jobs/~022126182021480949696)
- Single-niche farm-like accounts: Nigeria 73 jobs / $1,540 / 74 reviews and Nigeria 32 / $504 / 43 reviews (Squarespace); Nigeria 37 / $470 / 33 and Nigeria 21 / $987 / 58 reviews (Webflow); Algeria 157 / $3,692 / 140 (Wix); GBR 82 / $2,264 / 71 (Framer SEO); UK 45 / $461 / 20, UK 17 / $155 / 11, US 26 / $343 / 16, US 176 / $2,567 / 17 (WordPress). — raw tables in Q1
- These accounts do pay and do leave feedback (hires and 5-star reviews are recorded), and they frequently mark $5-20 jobs as "expert". — [job](https://www.upwork.com/jobs/~022125738192803399756)
- Upwork's own guidance lists reviews that seem fake and budgets far below market rate as client red flags. — [Upwork client red flags](https://www.upwork.com/resources/client-red-flags)
- Squarespace: 0 of 10 full builds; 2 of 10 farm-like; 5 of 10 from clients with no spend history. WordPress fix: 2 of 10 farm-like, 8 established. Shopify: 2 of 10 farm-like (one account), established clients dominate but 6-7 of 10 are builds, CRO, ads or long-term roles. — raw tables in Q1

### Inferences
- Farm-like accounts imitate exactly the wording a newcomer would search for ("looks broken on mobile", "minor updates to my existing website", "small, clearly defined project"), so title-keyword alerts for small fixes will be heavily polluted. A filter of roughly "client spend per posted job >= $50, or a new client with a specific site/problem described" removes most of them.
- A $10 contract from such an account would produce a real paid contract and a 5-star review quickly, but it is a pattern Upwork itself flags, so it carries account risk and should be the report writer's explicit call, not a default recommendation.
- One of the three Squarespace jobs the account has already applied to (Nigeria, $20, 32 jobs / $504) matches the farm-like pattern.

### Gaps
- Intent cannot be proven from the data; "farm-like" is a statistical label.
- I found no reliable 2026 source quantifying how widespread review-exchange accounts are on Upwork; the web search returned only forum posts and vendor blogs.
- Whether Upwork penalises freelancers who take such contracts was not researched.

## Q5. Which sub-niche best fits this freelancer, and what proof is he missing?

### Takeaway
Squarespace fixes / custom CSS is the best fit: highest share of small jobs on existing sites, no full builds, the lowest early proposal counts among genuine clients, hourly ranges that include $10/hr, and observed jobs with no qualification filters. The missing proof is live Squarespace client sites, since practice-only work is all he has; WordPress mobile/CSS fixes are the higher-volume second choice but carry 2-3 times the competition and he has no WordPress proof at all.

### Cited Findings
- Squarespace sample: 7 of 10 small-scope edits, 0 builds, median 27 proposals, hourly ranges $10-15, $12-24, $15-30. — raw table in Q1
- The genuine $150 Squarespace job sets no filters: English "Any", min earnings "Any", JSS 0, Rising Talent not required, no location preference; it does ask to "provide examples of previous Squarespace work". Cost 18 Connects. — [job](https://www.upwork.com/jobs/~022126831476814065608)
- The genuine $25 WordPress mobile-fix job also sets no qualification filters and prefers Asia/Europe (Ukraine matches). Cost 14 Connects. — [job](https://www.upwork.com/jobs/~022125676601382733900)
- The genuine Shopify theme-fix job blocks a newcomer: min earnings $10,000+, JSS 80+, Rising Talent, preferred country Philippines, conversational English, 5 screening questions including "share 2-3 live Shopify stores you built or fixed". Cost 26 Connects. — [job](https://www.upwork.com/jobs/~022125968303918539484)
- "Expert" level is set on 6 of 10 elementor jobs, 4 of 10 wordpress fix, 5 of 10 shopify fix, 2 of 10 squarespace, 3 of 10 wix, 5 of 10 webflow, 3 of 10 framer. — raw tables in Q1
- No job in the samples stated a call requirement in the visible snippet; several had attention checks ("start your proposal with the word ..."). — [example](https://www.upwork.com/jobs/~022125094640318030037)
- Speed work is contested and proof-heavy: 96 and 137 proposals on the two recent "page speed" titles; clients specify target scores (85-90, 95+) or named stacks (Elementor + LiteSpeed Cache). — [job](https://www.upwork.com/jobs/~022124959793587123183); [job](https://www.upwork.com/jobs/~022115900450076829662)
- Connects: balance 97; observed costs 11, 14, 18 and 26 per proposal, so about 4-7 more proposals at current balance. — [job](https://www.upwork.com/jobs/~022126831476814065608)
- The account has already applied to 3 of the 10 newest Squarespace jobs and 1 Wix job. — raw tables in Q1
- Third-party guide (unverified, vendor): small-budget clients ($50-500) care more about whether the specific problem is solved than about track record. — [aiproposer guide](https://aiproposer.com/guides/win-first-upwork-client)
- Upwork's own guide suggests building sample projects when there is no client work to show. — [Upwork guide](https://upwork.com/resources/how-to-become-a-freelancer)

### Inferences
- Fit ranking for this profile: (1) Squarespace fixes/custom CSS; (2) WordPress/Elementor mobile and CSS fixes, as a volume backup once he has any proof on a WP site; (3) page speed as an add-on service, not an entry niche; (4) Shopify theme fixes, where demand is real but genuine clients filter on earnings/JSS and ask for live stores; (5) Wix, Webflow, Framer and generic CSS — too few genuine small fixes.
- Missing proof for Squarespace: 2-3 live Squarespace 7.1 URLs with before/after of a mobile or custom-CSS fix, plus a short code snippet. He can produce these on his practice site or a trial site; clients ask for "examples of previous Squarespace work", not for reviews.
- Missing proof for WordPress: any Elementor/Divi site he has edited. Missing for Shopify: live store edited via theme code (his own store counts only if it is on Shopify). Missing for speed: before/after PageSpeed reports.
- His strengths map well to the Squarespace jobs that mention code: custom CSS, a JavaScript code review of AI-built membership libraries ($25-40/hr, 32 proposals), widget/embed integration.
- The written-English-only constraint was not contradicted by any sampled job, but full descriptions were read for only 4 jobs.

### Gaps
- Win probability for a 0-review profile cannot be measured from job data; no proposal-outcome data for the account was pulled (not in scope, read-only job search only).
- The description of the Squarespace $150 job's attached brief was not read.
- No reliable 2025-2026 source was found on first-contract rates for new freelancers in website-fix niches; web results were Upwork marketing pages and vendor blogs.
- Only 4 jobs were opened in full, so stated requirements are known in detail for those 4 only; search results do not expose qualification filters.
