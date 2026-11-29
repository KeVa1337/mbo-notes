# Upwork niches: building websites and front-end development (live data, 2026-11-29)

> **DATA COVERAGE WARNING (read first).** This research is largely INCOMPLETE. Only 2 of the planned ~25 Upwork calls succeeded. The third call ("lovable") returned `SENSITIVE_RATE_LIMIT_EXCEEDED`, the single permitted retry failed with the same error, and per the assignment rules all further Upwork calls were stopped. No `get` calls were made, so there is no `client_record` data (hire_rate_percent, contracts_total) and no full descriptions.
>
> Measured: sub-niche 1 (landing pages, one keyword, 10 jobs) and one data point touching sub-niches 3 and 5 (a single "figma to html" hit that is actually an email-template job).
> NOT measured at all: sub-niches 2 (small business websites), 4 (React/Next.js), 6 (Lovable/Bolt/Base44 fixes), 7 (booking pages), and keywords "figma", "email template", "klaviyo", "react", "next.js", "bolt", "base44", "booking website", "small business website".
>
> Source of all Upwork figures: `mcp__Upwork__upwork__find_jobs`, action `search`, `verified_payment_only: true`, `sort: recency`, `limit: 10`, queried about 23:10 UTC on 2026-11-29. Job ages below are computed against that time from `published_date`. Spend-per-job = `total_spent / total_posted_jobs` from the search result's client block.

## Which sub-niches have the most genuine jobs under $200 per day/week?

### Takeaway
Only "landing page" could be measured: about 6-7 title-matched jobs per day, but only 1 of 10 was a hand-coded HTML/CSS job; the rest were Webflow, WordPress, Wix, GoHighLevel, design or ads work. A ranking across the seven sub-niches cannot be given from this data.

### Cited Findings
Title search "landing page": 10 newest jobs span 2026-11-28 08:20 UTC to 2026-11-29 19:16 UTC = 10 jobs in ~35 h (about 6.9/day; counting up to query time, 10 in ~38.8 h = 6.2/day). No new title-matched job appeared in the final ~3.9 h before the query. Title search undercounts.

| # | Published (UTC) | Age h | Title (short) | Stack actually wanted | Budget | Level | Proposals | Interviewing / hired | Client: country, jobs posted, spent, reviews | Spend per job | Class |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 11-29 19:16 | 3.9 | Webflow template to one-page landing page | Webflow | $20-42/hr | intermediate | 25 | 2 / 0 | US, 9, $55.99, 1 | $6 | small history, low spend |
| 2 | 11-29 18:19 | 4.9 | Multi WordPress landing page redesign | WordPress/Elementor | $10 fixed | entry | 17 | 1 / 1 hired | US Virgin Islands, 339, $6,913.45, 375 | $20 | review-farm-like |
| 3 | 11-29 17:43 | 5.5 | Wix landing page | Wix | $5 fixed | expert | 4 | 0 / 0 | Nigeria, 2, no spend shown, 0 | n/a | brand-new |
| 4 | 11-29 08:50 | 14.3 | GoHighLevel landing page, funnel, automation | GoHighLevel | $50 fixed | intermediate | 20 | 0 / 0 | India, 59, $3,375.60, 197 | $57 | borderline (197 reviews on 59 jobs) |
| 5 | 11-29 07:29 | 15.7 | UI/UX designer for SaaS landing page | design | $25-47/hr | expert | 22 | 0 / 0 | Armenia, 4, no spend shown, 0 | n/a | brand-new |
| 6 | 11-29 01:00 | 22.2 | Google Ads specialist, chiropractic clinic (landing pages are a side task) | Google Ads | $3-10/hr | expert | 17 | 8 / 0 (25 invites sent) | Australia, 27, $875.20, 12 | $32 | borderline genuine |
| 7 | 11-28 21:20 | 25.8 | Local SEO landing pages, code and add to site built in Pinegrow | HTML/CSS | $5-15/hr | expert | 12 | 1 / 0 (1 offer out) | USA, 2, no spend shown, 0 | n/a | brand-new |
| 8 | 11-28 19:45 | 27.4 | GHL simple mobile landing page with quiz quote funnel | GoHighLevel | $50 fixed | intermediate | 33 | 0 / 0 | Australia, 28, $17,096.49, 9 | $611 | genuine |
| 9 | 11-28 19:32 | 27.6 | WordPress landing page | WordPress | $500 fixed | expert | 68 | 0 / 0 | US, no history shown | n/a | brand-new |
| 10 | 11-28 08:20 | 38.8 | "Tell me why this landing page sucks" (3-min Loom) | art direction | $6-12/hr | entry | 21 | 6 / 0 (15 invites sent) | USA, 116, $481.93, 7 | $4 | serial poster, very low spend |

