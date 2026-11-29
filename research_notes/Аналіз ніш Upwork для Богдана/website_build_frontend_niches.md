# Upwork niches: building websites and front-end development (live data, 2026-11-29)

> **Data coverage.** Two runs on the same evening, both through `mcp__Upwork__upwork__find_jobs` (read-only), `verified_payment_only: true`, `sort: recency`, `limit: 10`.
> Run 1 (about 23:10 UTC): title searches "landing page" and "figma to html". Run 2 (23:24-23:50 UTC): title searches "lovable", "base44", "bolt", "react", "next.js", "figma", "html css", "email template", "klaviyo", "small business website", "website" (fixed, budget_max 200), "booking website", "appointment", plus 4 `get` calls for `client_record` and full descriptions. Run 2 used its whole budget of 22 calls (5 of them were rate-limit refusals).
>
> **How to read the numbers.** Every keyword is one page of the 10 newest title matches, so shares such as "4 of 10" are indicative, not statistics. Ages are hours between `published_date` and the query time. "Spend per job" = `total_spent / total_posted_jobs` from the search result. Client classes: *genuine* = real spend history at roughly $80+ per posted job; *farm-like* = dozens to hundreds of posted jobs at under about $30 per job, usually with a review count close to the job count; *brand-new* = no spend shown or a single job; *low-spend* = a few jobs and under about $100 per job.
> Title search undercounts real demand (jobs that mention the keyword only in the description or skills are missed), and it matches loosely: "website" also returned "web scraping" and "web app" jobs, "bolt" returned mechanical engineering. Posting rates below are therefore lower bounds for true demand and upper bounds for the *relevant* work under that keyword.
> The search URLs given as sources are the web equivalents of the MCP queries; they were not opened. Per-job links come from the tool output (tracking parameters removed).

## Which sub-niches have the most genuine jobs under $200 per day/week?

### Takeaway
By raw volume of small fixed-price postings, "website" at up to $200 wins by far (10 title matches in 5.5 hours, 4 of them site builds), but none of those 4 came from an established genuine client and 3 of 4 wanted WordPress or Wix or were a trap. Stack-matched small jobs with real budgets appear most often under "react" / "next.js" (3 front-end fix or reskin jobs at $100-161 in about 2.5 days); the Lovable/Base44/Bolt family adds about 2.6 title matches a day, but its only sub-$200 fixes are $15-50, mostly from farm-like or brand-new clients.

### Cited Findings

Posting frequency per keyword (10 newest title matches, verified payment only):

| Keyword | Newest to 10th newest | Rate | Relevant to this freelancer in the 10 | Source |
|---|---|---|---|---|
| "website", fixed, budget up to $200 | 11-29 16:17 to 21:49 = 5.5 h | about 44/day (Sunday evening UTC, short window) | 4 site builds: 1 hand code, 1 Next.js, 1 WordPress, 1 Wix | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28website%29&sort=recency&t=1&amount=0-200) |
| "react" | 11-28 12:59 to 11-29 18:05 = 29 h | 8.2/day | 5 web (the other 5 are React Native), 3 small fixed web jobs | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28react%29&sort=recency) |
| "landing page" (run 1) | 11-28 08:20 to 11-29 19:16 = 35 h | 6.9/day | 1 hand-coded HTML/CSS | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28landing%20page%29&sort=recency) |
| "figma" | 11-28 00:43 to 11-29 22:11 = 45.5 h | 5.3/day | 1 conversion (Shopify); 9 are UI/UX design | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28figma%29&sort=recency) |
| "klaviyo" | 11-27 09:18 to 11-29 20:04 = 59 h | 4.1/day | 0 HTML coding; all marketing, flows, design | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28klaviyo%29&sort=recency) |
| "next.js" | 11-27 04:14 to 11-29 21:36 = 65 h | 3.7/day | 3 small fixed jobs ($120-161), rest large or senior | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28next.js%29&sort=recency) |
| "lovable" | 11-24 12:22 to 11-29 16:49 = 5.2 days | 1.9/day | 7 dev jobs on existing Lovable apps, 1 of them under $200 | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28lovable%29&sort=recency) |
| "email template" | 11-14 to 11-26 = 12.1 days | 0.8/day | 1 pure HTML coding (ActiveCampaign) | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28email%20template%29&sort=recency) |
| "booking website" | 11-14 to 11-29 = 15.1 days | 0.7/day | 8 builds: WordPress 3, Wix 1, Webflow 1, PHP 1, API 1, unknown 1 | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28booking%20website%29&sort=recency) |
| "base44" | 11-13 to 11-29 = 15.7 days | 0.6/day | 5 fix/finish jobs, 2 under $200 (both $15) | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28base44%29&sort=recency) |
| "small business website" | 11-05 to 11-29 = 23.9 days | 0.4/day | 4 builds, all WordPress/Elementor/Webflow; 5 are sales or cold-calling roles | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28small%20business%20website%29&sort=recency) |
| "html css" | 10-20 to 11-21 = 32.7 days | 0.3/day; newest match is 8 days old | 4 hand-code jobs | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28html%20css%29&sort=recency) |
| "bolt" | whole index: 3 results, `hasMore: false` | 1 relevant job in about 5 weeks | 1 (Bolt.new bug fix, $20) | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28bolt%29&sort=recency) |
| "figma to html" (run 1) | whole index: 1 result | n/a | 1 (an email template job) | [job](https://www.upwork.com/jobs/~022123006639950003298) |
| "appointment" | 9 of 10 posted within 3.5 h | n/a | 0: all 10 are cold callers or appointment setters | [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28appointment%29&sort=recency) |

Fixed-price budgets per keyword (only fixed jobs on the page):

| Keyword | Fixed budgets seen | Median | Under $200 | Hourly ranges seen |
|---|---|---|---|---|
| "website" up to $200 (4 build jobs) | $15, $25, $140, $150 | $82.50 | 4 of 4 (filter) | none (fixed only) |
| "react" | $5, $50, $100, $140, $500, $1,000 | $120 | 4 of 6 | $8-24, $10-20, $20-30 |
| "next.js" | $120, $140, $161, $1,000, $2,200, $4,000 | $580.50 | 3 of 6 | $15-75, $15-25, $3 |
| "lovable" | $50, $100, $300, $6,000, $10,000 | $300 | 2 of 5 | $12-20, $15-28, $25-47 |
| "base44" | $15, $15, $1,500, $10,000 | $757.50 | 2 of 4 | $3, $5-25, $8-15, $12-24 |
| "html css" | $8, $30, $50, $50, $50, $80, $550 | $50 | 6 of 7 | $10-15, $15-35, $20-60 |
| "email template" (relevant only) | $5, $5, $3,000, $5,000 | $1,502.50 | 2 of 4 | $10-35, $25-50 |
| "klaviyo" | $5, $15, $100, $245, $400, $400, $450 | $245 | 3 of 7 | $10-50, $40-120 |
| "booking website" (builds only) | $15, $50, $150, $1,000, $1,600, $7,500 | $575 | 3 of 6 | $20-40 |
| "landing page" (run 1) | $5, $10, $50, $50, $500 | $50 | 4 of 5 | $3-10, $5-15, $6-12, $20-42, $25-47 |

Jobs under $200 that match his stack, with client class (all found in run 2):

- $140 fixed, front-end fixes on a Next.js/React roofing-reports site, "expert" level; client USA with no history shown (brand-new); 54 proposals at 6.6 h and 1 freelancer already hired — [job](https://www.upwork.com/jobs/~022127083243802918317)
- $100 fixed, React + Tailwind homepage reskin of a live esports site, "expert" level; client Singapore, `client_record`: 1 job posted, 0 contracts, hire rate 0% (brand-new); 18 proposals at 34.5 h, 1 interviewing, 0 hired; bid amounts recorded $75-150, average $99.45 (unit unspecified by the API) — [job](https://www.upwork.com/jobs/~022126656814264037320)
- $161 fixed, audit, bug fixes and deployment of an existing Next.js SaaS; client India, 1 job posted (brand-new); 48 proposals at about 25 h, 0 interviewing — [job](https://www.upwork.com/jobs/~022126391884584373653)
- $120 fixed, paid usability study for developers who ship React/Next.js or WordPress sites (2 hires wanted); client India, $264,847.66 spent over 53 jobs (genuine); 23 proposals at 43 h, 2 already hired — [job](https://www.upwork.com/jobs/~022126537045297646997)
- $80 fixed, static two-page HTML/CSS site plus Impressum/Datenschutz pages and a PHP contact form, no external requests (GDPR); client Germany, `client_record`: 1 job posted, 0 contracts (brand-new); 58 proposals at 11.7 days, 1 interviewing, 0 hired; bid amounts recorded $50-600, average $89.73 (unit unspecified) — [job](https://www.upwork.com/jobs/~022122914392106852806)
- $30 fixed, fix mobile font scaling on a hand-coded landing page on HostGator; client Canada, $17,069.67 over 77 jobs, about $222 per job (genuine); 77 proposals at 19 days, 0 hired — [job](https://www.upwork.com/jobs/~022120287337497903574)
- $50 fixed, add a booking calendar with reservation requests to a website (skill tag WordPress); client USA, no history (brand-new); 57 proposals at 10.4 days, 0 hired — [job](https://www.upwork.com/jobs/~022123400174619261962)
- $150 fixed, complete an existing travel booking site (PHP/MySQL/Stripe); client Australia, $1,217.37 over 15 jobs, about $81 per job (genuine, small); 66 proposals at 9.1 h — [job](https://www.upwork.com/jobs/~022127049763998069328)
- $50 fixed, "Lovable AI mobile app development" on three existing Lovable/Supabase apps; client India, 2 jobs, no spend (brand-new); 13 proposals at 4.3 days, 2 interviewing — [job](https://www.upwork.com/jobs/~022125627027403186410)
- $20 fixed, fix a bug in a Bolt.new + Supabase website; client India, no history (brand-new); 21 proposals at 7 days, 4 interviewing, 0 hired — [job](https://www.upwork.com/jobs/~022124614674808855198)
- $15 fixed, Base44 dashboard label fix; client US, `client_record`: 59 jobs posted, 44 contracts, hire rate 75%, $437.10 total spend (farm-like, about $10 per contract); 16 proposals at 26.6 h — [job](https://www.upwork.com/jobs/~022126779972161644422)
- $15 fixed, Base44 button bug; client US, 154 jobs, $2,374.81, 128 reviews, about $15 per job (farm-like); 22 proposals, 1 hired — [job](https://www.upwork.com/jobs/~022121325154675681009)
- $25 fixed, "Website developer expert (must know programming)": 15+ pages, custom code, free hosting, domain connection, paid in $5 milestones; client US, `client_record`: 211 jobs posted, 78 contracts, hire rate 33%, $979.35 total spend (farm-like, about $12.50 per contract); 6 proposals at 1.9 h — [job](https://www.upwork.com/jobs/~022127158039866716104)
- $8 fixed, personal portfolio site in HTML/CSS/JS or React for a student; client Bangladesh, no history; 19 proposals at 9.8 days, 3 interviewing — [job](https://www.upwork.com/jobs/~022123641168481624277)

Client mix per keyword (10 jobs each unless stated; classes as defined above, borderline cases assigned by spend per job):

| Keyword | Genuine | Farm-like or serial low-spend | Brand-new or low-spend | Jobs with a hire |
|---|---|---|---|---|
| "react" | 4 | 0 | 6 | 3 |
| "next.js" | 6 | 0 | 4 | 4 |
| "lovable" | 3 | 0 | 7 | 0 |
| "base44" | 3 | 4 | 3 | 2 |
| "figma" | 6 | 1 | 3 | 2 |
| "html css" | 4 | 3 | 3 | 1 |
| "email template" (9 relevant) | 6 | 1 | 2 | 2 |
| "klaviyo" | 4 | 1 | 5 | 1 |
| "small business website" (4 builds) | 0 | 0 | 4 | 1 |
| "website" up to $200 (4 builds) | 0 | 3 | 1 | 1 |
| "booking website" (8 builds) | 2 | 1 | 5 | 2 |
| "landing page" (run 1) | 1 (+2 borderline) | 3 | 4 | 1 |

Run 1 detail kept in full: the 10 "landing page" jobs (ages against 23:10 UTC):

| # | Published (UTC) | Age h | Title (short) | Stack wanted | Budget | Level | Proposals | Interviewing / hired | Client: country, jobs posted, spent, reviews | Spend per job | Class |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 11-29 19:16 | 3.9 | Webflow template to one-page landing page | Webflow | $20-42/hr | intermediate | 25 | 2 / 0 | US, 9, $55.99, 1 | $6 | low-spend |
| 2 | 11-29 18:19 | 4.9 | Multi WordPress landing page redesign | WordPress/Elementor | $10 fixed | entry | 17 | 1 / 1 | US Virgin Islands, 339, $6,913.45, 375 | $20 | farm-like |
| 3 | 11-29 17:43 | 5.5 | Wix landing page | Wix | $5 fixed | expert | 4 | 0 / 0 | Nigeria, 2, no spend, 0 | n/a | brand-new |
| 4 | 11-29 08:50 | 14.3 | GoHighLevel landing page, funnel, automation | GoHighLevel | $50 fixed | intermediate | 20 | 0 / 0 | India, 59, $3,375.60, 197 | $57 | borderline |
| 5 | 11-29 07:29 | 15.7 | UI/UX designer for SaaS landing page | design | $25-47/hr | expert | 22 | 0 / 0 | Armenia, 4, no spend, 0 | n/a | brand-new |
| 6 | 11-29 01:00 | 22.2 | Google Ads specialist, chiropractic clinic | Google Ads | $3-10/hr | expert | 17 | 8 / 0 | Australia, 27, $875.20, 12 | $32 | borderline |
| 7 | 11-28 21:20 | 25.8 | Local SEO landing pages coded into a Pinegrow site | HTML/CSS | $5-15/hr | expert | 12 | 1 / 0 (1 offer out) | USA, 2, no spend, 0 | n/a | brand-new |
| 8 | 11-28 19:45 | 27.4 | GHL mobile landing page with quiz funnel | GoHighLevel | $50 fixed | intermediate | 33 | 0 / 0 | Australia, 28, $17,096.49, 9 | $611 | genuine |
| 9 | 11-28 19:32 | 27.6 | WordPress landing page | WordPress | $500 fixed | expert | 68 | 0 / 0 | US, no history | n/a | brand-new |
| 10 | 11-28 08:20 | 38.8 | "Tell me why this landing page sucks" (3-min Loom) | art direction | $6-12/hr | entry | 21 | 6 / 0 | USA, 116, $481.93, 7 | $4 | serial low-spend |

- Rows above — individual jobs: [1](https://www.upwork.com/jobs/~022127119441045759878), [2](https://www.upwork.com/jobs/~022127105119049372541), [3](https://www.upwork.com/jobs/~022127050752201202912), [4](https://www.upwork.com/jobs/~022126962098896379034), [5](https://www.upwork.com/jobs/~022126941256979064710), [6](https://www.upwork.com/jobs/~022126843784088671101), [7](https://www.upwork.com/jobs/~022126743053374725344), [8](https://www.upwork.com/jobs/~022126764384575225261), [9](https://www.upwork.com/jobs/~022126761039387098541), [10](https://www.upwork.com/jobs/~022126591900448201882)
- Stack split in "landing page": Webflow 1, WordPress 2, Wix 1, GoHighLevel 2, design 1, Google Ads 1, art direction 1, plain HTML/CSS 1 — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28landing%20page%29&sort=recency)

### Inferences
- Under-$200 jobs that match his stack AND come from a client with real spend history were 3 across all of run 2 (the $120 usability study, the $30 mobile-scaling fix, the $150 travel-site completion). Most small stack-matched jobs come from brand-new clients, which is normal for this price band and is not by itself a warning sign: a brand-new client hired on the $140 roofing job within 6.6 hours.
- Rough weekly estimate of stack-matched fixed jobs at $200 or less, from title matches only: React/Next.js about 6-10 a week (3 seen in roughly 2.5 days across two overlapping keywords); Lovable/Base44/Bolt about 2-3 a week (4 seen in about 16 days, plus hourly fix jobs without a stated cap); hand-coded HTML/CSS sites about 1-2 a week (4 in 33 days under "html css", 1 in 5.5 h under "website"); booking pages about 1 a week; HTML email coding under 1 a week. These are extrapolations from single pages and one weekend evening.
- The "website up to $200" stream is large (dozens of title matches a day) but the build jobs in it are mostly WordPress/Wix and mostly from farm-like or agency-reseller clients.

### Gaps
- Weekday volume: all data was collected on a Sunday evening UTC; weekday posting rates are probably higher but were not measured.
- Description-only matches (for example jobs that say "built with Lovable" only in the body) are invisible to title search; true volume of sub-niches E and C is higher by an unknown factor.
- "v0" and "cursor" keywords were not run (no budget left).
- Only 1 page per keyword; no pagination.

## Where is competition lowest and where is it hopeless (50+ proposals within hours)?

### Takeaway
Hopeless within hours: anything described as a simple site or refresh for a small business with a real budget (73 proposals in 2.2 h on a $500 Elementor refresh), full-stack or "finish my SaaS" jobs (54-168 proposals within 7-31 h) and Lovable jobs with a budget (69 in 6.6 h). Lowest: micro-budget fixes ($5-25: 4-7 proposals in the first 2-6 h) and narrowly specified front-end tasks that ask for proof in the proposal (18 proposals in 34.5 h on the $100 React + Tailwind reskin).

### Cited Findings

Fast pile-ups (age at query, proposals):
- 73 proposals at 2.2 h: $500 Elementor refresh for an electrical business, client AUS $429.38 over 6 jobs — [job](https://www.upwork.com/jobs/~022127152966159574918)
- 36 at 1.9 h: Next.js full-stack automation, $15-75/hr, client Germany $2,208.43 over 11 jobs, rating 3.56 — [job](https://www.upwork.com/jobs/~022127154647133068442)
- 31 at 1.3 h and 23 at 1.4 h: two Figma UI/UX design jobs — [job](https://www.upwork.com/jobs/~022127163642210090413), [job](https://www.upwork.com/jobs/~022127117258725313941)
- 80 at 5.4 h: React Native app, $8-24/hr, client Canada $139,090.60 over 41 jobs — [job](https://www.upwork.com/jobs/~022127101657591064454)
- 69 at 6.6 h: move a Lovable site to AWS, $10,000 fixed, client US with 1 job — [job](https://www.upwork.com/jobs/~022127082573021523912)
- 54 at 6.6 h, already hired: $140 Next.js/React fixes — [job](https://www.upwork.com/jobs/~022127083243802918317)
- 37 at 7.0 h: $150 WordPress therapist site for a Nigerian web agency (26 jobs, $478.58) — [job](https://www.upwork.com/jobs/~022127080303946112154)
- 66 at 9.1 h: $150 travel booking site completion — [job](https://www.upwork.com/jobs/~022127049763998069328)
- 44 at 9.6 h: Webflow lead-booking site for a flooring company, hourly, brand-new US client — [job](https://www.upwork.com/jobs/~022127042588508691610)
- 112 at 11 h: React + Supabase web app maintenance, $10-20/hr, client US $209,850.11 over 86 jobs — [job](https://www.upwork.com/jobs/~022127017589323081606)
- 168 at 31 h: finish a Next.js + Supabase + Stripe SaaS, $4,000 — [job](https://www.upwork.com/jobs/~022126716395536043413)
- 233 at 62 h: React Native + Next.js MVP, hourly — [job](https://www.upwork.com/jobs/~022126242882119323029)
- Lovable jobs at 2.8-5.5 days: 114, 44, 145, 77, 77, 70, 137 proposals; the two exceptions are 13 ($50 fixed) and 11 (hourly, full-time, "expert") — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28lovable%29&sort=recency)
- Small business website builds: 125 proposals at 2.8 days ($20-30/hr basic site + SEO), 79 at 16 days (WordPress consulting site, 1 hired), 111 at 24 days (WordPress/Webflow ongoing) — [job](https://www.upwork.com/jobs/~022126187151999562320), [job](https://www.upwork.com/jobs/~022121267225383536380), [job](https://www.upwork.com/jobs/~022118491205713226885)
- Booking: 284 proposals at 3 days on a $7,500 redesign with booking integration; 115 at 6.3 days on a WordPress booking/payment site — [job](https://www.upwork.com/jobs/~022126110015876081600), [job](https://www.upwork.com/jobs/~022124889317196046549)

Slow or thin competition:
- 6 at 1.9 h: $25 hand-coded 15+ page site (farm-like client) — [job](https://www.upwork.com/jobs/~022127158039866716104)
- 6 at 4.2 h: $15 Wix redesign, client Algeria, 157 jobs, $3,691.50, 140 reviews — [job](https://www.upwork.com/jobs/~022127122817229991880)
- 7 at 3.6 h: $15 Klaviyo holiday campaigns, client Pakistan $55.25 over 10 jobs — [job](https://www.upwork.com/jobs/~022127131688108487248)
- 22 at 8.2 h: $50 TypeScript/React security review, brand-new Qatar client — [job](https://www.upwork.com/jobs/~022127014256865899088)
- 16 at 11 h: Base44 telehealth build, hourly, client Nigeria $45.87 over 4 jobs — [job](https://www.upwork.com/jobs/~022127016271920692653)
- 16 at 26.6 h: $15 Base44 label fix — [job](https://www.upwork.com/jobs/~022126779972161644422)
- 18 at 34.5 h: $100 React + Tailwind reskin, 1 interviewing — [job](https://www.upwork.com/jobs/~022126656814264037320)
- 16 at 41 h, 1 hired: $80 Figma to Shopify, client India $30 over 2 jobs — [job](https://www.upwork.com/jobs/~022126563265691307413)
- 21 at 7 days: $20 Bolt.new bug fix — [job](https://www.upwork.com/jobs/~022124614674808855198)
- 23 at 11.5 days, 6 interviewing, 0 hired: Figma to ActiveCampaign HTML email — [job](https://www.upwork.com/jobs/~022123006639950003298)
- 6 at 8.2 days, 2 hired: $5 Klaviyo launch email, client Nigeria, 62 jobs, $407.10, 57 reviews — [job](https://www.upwork.com/jobs/~022124205879184087710)
- Run 1 "landing page": 25 at 3.9 h (Webflow), 17 at 4.9 h with a hire ($10 WordPress), 4 at 5.5 h ($5 Wix), 12 at 25.8 h with an offer out (HTML/CSS in Pinegrow), 33 at 27.4 h ($50 GHL), 68 at 27.6 h ($500 WordPress) — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28landing%20page%29&sort=recency)

Speed of decisions:
- Hires already made at 6.6 h ($140 Next.js fixes), 14.3 h ($5 React Native build fix), 4.9 h ($10 WordPress landing pages), 26 h (Node + React senior role), 41 h ($80 Figma to Shopify), 43 h ($120 usability study, 2 hired) — [job](https://www.upwork.com/jobs/~022127083243802918317), [job](https://www.upwork.com/jobs/~022126966673307871110), [job](https://www.upwork.com/jobs/~022127105119049372541), [job](https://www.upwork.com/jobs/~022126785023005315965), [job](https://www.upwork.com/jobs/~022126563265691307413), [job](https://www.upwork.com/jobs/~022126537045297646997)
- Small hand-code jobs that sat for 10-19 days with 57-77 proposals and no hire: $80 German static site, $50 booking calendar, $30 mobile-scaling fix — [job](https://www.upwork.com/jobs/~022122914392106852806), [job](https://www.upwork.com/jobs/~022123400174619261962), [job](https://www.upwork.com/jobs/~022120287337497903574)
- A proposal costs 11 Connects on each of the four small fixed jobs opened with `get` (budgets $15, $25, $80, $100 all showed `connects_cost: 11`); the account balance shown was 97 Connects — [job](https://www.upwork.com/jobs/~022126656814264037320), [job](https://www.upwork.com/jobs/~022122914392106852806), [job](https://www.upwork.com/jobs/~022126779972161644422), [job](https://www.upwork.com/jobs/~022127158039866716104)

### Inferences
- Proposal count tracks how many people could do the job, not the budget: "simple website", "WordPress", "full-stack" and "Lovable developer" wording draws 50-150; a task that names an exact stack and asks for live links plus a concrete suggestion (the $100 reskin) drew 18 in a day and a half.
- With 97 Connects at 11 per proposal the account has about 8 proposals. That rules out spraying and argues for applying only to well-matched jobs that are a few hours old at most.
- Jobs that are generic and cheap (hand-coded one-pager, booking calendar) collect 57-77 proposals and often end with no hire at all, so their real win probability is worse than the proposal count suggests.
- Clients who do hire on small jobs decide within about 5-40 hours.

### Gaps
- No job was observed in its first hour; the youngest were 1.3-2.2 h old. First-hour counts need repeated polling.
- `proposals_tier` and unanswered-invite data were returned as unavailable by the API on all `get` calls.

## What do genuine clients pay for a 3-5 page site, a Figma conversion, an email template, a vibe-coded app fix?

### Takeaway
Observed posted budgets from clients who look real: a small static or 3-5 page site $80-500 (hand-coded at the bottom, WordPress/Elementor at the top); a small front-end reskin or fix on React/Next.js $100-161; a Figma conversion $80 for Shopify pages or hourly work for email; HTML email coding is paid hourly ($15-35) or as large systems ($3,000), not as $50-150 one-offs; vibe-coded app fixes split into $15-50 micro-fixes (mostly farm-like or brand-new clients) and $12-47/hr or $300-10,000 "finish and launch" projects.

### Cited Findings

3-5 page / small business site:
- $80 fixed: static two-page site plus 2 legal pages, PHP contact form, local fonts, no external requests; brand-new German client; applicants must share 2 live links to static sites they built — [job](https://www.upwork.com/jobs/~022122914392106852806)
- $500 fixed: small-scope Elementor refresh of an existing electrician site; client AUS, $429.38 over 6 jobs — [job](https://www.upwork.com/jobs/~022127152966159574918)
- $150 fixed: WordPress/Elementor therapist site, ordered by a Nigerian web agency reselling the work (26 jobs, $478.58, 17 reviews) — [job](https://www.upwork.com/jobs/~022127080303946112154)
- $20-30/hr: basic non-transactional small business site plus ongoing SEO; client US, $500 over 3 jobs — [job](https://www.upwork.com/jobs/~022126187151999562320)
- Hourly, no rate shown: WordPress site for a small German consulting business; client $250 over 1 job; 1 hired — [job](https://www.upwork.com/jobs/~022121267225383536380)
- $20-40/hr ongoing: build and maintain small business sites for an Arizona agency in WordPress/Webflow/Wix/Squarespace — [job](https://www.upwork.com/jobs/~022118491205713226885)
- $50 fixed single-page site from a client with 199 jobs, $3,879.16 and 166 reviews (about $19 per job, farm-like); 100 proposals, 1 hired — [job](https://www.upwork.com/jobs/~022114323367704578133)
- $25 for 15+ custom-coded pages in $5 milestones from a client whose `client_record` shows 211 jobs posted, 78 contracts, 33% hire rate, $979.35 spent; the client's sampled history shows the client giving freelancers scores of 1, 1 and 3 on three $5 lead-research contracts, and one freelancer scoring the client 1 — [job](https://www.upwork.com/jobs/~022127158039866716104)

Front-end fixes and reskins (React / Next.js):
- $140 fixed: review a Next.js/React site and make fixes; hired within 6.6 h — [job](https://www.upwork.com/jobs/~022127083243802918317)
- $100 fixed: React + Tailwind homepage reskin, existing Supabase logic untouched, delivery as a GitHub branch or PR, communication "100% async via text and screenshots"; asks for 1-2 live React + Tailwind sites and one concrete UI improvement — [job](https://www.upwork.com/jobs/~022126656814264037320)
- $161 fixed: Next.js SaaS audit, bug fixes, deployment — [job](https://www.upwork.com/jobs/~022126391884584373653)
- $10-20/hr ongoing: React + Supabase app maintenance for a US nonprofit ($209,850.11 spent over 86 jobs) — [job](https://www.upwork.com/jobs/~022127017589323081606)
- $30 fixed: mobile font-scaling fix on a hand-coded landing page; client Canada $17,069.67 over 77 jobs — [job](https://www.upwork.com/jobs/~022120287337497903574)

Figma conversion:
- $80 fixed: implement existing Figma designs for product listing and product detail pages in a Shopify store; client India, $30 over 2 jobs; 1 hired at 41 h — [job](https://www.upwork.com/jobs/~022126563265691307413)
- Hourly, no rate shown: Figma newsletter to a modular ActiveCampaign HTML template; client Israel, $4,400.86 over 2 jobs — [job](https://www.upwork.com/jobs/~022123006639950003298)
- $15-35/hr part-time: take email mock-ups from Figma into Klaviyo HTML/CSS; client US, $1,378.68 over 16 jobs; "expert", featured; 63 proposals — [job](https://www.upwork.com/jobs/~022122809297662894534)
- 9 of the 10 newest "figma" title matches are UI/UX or graphic design roles ($5-55/hr, $500 for a SaaS home page design), not code conversion — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28figma%29&sort=recency)

Email templates:
- $3,000 fixed: modular Marketo email template system; client US, $98,851.43 over 3 jobs — [job](https://www.upwork.com/jobs/~022126058387953769329)
- $10-35/hr: bespoke responsive HubSpot email templates; brand-new Australian client; 44 proposals — [job](https://www.upwork.com/jobs/~022122849838845126853)
- Hourly, no rate shown: 4-5 templates built inside Zoho Campaigns; client AUS, $19,807.80 over 33 jobs, rated 2.73 by freelancers; 51 proposals, 30 interviewing, 1 offer — [job](https://www.upwork.com/jobs/~022125770667142427821)
- $245 fixed for 7 Klaviyo emails designed the same day; client Slovakia agency, $4,112.50 over 11 jobs; 58 proposals — [job](https://www.upwork.com/jobs/~022126244217761877397)
- $5 fixed Klaviyo jobs from farm-like clients (62 jobs / $407.10 / 57 reviews; 671 jobs / $6,693.71 / 564 reviews) — [job](https://www.upwork.com/jobs/~022124205879184087710), [job](https://www.upwork.com/jobs/~022126268347872915400)
- All 10 "klaviyo" title matches are email marketing, flows, copy or design; none is HTML coding — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28klaviyo%29&sort=recency)

Vibe-coded app fixes:
- $15 fixed, twice: Base44 label fix and Base44 button fix (both farm-like clients) — [job](https://www.upwork.com/jobs/~022126779972161644422), [job](https://www.upwork.com/jobs/~022121325154675681009)
- $20 fixed: Bolt.new + Supabase bug — [job](https://www.upwork.com/jobs/~022124614674808855198)
- $50 fixed: work on three existing Lovable + Supabase apps — [job](https://www.upwork.com/jobs/~022125627027403186410)
- Hourly, no rate shown: move a Lovable site to proper hosting and fix design and technical issues; client Austria, no history; 77 proposals — [job](https://www.upwork.com/jobs/~022125905848305571024)
- $15-28/hr part-time: improve, secure and launch a Lovable/React/Supabase app on iOS and Android; client AUS $65 over 1 job; 114 proposals — [job](https://www.upwork.com/jobs/~022126180050257173463)
- $25-47/hr: SSO between a Lovable-built site and LearnWorlds; client AUS, $87,533.94 over 115 jobs; 137 proposals — [job](https://www.upwork.com/jobs/~022125203303623958741)
- $300 fixed first project: build quick prototype sites in Lovable; brand-new US client; 44 proposals, 8 interviewing — [job](https://www.upwork.com/jobs/~022126061588257370704)
- $8-15/hr and $12-24/hr: build apps in Base44; clients US $6,372.40 over 127 jobs and US $5,548.96 over 42 jobs — [job](https://www.upwork.com/jobs/~022124867050522388616), [job](https://www.upwork.com/jobs/~022123852260892933130)
- $6,000 and $10,000 fixed: Lovable + Supabase + Stripe build; Lovable to AWS migration; a $10,000 EHR from an existing Base44 app (155 proposals, 1 hired) — [job](https://www.upwork.com/jobs/~022125637749123529351), [job](https://www.upwork.com/jobs/~022127082573021523912), [job](https://www.upwork.com/jobs/~022122489662134215111)

Landing page (run 1):
- Genuine client ($17,096.49 over 28 jobs): $50 fixed for one GoHighLevel mobile landing page with quiz funnel — [job](https://www.upwork.com/jobs/~022126764384575225261)
- Brand-new client: $500 fixed for one WordPress landing page — [job](https://www.upwork.com/jobs/~022126761039387098541)
- Farm-like client (339 jobs, $6,913.45, 375 reviews): $10 fixed for redesigning multiple WordPress landing pages — [job](https://www.upwork.com/jobs/~022127105119049372541)
- Hourly: $20-42 (Webflow), $5-15 (HTML/CSS in Pinegrow) — [job](https://www.upwork.com/jobs/~022127119441045759878), [job](https://www.upwork.com/jobs/~022126743053374725344)

### Inferences
- For a first contract at a $10/hr profile, the realistic price points with real clients are $80-160 for a bounded front-end task. Below about $30 the client base shifts to farm-like accounts.
- One-off HTML email template coding at $50-150 for a genuine client was not seen at all; email work on Upwork is tied to a platform (Klaviyo, Marketo, HubSpot, Zoho, ActiveCampaign) and to design or marketing skill.
- "Figma to code" as a standalone small job is rare in titles; conversions show up inside platform jobs (Shopify, email tools).

### Gaps
- No completed-contract amounts were observed, only posted budgets; what clients actually paid is unknown.
- Hourly jobs marked "no rate shown" have no budget in the search output.
- Price for a multi-page hand-coded site from an established genuine client: no example found.

## Is the "fix my Lovable/Bolt/Base44 app" niche real in volume, and how competitive?

### Takeaway
It is real but modest and already crowded: about 2.6 title-matched jobs a day across "lovable" (1.9/day), "base44" (0.6/day) and "bolt" (1 job in 5 weeks), of which roughly 60% are fix, finish, migrate or extend jobs on an existing app. Anything with a real budget draws 70-145 proposals within 3-5 days, and the cheap micro-fixes ($15-20) come mostly from farm-like or brand-new clients.

### Cited Findings
- "lovable": 10 title matches in 5.2 days. 7 are development on an existing Lovable app (AWS migration, mobile launch, hosting move and fixes, Supabase/Stripe development, work on three existing apps, finalize and launch, SSO); 1 builds new prototypes; 2 are not development (UX designer, testing a competing builder) — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28lovable%29&sort=recency)
- "lovable" proposals by age: 69 at 6.6 h; 114 at 2.8 days; 44 at 3.1 days; 145 at 3.4 days; 77 and 77 at 3.5 days; 70 at 4.3 days; 13 at 4.3 days; 11 at 5.4 days; 137 at 5.5 days. Median 73.5. Hires recorded: 0 of 10 — same search
- "lovable" clients: 3 with real spend (UK $78,193.66 over 32 jobs; AUS $87,533.94 over 115; UK $2,453.86 over 4); 7 brand-new or under $200 total spend — same search
- "base44": 10 title matches in 15.7 days. 5 fix, finish or convert an existing Base44 app; 3 build new apps; 2 unrelated (SEO, customer support) — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28base44%29&sort=recency)
- "base44" proposals by age: 16 at 11 h; 16 at 26.6 h; 42 at 3.7 days; 32 at 4.8 days; 33 at 6.4 days; 54 at 9 days; 58 at 10 days; 155 at 13 days; 58 at 15 days; 22 at 16 days. Hires recorded: 2 of 10 — same search
- The two $15 Base44 fixes come from clients with 58-59 jobs / $437.10 / 38 reviews and 154 jobs / $2,374.81 / 128 reviews — [job](https://www.upwork.com/jobs/~022126779972161644422), [job](https://www.upwork.com/jobs/~022121325154675681009)
- `client_record` of the first of these: hire rate 75%, 44 contracts, 36 open jobs, 5.0 feedback; its recent contracts span unrelated fields (floor plans, a California structural-engineer stamp, Instagram content, CAD design, YouTube scripts, Typeform, a WordPress/Elementor fix, a Wix site), each lasting 2-5 days with 5/5 feedback both ways — [job](https://www.upwork.com/jobs/~022126779972161644422)
- "bolt": the title index holds 3 jobs, 1 relevant: a $20 Bolt.new + Supabase bug fix posted 11-22 with 21 proposals and 4 interviewing after 7 days — [job](https://www.upwork.com/jobs/~022124614674808855198)
- Typical stack named in these jobs: React, Supabase, Stripe, GitHub, Capacitor, TypeScript — [job](https://www.upwork.com/jobs/~022126180050257173463), [job](https://www.upwork.com/jobs/~022125235313677065979), [job](https://www.upwork.com/jobs/~022125627027403186410)
- Related evidence outside the three keywords: a US nonprofit with $209,850.11 spent wants ongoing maintenance of a React + Supabase app built on another AI builder (Famous.ai), $10-20/hr, 112 proposals in 11 h — [job](https://www.upwork.com/jobs/~022127017589323081606)
- Supply side (run 1, web search): Upwork Project Catalog already lists dedicated "Lovable/Bolt/Cursor app rescue" offers and one web search returned more than a dozen Fiverr gigs for fixing Lovable/Bolt/Base44 apps — [Upwork catalog 1](https://www.upwork.com/services/product/development-it-your-ai-built-app-fixed-hardened-and-production-ready-in-2-3-weeks-2057216270177658369), [Upwork catalog 2](https://www.upwork.com/services/product/development-it-lovable-fix-lovable-debug-lovable-supabase-lovable-dev-2055527833079792567), [Fiverr gig](https://fiverr.com/umair_iqbal_/fix-lovable-bolt-base44-app-auth-stripe-deploy-bugs), [Fiverr gig](https://fiverr.com/raeesiqbal/fix-base44-lovable-bolt-and-vibe-code-bugs)

### Inferences
- 12 of 20 lovable/base44 title matches are fix/finish/migrate work on an existing app, i.e. roughly 1.5 such jobs a day by title; the true number is higher because many clients mention the builder only in the description.
- The niche is not a low-competition shortcut. Jobs with budgets attract the same 70-145 crowd as general full-stack work, and no hire was recorded on any of the 10 Lovable jobs at the time of the query.
- The $15 Base44 client's pattern (many tiny jobs in unrelated professions, 75% hire rate, about $10 per contract, uniform 5/5 both ways) looks like a review-farming account. A first review from such a client may be cheap to get, but what it means for account standing was not verified; treat it as a risk, not as a recommendation.
- Underlying tech (React + Supabase/Postgres) overlaps with his own stack, so the fit is technical, not reputational: he has no Lovable or Base44 project to show.

### Gaps
- "v0", "cursor", "replit", "vibe coding", "supabase" keywords were not searched.
- Whether farm-like clients' reviews help or harm a new profile: not verifiable from this data.
- Hire outcomes for the open jobs are snapshots; several may still hire.

## Which sub-niche best fits this freelancer, and what would he be missing?

### Takeaway
On the measured data, the best match between his stack, small real budgets and bearable competition is sub-niche C narrowed to front-end polish: small fixes and reskins on existing React / Next.js / Tailwind sites ($100-161 fixed, 18-54 proposals, async text communication accepted), with Lovable/Bolt/Base44 fix jobs as an adjacent keyword set on the same stack. His local-business demo sites are his best proof, but the jobs they would prove him for (sub-niches A and F) are overwhelmingly WordPress/Elementor/Webflow/Wix and draw 73-125 proposals.

### Cited Findings
- Sub-niche A demands builders he does not list: all 4 build jobs under "small business website" are WordPress/Elementor/Webflow; under "website up to $200" 2 of 4 builds are WordPress or Wix; 6 of 10 "landing page" jobs name Webflow, WordPress, Wix or GoHighLevel — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28small%20business%20website%29&sort=recency), [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28landing%20page%29&sort=recency)
- The one job in the whole sample that asks for exactly what his demos show (clean static site, "share 2 live links to clean static websites you have built") pays $80, has 58 proposals and no hire after 11.7 days; `preferred_qualifications` show no minimum JSS, earnings or hours — [job](https://www.upwork.com/jobs/~022122914392106852806)
- The only directly matching "landing page" job in run 1 (HTML/CSS local-SEO pages for a tutoring site, $5-15/hr, brand-new US client) had 12 proposals after 26 h and already an offer out — [job](https://www.upwork.com/jobs/~022126743053374725344)
- The $100 React + Tailwind reskin states that communication is 100% async by text and screenshots, wants 1-2 live React + Tailwind sites and one concrete UI suggestion, sets no JSS or earnings minimum, and had 18 proposals after 34.5 h — [job](https://www.upwork.com/jobs/~022126656814264037320)
- Sub-niche F: 8 booking builds in 15 days, stack WordPress 3, Wix 1, Webflow 1, PHP/MySQL 1, flight API 1, unspecified 1; proposals 44-284 on all but the $15 Wix job; keyword "appointment" returns only sales roles — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28booking%20website%29&sort=recency), [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28appointment%29&sort=recency)
- Sub-niche B: "figma" is 9/10 design roles; "figma to html" has 1 title match in the index; "html css" has 10 title matches in 33 days — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28figma%29&sort=recency), [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28html%20css%29&sort=recency)
- Sub-niche D: 0 of 10 "klaviyo" jobs and 1 of 10 "email template" jobs are pure HTML coding; the rest need a specific email platform plus design or marketing — [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28klaviyo%29&sort=recency), [search](https://www.upwork.com/nx/search/jobs/?q=title%3A%28email%20template%29&sort=recency)
- Newcomer blockers actually seen: experience level "expert" on 6 of 10 "react" jobs, 5 of 10 "next.js", 5 of 10 "landing page", including the small $100, $140 and $50 jobs; country or language limits on a few jobs ("India-based Klaviyo freelancer", "EU only" Figma designer, French-speaking Next.js developer); "individual freelancers only, no agencies" on two jobs; Loom recordings required on two jobs — [job](https://www.upwork.com/jobs/~022127099368601079189), [job](https://www.upwork.com/jobs/~022126989734020259040), [job](https://www.upwork.com/jobs/~022126302426839317933), [job](https://www.upwork.com/jobs/~022126766550312484269), [job](https://www.upwork.com/jobs/~022127099007245152848), [job](https://www.upwork.com/jobs/~022126591900448201882)
- On all 4 jobs opened with `get`, `preferred_qualifications` showed min JSS 0, min hours 0, rising talent not required, English "Any" (min earnings "Any" on the three where the field was returned) — [job](https://www.upwork.com/jobs/~022127158039866716104), [job](https://www.upwork.com/jobs/~022126779972161644422), [job](https://www.upwork.com/jobs/~022122914392106852806), [job](https://www.upwork.com/jobs/~022126656814264037320)
- No job in run 2 stated a call requirement in its title or snippet; one explicitly preferred async text — [job](https://www.upwork.com/jobs/~022126656814264037320)
- Account state seen in tool output: 97 Connects, 11 Connects per proposal on small fixed jobs, plan "Freelancer Plus"; `applied: false` on all four jobs opened; run 1 saw `applied: true` on a $5 Wix landing page job outside his stack — [job](https://www.upwork.com/jobs/~022126656814264037320), [job](https://www.upwork.com/jobs/~022127050752201202912)
- General guidance (run 1): Upwork advises beginners to start with smaller projects to earn first feedback; a community thread says a first contract can take well over 10 proposals — [Upwork: Is Upwork good for beginners?](https://www.upwork.com/resources/is-upwork-good-for-beginners), [Upwork Community thread](https://community.upwork.com/t5/New-to-Upwork/Tips-for-finding-that-first-job/td-p/1274901/page/3)

### Inferences
Ranking of the measured sub-niches for this profile (judgement built on the figures above):

1. **C, narrowed to "front-end fixes and UI reskins on existing React / Next.js / Tailwind sites".** Highest flow of stack-matched small jobs (about 6-10 a week by title), budgets $100-161, hires happen within hours, async text is acceptable, no JSS gate. Missing: live React + Tailwind sites to link (his demos are polished but it is unclear how many are React), visible Supabase and GitHub PR workflow experience, the "expert" label most of these jobs carry, and reaction speed (the $140 job was filled in 6.6 h).
2. **E as an add-on keyword set, not a separate niche.** Same stack (React + Supabase), about 1.5 fix/finish jobs a day by title, but 70-145 proposals on anything paid properly and farm-like clients on the $15 fixes. Missing: any shipped Lovable/Bolt/Base44 project, Supabase auth and Stripe experience, deployment and migration skills.
3. **A (small business sites).** Strongest proof, weakest market fit: hand-coded jobs are about 1-2 a week, pay $25-80, and either never hire or come from farm-like clients; the paid jobs need WordPress/Elementor or Webflow. Missing: a builder skill. If he learned Elementor or Webflow his demos would transfer directly, but he would then compete against 73-125 proposals.
4. **F (booking pages).** His barbershop-booking and clinic demos fit the topic, but volume is under 1 a day and the stack is WordPress/Wix/Webflow plugins. Missing: the same builders plus booking plugins.
5. **B (Figma conversion).** Too little title-visible volume to be a niche on its own; Figma basics are enough for the rare job.
6. **D (HTML email).** Poor fit: platform-specific, design and marketing led, and he has no email-platform experience.

- The cheapest unblockers suggested by the data: have 2 demo sites in React + Tailwind with public GitHub repos (the proof clients in sub-niche C ask for by name), and answer the job's own question in the first lines of the proposal (for example one specific UI improvement), since narrowly specified jobs had the fewest competitors.
- Avoid the $25 "15+ pages" type of job: tiny budget, $5 milestones and a client who has given freelancers 1-star scores on $5 contracts is a risk of a bad first review, which is worse than no review.
- With about 8 proposals' worth of Connects, the choice of niche matters less than choosing 8 well-matched, fresh jobs; the C + E keyword set gives the most such candidates per week.

### Gaps
- Win probability for a 0-review profile was not measured in any sub-niche; the ranking rests on volume, budget, proposal counts and stated requirements only.
- How many of his 12 demos are React rather than static HTML is not known to this researcher.
- Whether any hired freelancers on these jobs were newcomers is not visible through the API.
- Sub-niche C was sampled with two broad keywords; narrower ones ("tailwind", "frontend fix", "bug fix", "responsive") were not run and could change the picture.