- All ten rows above — [Upwork job search "landing page"](https://www.upwork.com/nx/search/jobs/?q=title%3A%28landing%20page%29&sort=recency); individual jobs: [1](https://www.upwork.com/jobs/~022127119441045759878), [2](https://www.upwork.com/jobs/~022127105119049372541), [3](https://www.upwork.com/jobs/~022127050752201202912), [4](https://www.upwork.com/jobs/~022126962098896379034), [5](https://www.upwork.com/jobs/~022126941256979064710), [6](https://www.upwork.com/jobs/~022126843784088671101), [7](https://www.upwork.com/jobs/~022126743053374725344), [8](https://www.upwork.com/jobs/~022126764384575225261), [9](https://www.upwork.com/jobs/~022126761039387098541), [10](https://www.upwork.com/jobs/~022126591900448201882). The search link is an equivalent web URL for the MCP query, not a page that was opened; the per-job links come from the tool output.
- Fixed-price budgets in the sample: $5, $10, $50, $50, $500; median $50; 4 of 5 are under $200 — same search as above.
- Hourly ranges in the sample: $20-42, $25-47, $3-10, $5-15, $6-12 — same search.
- Client mix (10 jobs): 1 clearly genuine (#8), 2 borderline (#4, #6), 3 low-spend or farm-like (#1, #2, #10), 4 brand-new with no spend history (#3, #5, #7, #9) — same search.
- Jobs under $200 fixed from a clearly genuine client: 1 of 10 (#8), and it is GoHighLevel, not hand code — [job 8](https://www.upwork.com/jobs/~022126764384575225261).
- Stack split: Webflow 1, WordPress 2, Wix 1, GoHighLevel 2, design 1, Google Ads 1, art direction 1, plain HTML/CSS 1 — same search.
- Title search "figma to html" returned 1 job in the whole index (posted 2026-11-18, `hasMore: false`) — [ActiveCampaign HTML email template, Figma to responsive template](https://www.upwork.com/jobs/~022123006639950003298).

### Inferences
- The exact phrase "figma to html" is almost never used in job titles; Figma conversion demand, if it exists, sits under other wording ("figma", "convert design", "pixel perfect") and was not measured.
- "Landing page" as a title keyword is dominated by no-code builders (Webflow/WordPress/Wix/GHL = 6 of 10). A freelancer who only hand-codes HTML/CSS/React matches roughly 1 in 10 of these, i.e. well under one job per day from this keyword.
- With 10 jobs the client-mix percentages are indicative only.

### Gaps
- Volumes for sub-niches 2, 4, 5, 6, 7 and for Figma conversion under other keywords: not measured (rate limit).
- Per-week counts of genuine under-$200 jobs for any niche: not measurable from one 10-job page.

## Where is competition lowest in the first hour after posting, and where is it hopeless?

### Takeaway
No job in the sample was younger than 3.9 hours, so first-hour competition was not observed. Within the landing-page sample, proposals reach about 17-25 within 4-5 hours and 68 within 28 hours on a $500 WordPress job; very low budgets and non-mainstream tools attract far fewer.

### Cited Findings
- 25 proposals at 3.9 h (Webflow, $20-42/hr) — [job 1](https://www.upwork.com/jobs/~022127119441045759878)
- 17 proposals at 4.9 h and 1 freelancer already hired ($10 fixed, WordPress) — [job 2](https://www.upwork.com/jobs/~022127105119049372541)
- 4 proposals at 5.5 h ($5 fixed, Wix, Nigerian brand-new client) — [job 3](https://www.upwork.com/jobs/~022127050752201202912)
- 12 proposals at 25.8 h, 1 interview and 1 offer already out (HTML/CSS landing pages in Pinegrow, $5-15/hr) — [job 7](https://www.upwork.com/jobs/~022126743053374725344)
- 33 proposals at 27.4 h ($50 fixed, GHL) — [job 8](https://www.upwork.com/jobs/~022126764384575225261)
- 68 proposals at 27.6 h ($500 fixed, WordPress, client with no history) — [job 9](https://www.upwork.com/jobs/~022126761039387098541)
- 20-22 proposals at 14-16 h for jobs 4 and 5 — [job 4](https://www.upwork.com/jobs/~022126962098896379034), [job 5](https://www.upwork.com/jobs/~022126941256979064710)
- The Figma-to-ActiveCampaign email job had only 23 proposals after 11.5 days, with 6 interviewing and 0 hired — [job](https://www.upwork.com/jobs/~022123006639950003298)

### Inferences
- In this sample the 20-proposal mark is passed in roughly 4-15 hours for mainstream landing-page jobs; the 50-proposal mark was passed only by the one $500 job (within 28 h). Exact crossing times are unknown because each job was seen once.
- The lowest proposal counts are on jobs that combine a niche tool with a small budget (Pinegrow HTML: 12 in 26 h; Wix $5: 4 in 5.5 h; ActiveCampaign email: 23 in 11 days). Niche-tool wording appears to thin the crowd much more than low price alone.
- Job 2 hired within 5 hours and job 7 had an offer out within 26 hours, so on small jobs the decision is made within the first day; applying late is likely wasted Connects.

### Gaps
- First-hour proposal counts: not observed (needs repeated polling or `proposals_max` filtered searches).
- Competition in React/Next.js, Lovable/Bolt/Base44, booking, small business website and email keywords: not measured.

## What do genuine clients pay for a landing page, a 3-5 page site, a Figma conversion, an email template?

### Takeaway
Only landing pages have data: the one clearly genuine client offered $50 fixed for a GoHighLevel template page, and the only larger budget ($500) came from a client with no history. Prices for 3-5 page sites, Figma conversions and email templates could not be measured.

### Cited Findings
- Genuine client ($17,096 spent over 28 jobs, about $611 per job): $50 fixed for one mobile landing page with quiz funnel in GoHighLevel — [job 8](https://www.upwork.com/jobs/~022126764384575225261)
- Borderline client ($3,375.60 over 59 jobs, about $57 per job): $50 fixed for landing pages plus funnel plus automations in GoHighLevel — [job 4](https://www.upwork.com/jobs/~022126962098896379034)
- Brand-new client: $500 fixed for one WordPress landing page aimed at a Google Ads keyword, copy and images supplied — [job 9](https://www.upwork.com/jobs/~022126761039387098541)
- Farm-like client (339 jobs, $6,913.45, 375 reviews, about $20 per job): $10 fixed for redesigning multiple WordPress landing pages — [job 2](https://www.upwork.com/jobs/~022127105119049372541)
- Hourly offers for landing-page work: $20-42 (Webflow), $5-15 (HTML/CSS in Pinegrow) — [job 1](https://www.upwork.com/jobs/~022127119441045759878), [job 7](https://www.upwork.com/jobs/~022126743053374725344)
- Email template from Figma (ActiveCampaign): hourly, no rate shown in search output; client spent $4,400.86 over 2 posted jobs — [job](https://www.upwork.com/jobs/~022123006639950003298)

### Inferences
- The $10 job from the 339-job client is a possible "cheap first review" route: this client hires quickly (1 hire within 5 h) and has left hundreds of reviews. It pays almost nothing and needs WordPress/Elementor, which the freelancer does not list. Whether such clients are safe was not verified (no `client_record` pulled).
- Clients who post many jobs yet spend very little per job (#10: 116 jobs, $482) probably rarely hire; proposals there are likely poor value.

### Gaps
- Prices for a 3-5 page small business site, a Figma-to-HTML/React conversion, and an HTML email template: no data collected.
- hire_rate_percent and contracts_total for any client: not collected (no `get` calls made).

## Which sub-niche best fits this freelancer, and what would he be missing?

### Takeaway
This cannot be answered with evidence: five of seven sub-niches were not measured. The only firm finding is a negative one: generic "landing page" postings mostly require Webflow, WordPress, Wix or GoHighLevel, which are not in his stack.

### Cited Findings
- 6 of 10 newest "landing page" jobs name a no-code/CMS builder (Webflow, WordPress x2, Wix, GoHighLevel x2); 1 of 10 is plain HTML/CSS — [Upwork search "landing page"](https://www.upwork.com/nx/search/jobs/?q=title%3A%28landing%20page%29&sort=recency)
- Newcomer blockers seen in the sample: "expert" level set on 5 of 10 jobs (#3, #5, #6, #7, #9); a Loom video required as the whole application on #10; no country, JSS or earnings requirements were visible in search snippets — same search; [job 10](https://www.upwork.com/jobs/~022126591900448201882)
- The only directly matching job (HTML/CSS local-SEO landing pages for a tutoring site, $5-15/hr, brand-new US client) had 12 proposals after 26 h and already an offer out — [job 7](https://www.upwork.com/jobs/~022126743053374725344)
- Upwork's own guidance for beginners: start with smaller projects to earn first feedback — [Upwork: Is Upwork good for beginners?](https://www.upwork.com/resources/is-upwork-good-for-beginners); a community thread notes it can take well over 10 proposals to win the first contract — [Upwork Community: Tips for finding that first job](https://community.upwork.com/t5/New-to-Upwork/Tips-for-finding-that-first-job/td-p/1274901/page/3)
- Web search found no 2025-2026 evidence on which web-dev niches newcomers win first; results were generic advice from 2020-2024 — [Upwork: can't get jobs](https://www.upwork.com/resources/cant-get-jobs-on-upwork)

### Inferences
- His demos (local business sites, booking, a store) are hand-coded; the landing-page market on Upwork is mostly builder-based. To compete on this keyword he would be missing Webflow/WordPress-Elementor/GoHighLevel/Wix. Narrow hand-code jobs (like #7) exist but are rare under this keyword.
- Job 7's profile (small local business, self-built site, modest hourly rate, new client, 12 proposals) is the kind his demos are strongest proof for; the lesson is speed, since an offer was out within about a day.
- The account's search results flag `"applied": true` on job 3 (Wix landing page, $5 fixed), meaning a proposal was already sent from this account to a job outside his stated stack.

### Gaps
- Fit for React/Next.js fixes, Figma conversion, email templates, vibe-coded fixes, booking apps and small business sites: not assessed, no data.

## Is the "fix my Lovable/Bolt/Base44 app" niche real in volume, and how competitive is it?

### Takeaway
Not measured on Upwork: the "lovable" search was rate-limited twice and "bolt"/"base44" were never run. The only evidence is from the supply side: many freelancers already sell this service.

### Cited Findings
- Upwork Project Catalog already has dedicated offers, e.g. a "Lovable, Bolt, or Cursor app fixed in a 2-3 week Rescue Sprint" and a "Lovable fix, Lovable debug, Lovable Supabase" service — [Upwork catalog 1](https://www.upwork.com/services/product/development-it-your-ai-built-app-fixed-hardened-and-production-ready-in-2-3-weeks-2057216270177658369), [Upwork catalog 2](https://www.upwork.com/services/product/development-it-lovable-fix-lovable-debug-lovable-supabase-lovable-dev-2055527833079792567)
- A single web search returned more than a dozen Fiverr gigs for fixing Lovable/Bolt/Base44/Replit apps — e.g. [Fiverr gig](https://fiverr.com/umair_iqbal_/fix-lovable-bolt-base44-app-auth-stripe-deploy-bugs), [Fiverr gig](https://fiverr.com/raeesiqbal/fix-base44-lovable-bolt-and-vibe-code-bugs)

### Inferences
- Seller supply is clearly established, so the niche is not undiscovered; buyer-side volume and proposal counts on Upwork remain unknown.

### Gaps
- Job counts, budgets, proposal counts and client quality for "lovable", "bolt", "base44", "v0", "cursor": no data. This is the highest-priority search to rerun.
- Suggested rerun order when the rate limit clears (about 20 calls): lovable, base44, bolt; react, next.js; figma; email template, klaviyo; small business website, website (fixed, budget_max 200); booking website, appointment; then 3-4 `get` calls on the best jobs.

<!-- INTERIM RE-RUN DATA (query time ~23:25 UTC 2026-11-29), to be merged
lovable: 10 jobs 11-24 12:22 -> 11-29 16:49 (5.2 days). proposals: 69@6.6h($10k fixed migrate to AWS, new client), 114@2.8d ($15-28/hr, AU, 1 job $65), 44@3.1d ($300 prototypes, new), 145@3.4d (designer UK $2454/4), 77@3.5d ($100 testing, UK $78k/32), 77@3.5d (fix lovable website hourly, Austria new), 70@4.3d ($6000, CH 10 jobs no spend), 13@4.3d ($50 mobile app, India new 2 jobs), 11@5.4d (hourly finalize app, US $177/4), 137@5.5d (SSO $25-47/hr AU $87.5k/115)
base44: 10 jobs 11-13 -> 11-29 (16 days). 16@11h (telehealth hourly, Nigeria $46/4), 16@26.6h ($15 fixed dashboard fix, US 58 jobs $437 38 reviews = $7.5/job FARM), 42@3.7d ($1500 SEO AU $2368/24), 32 ($3/hr support), 33@6.4d ($8-15/hr, US 127 jobs $6372), 54@9d ($12-24/hr US $5549/42), 58@10d (hourly, US $500/5), 155@13d ($10k, hired 1), 58@15d ($5-25/hr), 22@16d ($15 fixed button bug, US 154 jobs $2375 128 reviews = $15/job FARM, hired 1)
bolt: hasMore false; only 1 relevant in index: "Fix Bug in Bolt.new Website" $20 fixed, India new client, 11-22, 21 proposals @7d, 4 interviewing, 0 hired
react: 10 jobs 11-28 12:59 -> 11-29 18:05 (29h). 5 of 10 React Native. Web: $140 fixed Next/React roofing site fixes (US new, expert) 54@6.5h hired 1; $50 security review 22@8h; React+Supabase maintenance $10-20/hr (US $209,850/86) 112@11h; Node+React senior $20-30/hr 80@26h hired 1; $1000 full-stack; $100 React+Tailwind reskin (Singapore new, expert) 18@10.4h, 1 interviewing
-->
<!-- INTERIM 2
next.js: 10 jobs 11-27 04:14 -> 11-29 21:36 (65h). 36@1.8h (DE hourly $15-75, full-stack automation); 54@6.5h $140 roofing fixes hired1; 43@27h senior AI; 23 $1000; 168@31h $4000 finish SaaS (US $1260/5); 23@43h $120 usability study (India $264,848/53) hired 2; 48@49h $161 Next.js SaaS audit+bugfix (India new, 1 job); $2200 French-speaking; 233@62h hourly RN+Next MVP hired1; 16@67h $3/hr UX
figma: 10 jobs 11-28 00:43 -> 11-29 22:11 (45.5h); 9/10 are UI/UX design; only 1 conversion: Shopify from Figma $80 fixed, India $30/2 jobs, 16@41h, hired 1
html css: 10 jobs 10-20 -> 11-21 (32 days!), newest is 8 days old. $8 portfolio (Bangladesh new) 19; $80 static 2-page HTML/CSS + PHP form GDPR (Germany new) 58@11.7d 1 interviewing 0 hired; Klaviyo uploader $15-35/hr (US $1379/16) 63@12d; $30 mobile scaling fix (Canada $17,070/77) 77@19d 0 hired; $50 fixes+SEO (India 76 jobs $260 = $3/job) 10@23d; Shopify $20-60/hr 221; $50 WP (UK 115 jobs $3632) 25; $50 single page (AU 199 jobs $3879, 166 reviews = $19/job FARM) 100@35d hired1; $550 systeme.io 93
email template: 10 jobs 11-14 -> 11-26 (12.1 days), newest 3 days old. Marketo $3000 (US $98,851/3) 33@3d; Zoho Campaigns hourly (AU $19,808/33, rating 2.73) 51@3.9d offer 1; Klaviyo marketer $25-50/hr x2 (Israel $67,250/83) 17, 29; $5 Klaviyo template (Nigeria 62 jobs $407 57 reviews = $6.6/job FARM) 6@8d hired 2; $5000 Shopify+email designer 195 hired1; ActiveCampaign Figma->HTML hourly (Israel $4401/2) 23@11.5d 6 interviewing 0 hired; HubSpot $10-35/hr (AU new) 44@12d; $5 Figma email design (PH new) 6; unrelated VA
klaviyo: 10 jobs 11-27 09:18 -> 11-29 20:04 (58.8h); all marketing/design/flows, 0 HTML coding. $15 (PK $55/10) 7@3.3h; $450 India-only 21@5.5h; $40-120/hr 34; hourly designer (US $140k/80) 48 hired1; $400 x2 agency (UK $8735/57) 7, 6; audit 48; $100 28; $5 (US 671 jobs $6694 564 reviews = $10/job FARM) 31@60h; $245 7 emails urgent (SK $4113/11) 58@62h
-->
<!-- INTERIM 3
small business website: 10 jobs 11-05 -> 11-29 (24 days). 4 builds (all WP/Elementor/Webflow), 5 sales/cold-call, 1 SEO.
website fixed<=200: 10 jobs in 5.5h (16:17->21:49 11-29) but matches "web" loosely; 4 of 10 are site build.
booking website: 10 jobs 11-14 -> 11-29 (15 days).
appointment: 10/10 cold callers / appointment setters, 0 dev.
get 2127158039866716104 ($25 website dev): client_record hire 33%, 211 posted, 78 contracts, $979.35; 15+ pages for $25 in $5 milestones; client left 1-star feedback to freelancers. connects_cost 11.
get 2126779972161644422 (Base44 $15): hire 75%, 59 posted, 44 contracts, $437.10, 36 open jobs, jobs in every category, all 5/5.
-->
