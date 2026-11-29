# Upwork niche family "automation, bots and AI integrations" - live measurements, 29 Nov 2026

Method and limits (read first):
- All numbers come from the Upwork MCP `find_jobs` tool (read-only), run 29 Nov 2026 between 23:15 and 23:19 UTC. Job ages below are hours/days before ~23:15 UTC.
- 28 Upwork calls were used (the full budget); 8 of them were rejected by the shared rate limit, so 16 searches and 4 job-detail reads returned data. Each search returns only the 10 newest matches.
- Searches: titles "n8n", "zapier", "make.com", "telegram bot", "google sheets", "apps script", "ai chatbot", "ai agent", "web scraping", "api integration"; small-job filters (fixed price, budget up to $150) on titles "bot", "automation", "scraping", "api" and on skill "Google Apps Script". All with verified payment only, sorted by recency.
- Title search undercounts (jobs that do not name the keyword in the title are missed), so the "jobs per day" figures are lower bounds for the keyword, not the size of the niche.
- Search appears to return postings that are still listed; many of them already show a hire. No date filter exists; dates were read from each row.
- "Spend per posted job" = client total_spent / total_posted_jobs from the search row. "Farm-like" = dozens to hundreds of posted jobs and under roughly $30 spent per job. This is a heuristic; two cases were confirmed by reading the client record.
- Proposal counts are exact (the account is on Freelancer Plus).
- Not measured: website-work competition (another researcher's scope), hourly jobs filtered by small size, Discord and WhatsApp by their own title search, the "claude" title search, and the first 60 minutes of a posting (the youngest job in any sample was 1.7 h old).
- Job URLs are in the form https://www.upwork.com/jobs/~02{id}.

## 1. Which sub-niches have genuine SMALL jobs (under about $150 or a few hours), and how many per day/week?

### Takeaway
Small jobs exist in every sub-niche, but most of the cheapest ones ($5-$50) come from farm-like or zero-history clients; genuine small jobs with a normal client were found at roughly 1-3 per week per keyword in Apps Script, small bot work, scraping and small API fixes, not per day. In n8n / Make / Zapier nearly every job under $150 in the sample is a templated posting from a low-spend client.

### Cited Findings

#### Summary table (one row per sub-niche)

Client counts in the table are approximate classifications by spend per posted job from the 10-row samples (borderline cases around $30-$35 per job were counted as farm-like); the raw rows below carry the exact figures.

| Sub-niche | Posting frequency (title search, lower bound) | Fixed budgets seen (median; share under $150) | Hourly ranges seen | Proposals (range, with age) | Clients: genuine / farm-like / new-or-zero-spend | Hires visible |
|---|---|---|---|---|---|---|
| 1. n8n | 10 jobs in 94 h (~2.5/day) | $100, 50, 5, 20, 20, 50, 105, 20 (median $35; 8/8 under $150) | $7-13, $10-25 | 26 to 62; 61 at 5 h, 48 at 18 h; none under 26 | about 4 / 4 / 2 | 3 of 4 where readable |
| 2. Make.com and Zapier | "zapier": 10 in 11.3 days (~0.9/day); "make.com": 10 in 16.1 days (~0.6/day) | zapier: $100, 50, 5, 1500, 1500, 15 (median $75; 4/6 under $150). make.com: $5, 400, 400, 1000 (median $400; 1/4) | $10-15, $15-30, $15-32, $16-32, $24-48, $35-80 | 20 to 227; 57 at 34 h; 227 on a $1,000 job after 13 days | zapier 4 / 3 / 3; make.com 5 / 1 / 4 | zapier 4/10, make.com 6/10 |
| 3. Telegram bots (+ Discord / WhatsApp) | "telegram bot": only 8 listed jobs in 41 days, 4 of them in the last 3 weeks (~1.5/week). "bot" fixed up to $150: 10 in 14.7 days, 6 of them real dev work (~3/week) | telegram: $20, 800, 500, 1000, 5, 200 (median $350; 2/6 under $150, both farm-like) | $25-65 (senior) | 22 to 73 over weeks; 35 at 16 h, 25 at 53 h | telegram 0 / 2 / 6; small "bot" dev jobs 3 / 2 / 1 | telegram 4/8; small bot dev 4/6 |
| 4. Google Sheets / Apps Script | "google sheets": 10 in 6.1 days, but only 4 are automation (~0.65/day); true Apps Script titles: 3 in 15 days; skill "Google Apps Script" fixed up to $150: 10 in 13.6 days, 4 real automation jobs (~2/week) | sheets: $35, 5, 40, 100 (median $37.5; 4/4). Apps Script skill small: $150, 20, 5, 75, 20, 100, 50, 5, 25, 10 (median $22.5) | $8-12, $8-16, $10-20 | automation jobs: 16 to 115; 25 at 2.6 h; 20 at 5.4 days; 78-101 at 6 days | sheets 8 / 0 / 2; Apps Script small automation 2 / 2 / 0 | sheets 4/10 |
| 5. AI chatbots / agents / RAG | "ai agent": 10 in 24.4 h (~10/day); "ai chatbot": 10 in 6.4 days (~1.6/day) | agent: $1000, 75, 100, 300, 50 (median $100; 3/5). chatbot: $15, 5000, 250, 100 (median $175; 2/4) | $3-15, $8-50, $12-28, $15-35, $20-35, $30-60, $75-100 | 21 to 483; 44 at 1.7 h, 80 at 1.9 h, 221 at 7.5 h, 483 at 4.6 days | agent 7 / 1 / 2; chatbot 6 / 1 / 3 | agent 1/10; chatbot 5/10 |
| 6. Web scraping / data scripts | "web scraping": 10 in 98.5 h (~2.4/day); "scraping" fixed up to $150: 10 in 13.3 days (~5/week) | all: $15, 1000, 2000, 10. Small: $15, 10, 100, 100, 10, 5, 50, 50, 100, 80 (median $50) | $4-10, $6-15 | 4 to 73; 4 at 2 h ($15 job), 54 at 8 h, 73 at 11 h | small jobs 5 / 2 / 3 | small jobs 4/10 |
| 7. Small API integrations / bug fixes | "api integration": 10 in 9.6 days (~1/day); "api" fixed up to $150: 10 in 7.5 days (~1.3/day); "automation" fixed up to $150: 10 in 15.6 h (~15/day, very mixed) | api small: $20, 30, 100, 25, 40, 100, 150, 55, 6, 50 (median $45). automation small: $150, 10, 100, 10, 10, 20, 50, 125, 100, 50 (median $50) | $15-30, $30, $35-60 | api small: 11 to 86; 36 at 16.5 h. "api integration": 147 at 38 h, 117 at 54 h | api small 4 / 3 / 3; automation small 3 / 3 / 4 | api small 5/10; automation small 2/10 |

#### Raw rows: n8n (title "n8n", 25 Nov 19:44 to 29 Nov 18:06 UTC)
- $100 fixed, 5.1 h old, 61 proposals, intermediate; Australia client 53 jobs / $14,696 ($277 per job); invited 1, hired 0. Title "Automation Specialist | n8n, Make, Zapier, AI Agents & CRM" — [job](https://www.upwork.com/jobs/~022127101836894543072)
- $50 fixed, 18 h, 48 proposals; US client 14 jobs / $230 ($16 per job); hired 1. Identical title to the row above, different client — [job](https://www.upwork.com/jobs/~022126905231581052333)
- $5 fixed, 35 h, 32 proposals, expert; US client 89 jobs / $1,119 ($12.6 per job, 89 reviews); hired 1 — [job](https://www.upwork.com/jobs/~022126657402675589712)
- $20 fixed, 54 h, 26 proposals, expert, "More than 6 months"; UK client 38 jobs / $1,217 ($32 per job); skills tagged Illustrator / Photoshop — [job](https://www.upwork.com/jobs/~022126369103176829046)
- $20 fixed, 61 h, 40 proposals, expert, "Fix n8n workflow: website form leads not reaching GoHighLevel CRM"; Nigeria client 14 jobs / $105; hired 1 — [job](https://www.upwork.com/jobs/~022126258732616522976)
- $50 fixed, 74 h, 49 proposals, expert, AI lead generation + SMS outreach system; UK client 173 jobs / $8,472 ($49 per job) — [job](https://www.upwork.com/jobs/~022126061986492833360)
- $7-13/hr full time, 76 h, 62 proposals; US client 66 jobs / $3,818 ($58 per job) — [job](https://www.upwork.com/jobs/~022126033187846278970)
- $105 fixed, 81 h, 48 proposals, expert, voice agent + n8n; Germany, no history — [job](https://www.upwork.com/jobs/~022125959769633195543)
- $10-25/hr, 90 h, 55 proposals; India client 5 jobs / $330 — [job](https://www.upwork.com/jobs/~022125820392707872728)
- $20 fixed, 99.5 h, 44 proposals, expert; Pakistan client 22 jobs / $1,275 ($58 per job) — [job](https://www.upwork.com/jobs/~022125677031767004368)
- 6 of the 10 n8n jobs are marked "expert" while 5 of those 6 have a fixed budget of $5-$105 (same rows as above).

#### Two job-detail reads that confirm the review-farm pattern
- The $50 "Automation Specialist | n8n, Make, Zapier, AI Agents & CRM" job: client record shows 14 jobs posted, 10 contracts, $230 total spend ($23 per contract), 0 hours, hire rate 71%; the five latest closed contracts ran 1-6 days in mid-October 2026 across unrelated fields (data annotation, Shopify development, Shopify listings, LinkedIn outreach, data analysis), each with 5-star feedback in both directions; the description is one generic paragraph with no task; 1 already hired while 48 proposals accumulated; applying costs 14 Connects — [job](https://www.upwork.com/jobs/~022126905231581052333)
- The $20 "Fix n8n workflow" job: the text says "We run a small plumbing business in Texas" while the client company is located in Lagos, Nigeria; client record shows 15 jobs posted, 12 contracts, $125 total spend (about $10 per contract), 0 hours, 7 open jobs across WooCommerce, React/Supabase, video editing, social media and children's book illustration; the contract for this job started 27 Nov 10:55 UTC, 38 minutes after the posting was published at 10:17, yet the job still collected 40 proposals; costs 10 Connects — [job](https://www.upwork.com/jobs/~022126258732616522976)

#### Raw rows: Zapier (title "zapier", 18 Nov to 29 Nov) and Make.com (title "make.com", 12 Nov to 28 Nov)
- Zapier + CallRail + Jobber integration, $16-32/hr, 34 h old, 57 proposals, client with no history, invited 1, hired 0 — [job](https://www.upwork.com/jobs/~022126661454601846189)
- JobTread + Zapier system, $1,500 fixed, 3.4 days, 62 proposals, new client (1 job), hired 0 — [job](https://www.upwork.com/jobs/~022125953917841695452)
- White-label automation builder for a French agency (n8n / Make / Zapier), $24-48/hr, expert, 7.3 days, 96 proposals; client 38 jobs / $3,085 — [job](https://www.upwork.com/jobs/~022124531237639823573)
- Zapier + GoHighLevel automations, $15-30/hr, 9 days, 35 proposals, client 3 jobs / $13.25, hired 1 — [job](https://www.upwork.com/jobs/~022123884416563680910)
- Make.com / Zapier expert, $10-15/hr, entry level, 11.3 days, 55 proposals; Bangladesh client 11 jobs / $1,689 — [job](https://www.upwork.com/jobs/~022123070865703966350)
- GoHighLevel, Zapier and n8n ongoing support, $15 fixed, 11.5 days, 20 proposals; UK client 45 jobs / $461 ($10 per job), hired 1 — [job](https://www.upwork.com/jobs/~022123012085612018786)
- "Make.com Automation Expert", $1,000 fixed, expert, 13.3 days, 227 proposals; client 5 jobs / $34,581; hired 1 — [job](https://www.upwork.com/jobs/~022122358753516870302)
- Voiceflow chatbot with Make.com + Airtable, $400 fixed, 11.5 days, 91 proposals, 22 invited to interview, hired 0; the row carries applied: true (the freelancer already bid here) — [job](https://www.upwork.com/jobs/~022123028061971423445)
- Airtable and Make.com specialist, $10-15/hr, title says "Certified Expert", text states a preference for India, Philippines, Pakistan, Bangladesh and other Asian countries; 36 proposals, hired 1; client 10 jobs / $56,585 — [job](https://www.upwork.com/jobs/~022122422651859878953)
- "Make.com Automation Expert", $15-32/hr, 12.9 days, 36 proposals, Nigeria client 2 jobs / $0, hired 1 — [job](https://www.upwork.com/jobs/~022122500611318582321)
- CentralReach + Make.com + ClickUp, $35-80/hr, expert, HIPAA skill, 17.6 days, 96 proposals, 17 invited — [job](https://www.upwork.com/jobs/~022120810698230633978)
- Advanced n8n specialist (GHL, HubSpot, Make.com, Zoho), $400 fixed, 8.6 days, 26 proposals, new client, hired 1 — [job](https://www.upwork.com/jobs/~022124064044367405511)
- GoHighLevel is named in the title of 3 of the 10 "zapier" results and 2 of the 10 "make.com" results (rows above plus [job](https://www.upwork.com/jobs/~022122866547973493312) and [job](https://www.upwork.com/jobs/~022123410826260870127)).

#### Raw rows: Telegram bots (title "telegram bot"; the search returned 8 jobs in total, hasMore false)
- Senior full-stack Python developer for Telegram bot (B2B SaaS), $25-65/hr, expert, 16 h old, 35 proposals, 42 invites sent, 17 invited to interview, hired 0; Armenia client 4 jobs / no spend — [job](https://www.upwork.com/jobs/~022126936396140576173)
- "Telegram Bot Expert" (rates table bot), $20 fixed, 53 h, 25 proposals, hired 1; Turkey client 363 jobs / $5,155 ($14 per job) — [job](https://www.upwork.com/jobs/~022126384096281939349)
- Python price-drop alert bot (Telegram + Stripe), $800 fixed, 8.2 days, 49 proposals, hired 1; UAE client 2 jobs / no spend — [job](https://www.upwork.com/jobs/~022124188763517115038)
- E-commerce Telegram bot with admin panel (Python), $500 fixed, 12.2 days, 63 proposals, hired 0; Ukraine client 6 jobs / no spend — [job](https://www.upwork.com/jobs/~022122740854425613295)
- AI-powered Telegram bot (LLM, data API, payments), $1,000 fixed, 21.3 days, 73 proposals, 6 invited, hired 1; Germany client, first job — [job](https://www.upwork.com/jobs/~022119475010848570457)
- "Need Someone To Create a Telegram Bot" (crypto shop bot), $5 fixed, entry level, 23.5 days, 22 proposals, hired 0; Philippines client 100 jobs / $703 ($7 per job) — [job](https://www.upwork.com/jobs/~022118663742994893013)
- Telegram AI English tutor bot (Python, FastAPI, Redis, Docker, anthropic and Gemini skills), $200 fixed, expert, 25.4 days, 24 proposals, hired 1; Poland client 2 jobs / no spend — [job](https://www.upwork.com/jobs/~022117976558421471837)
- Node.js backend + WhatsApp (WPPConnect/Baileys) + Mistral AI + Telegram, hourly, expert, 41 days, 51 proposals, hired 0; Spain client 5 jobs / $70 — [job](https://www.upwork.com/jobs/~022112208488561678888)
- Python is named in the title or skills of 5 of the 8 Telegram jobs; Node.js is the main stack in 1 (rows above).

#### Raw rows: small bot jobs (title "bot", fixed, up to $150; 13 Nov to 27 Nov)
- Grok bot setup for a delivery business (Supabase, Slack), $150, 2.5 days, 26 proposals, 1 invited, hired 0; Pakistan client, no history — [job](https://www.upwork.com/jobs/~022126290445371579616)
- Discord server setup and bot configuration, $75, 4.9 days, 15 proposals, hired 1; US client 18 jobs / $9,000 — [job](https://www.upwork.com/jobs/~022125419181638996734)
- Patch an existing Python SeleniumBase bot (CAPTCHA pause), $50, entry level, 6.4 days, 39 proposals, hired 1; US client 56 jobs / $15,869 — [job](https://www.upwork.com/jobs/~022124862841179791815)
- "Python + Next.js to review and take our AI chat bot product live", $110, expert, 11.2 days, 43 proposals, hired 1; Ukraine client 3 jobs / $100; applied: true — [job](https://www.upwork.com/jobs/~022123110709519589589)
- ChatGPT WhatsApp bot, $50, 16.9 days, 43 proposals, hired 0; Dominican Republic client 42 jobs / $459 ($11 per job) — [job](https://www.upwork.com/jobs/~022121059026606528667)
- The other 4 of the 10 "bot" results are not development work (a paid interview about fraud bots, voice-bot call testing, two voice-actor jobs), e.g. [job](https://www.upwork.com/jobs/~022125224954832201864), [job](https://www.upwork.com/jobs/~022123636090474783175)

#### Raw rows: Google Sheets / Apps Script
- Title "google sheets": 6 of the 10 newest are data entry, virtual assistant, research or bookkeeping, e.g. $3-5/hr data entry with 27 proposals at 10 h — [job](https://www.upwork.com/jobs/~022127027626285256085); $5 fixed data entry with 66 proposals — [job](https://www.upwork.com/jobs/~022125627369898431230)
- Pensoft payroll Google Sheet template to XML, $40 fixed, 5.4 days, 20 proposals, 2 invited, hired 0; US client 2 jobs / $1,286 — [job](https://www.upwork.com/jobs/~022125224895666069717)
- Automated financial dashboard in Google Sheets, hourly, 5.4 days, 85 proposals, 5 invited; UK client 9 jobs / $7,086 — [job](https://www.upwork.com/jobs/~022125206203019749663)
- Production tracker for a printing company, hourly, 5.9 days, 78 proposals; Guyana client 34 jobs / $1,162 — [job](https://www.upwork.com/jobs/~022125034040832745927)
- "AI invoice processing from Gmail to Google Sheets in n8n or Make", $100 fixed, expert, 6.4 days, 101 proposals, hired 1; Serbia client 2 jobs / $263 — [job](https://www.upwork.com/jobs/~022124873814467199667)
- "Google Apps Script Developer for Classroom Automation", $150 fixed, 2.6 h old, 25 proposals, 3 invites sent, 2 already invited to interview; client record: 4 jobs posted, 4 with hires, hire rate 100%, $509.50 spent; no preferred qualifications set; bid amounts recorded $40 to $200, average $142 (basis unspecified by the API); 16 Connects to apply — [job](https://www.upwork.com/jobs/~022127140083096099994)
- Google Workspace and Apps Script developer (healthcare onboarding), $10-20/hr, expert, 9.2 days, 16 proposals, 5 invited; states "We do not review proposals written by AI"; HIPAA skill — [job](https://www.upwork.com/jobs/~022123861184049577058)
- Google Sheets / Apps Script expert to finalize a CRM, $3,000 fixed, 14.2 days, 115 proposals, 5 invited, hired 0; applied: true — [job](https://www.upwork.com/jobs/~022122037532659125297)
- Etsy orders to Google Sheets automation, $50 fixed, 11.8 days, 51 proposals, 19 invited, hired 0; India client 223 jobs / $7,109 ($32 per job) — [job](https://www.upwork.com/jobs/~022122912024892006854)
- Convert Google Sheet to AppSheet, $25 fixed, 12.9 days, 25 proposals; France client 173 jobs / $7,809 ($45 per job) — [job](https://www.upwork.com/jobs/~022122493932068336920)
- Fix 3 modules in a Google Sheets and Pipedrive integration, $10 fixed, 13.7 days, 21 proposals, hired 1; South Africa client 579 jobs / $11,369 ($19.6 per job, 660 reviews) — [job](https://www.upwork.com/jobs/~022122218428871838769)
- The "apps script" title search matched unrelated "app ... script" jobs (TikTok creators, React developers); only 3 of 10 were Apps Script work, and 6 of the 10 jobs carrying the skill "Google Apps Script" under $150 were mis-tagged (stereogram design, Google Maps listing removal, Google Workspace email setup), e.g. [job](https://www.upwork.com/jobs/~022124671104582614026)

#### Raw rows: AI chatbots / agents
- Senior AI engineer, multi-agent automation, $75-100/hr, 1.7 h old, 44 proposals, 4 invited — [job](https://www.upwork.com/jobs/~022127153397578386837)
- "AI Agent Engineer – Claude (Anthropic) – Hospitality Booking & Customer Service Assistant", $1,000 fixed, expert, 1.9 h old, 80 proposals, 17 invited; UK client 1 job / $90 — [job](https://www.upwork.com/jobs/~022127151519115443629)
- "Hermes AI Agent – VPS Installation & Business Assistant Setup", $75 fixed, 3.9 h old, 30 proposals, 0 invited; scope: install on VPS, connect OpenAI API, 24/7 operation with auto-restart, Telegram for a personal assistant, separate assistants with isolated memory, scheduled automations, basic security, walkthrough; asks for previous Hermes experience; client record: 35 jobs posted, 24 contracts, hire rate 49%, $1,943 spent, 55.67 hours; no preferred qualifications; bids recorded $50 to $500, average $93; 18 Connects — [job](https://www.upwork.com/jobs/~022127121060908113120)
- "AI Engineer to Build Claude Agents for Claims Document Automation", hourly, 7.5 h old, 221 proposals; client 20 jobs / $36,356 — [job](https://www.upwork.com/jobs/~022127066783995930502)
- DevOps engineer for Claude-based agent systems, $300 fixed, expert, 12.2 h, 69 proposals — [job](https://www.upwork.com/jobs/~022126995996525995910)
- AI agent and marketing training (3-6 h live training session), $30-60/hr, 7.8 h, 26 proposals — [job](https://www.upwork.com/jobs/~022127062363913777744)
- Agentic AI developer for corporate solutions, $8-50/hr, 26 h, 126 proposals — [job](https://www.upwork.com/jobs/~022126785068277890477)
- GoHighLevel Voice AI fix, hourly, featured, 24.8 h, 50 proposals, 12 invited; client 603 jobs / $333,190 — [job](https://www.upwork.com/jobs/~022126805751473044909)
- WhatsApp AI chatbot, $15 fixed, expert, 26.7 h, 21 proposals, hired 1; US client 11 jobs / $45 ($4 per job) — [job](https://www.upwork.com/jobs/~022126775765878910920)
- AI chatbot expert for e-commerce support, $5,000 fixed, 34.8 h, 72 proposals — [job](https://www.upwork.com/jobs/~022126653809955066749)
- "Fix Agentic RAG & LLM Pipeline (LangGraph)", hourly, 4.3 days, 134 proposals, hired 1; new client — [job](https://www.upwork.com/jobs/~022125630014453240574)
- AI chatbot developer for healthcare platform, $20-35/hr, 4.6 days, 483 proposals, hired 1 — [job](https://www.upwork.com/jobs/~022125516279130673918)
- AI full-stack developer (agents, RAG chatbot), $15-35/hr, 6.5 days, 253 proposals — [job](https://www.upwork.com/jobs/~022124814557581074887)
- SMS chatbot + CRM for real estate, $3-15/hr, 6.7 days, 138 proposals — [job](https://www.upwork.com/jobs/~022124767045147915247)
- Voice agents, chatbots, missed-call text-back (n8n / GoHighLevel), $100 fixed, 7.5 days, 29 proposals, hired 1; Vietnam client 122 jobs / $8,508 — [job](https://www.upwork.com/jobs/~022124461017348928495)

#### Raw rows: web scraping
- "Web Scraping for E-Commerce Sellers" (collect seller emails and company names), $15 fixed, expert, 2.2 h old, 4 proposals; Canada client, no history — [job](https://www.upwork.com/jobs/~022127146854677163976)
- Price-comparison scraper for Estonian hardware stores, hourly, 7.9 h, 54 proposals; client 10 jobs / $465 — [job](https://www.upwork.com/jobs/~022127060945625624520)
- "Simple Web Scraper" (one site: name, price, barcode), hourly, 10.8 h, 73 proposals; Portugal client 59 jobs / $7,443 — [job](https://www.upwork.com/jobs/~022127016621727816858)
- Court records scraper, $1,000 fixed, 26 h, 63 proposals — [job](https://www.upwork.com/jobs/~022126787941003700102)
- Scraping infrastructure expert, $2,000 fixed, 26.6 h, 32 proposals — [job](https://www.upwork.com/jobs/~022126777620126183368)
- "Need to Create A Scraper For Leads" (Google LSA advertisers without a website), $100 fixed, 5.3 days, 24 proposals, hired 0; US client, first job — [job](https://www.upwork.com/jobs/~022125253044230279579)
- "Python Developer for Basic Web Scraping", $10 fixed, 5.3 days, 60 proposals, hired 1; Australia client 199 jobs / $3,879 ($19.5 per job, 166 reviews) — [job](https://www.upwork.com/jobs/~022125251302400940587)
- "Senior Python Engineer" audit of a scraping backend, $100 fixed, expert, 5.3 days, 52 proposals — [job](https://www.upwork.com/jobs/~022125266554266895027)
- Supplier account data scraper, $5 fixed, 5.8 days, 17 proposals, 5 invited; India client 36 jobs / $1,142 — [job](https://www.upwork.com/jobs/~022125082512201997816)
- Scraping Malaysian business data, $50 fixed, entry level, 5.9 days, 50 proposals, hired 1; client 25 jobs / $1,973 — [job](https://www.upwork.com/jobs/~022125035350371883678)
- E-commerce website discovery scraper, $50 fixed, expert, 8.7 days, 21 proposals; Hong Kong client 443 jobs / $21,477 ($48 per job) — [job](https://www.upwork.com/jobs/~022124040562234323951)
- Real-estate register scrape, 400,000+ records, $100 fixed, 10.4 days, 21 proposals, 7 invited, hired 1; Brazil client 17 jobs / $910 — [job](https://www.upwork.com/jobs/~022123419451089478086)
- Weekly event-data pipeline (Eventfrog API + 2 small scrapers, Python), $80 fixed, 13.4 days, 49 proposals, hired 1; Switzerland client, first job; applied: true — [job](https://www.upwork.com/jobs/~022122320755585381656)
- Python is named in the title or skills of 6 of the 10 small scraping jobs; none names Node.js (rows above).

#### Raw rows: small API / bug-fix / generic automation
- Fix AI invoice app (Gemini API, Next.js, MongoDB, Node.js), 1-day turnaround, $20 fixed, 16.5 h old, 36 proposals, hired 1; India client 2 jobs / $70 — [job](https://www.upwork.com/jobs/~022126930953047514336)
- AI SaaS bug fixes and API integration, $30 fixed, 2.3 days, 49 proposals, hired 1; Australia client 199 jobs / $3,879 — [job](https://www.upwork.com/jobs/~022126355351499188102)
- Laravel small web app, $100 fixed, expert, 3.7 days, 86 proposals, hired 1 — [job](https://www.upwork.com/jobs/~022125845779747053802)
- "Agentic AI Developer for API Integration", $25 fixed, 4.3 days, 61 proposals, hired 1; US client 109 jobs / $2,046 ($18.8 per job) — [job](https://www.upwork.com/jobs/~022125616011929310416)
- MySQL + REST API backend with Redis (PHP), $40 fixed, 4.5 days, 25 proposals; India client 146 jobs / $1,159 ($7.9 per job) — [job](https://www.upwork.com/jobs/~022125531371403752621)
- Stripe subscription billing for a SaaS (Node.js, MySQL), $55 fixed, expert, 6.1 days, 46 proposals, hired 0; Germany client, no history — [job](https://www.upwork.com/jobs/~022124960490668972702)
- "API Error Fix for Website Integration" (PHP, WordPress, Stripe), $50 fixed, expert, 8.2 days, 51 proposals, 2 invited, hired 0; Italy client 47 jobs / $6,342 — [job](https://www.upwork.com/jobs/~022124199862149366451)
- "Integration developer for AI automation projects (APIs + browser automation)", TypeScript / Python, $35-60/hr, expert, 38 h, 147 proposals — [job](https://www.upwork.com/jobs/~022126602749609781126)
- 3 of the 10 newest "api integration" titles are WordPress / WooCommerce jobs, e.g. 117 proposals at 54 h — [job](https://www.upwork.com/jobs/~022126368161398531974)
- GoHighLevel and ManyChat automation, $10 fixed, entry level, 4.8 h old, 14 proposals, hired 1 already; US client 176 jobs / $2,184 ($12.4 per job, 167 reviews) — [job](https://www.upwork.com/jobs/~022127107153250274709)
- "AI Social Media & Communication Automation", $10 fixed, posted twice by the same UK client (6 jobs, no spend): 7 proposals at 8.7 h and 8 proposals at 10.7 h — [job](https://www.upwork.com/jobs/~022127048644249001114), [job](https://www.upwork.com/jobs/~022127017531442863328)
- Power Automate / Planner task tracker, $125 fixed, 14.8 h, 24 proposals; US client 2 jobs / no spend — [job](https://www.upwork.com/jobs/~022126956328760835501)
- "Simple Document Automation Job" (login section + question form + generated investor one-pager), $100 fixed, entry level, 16.7 h, 80 proposals; Canada client 13 jobs / $150 — [job](https://www.upwork.com/jobs/~022126926842741543805)
- GoHighLevel landing page, funnel and workflow setup, $50 fixed, 14.4 h, 20 proposals; India client 59 jobs / $3,376 (197 reviews) — [job](https://www.upwork.com/jobs/~022126962098896379034)

### Inferences
- Rough count of genuine small jobs (normal client history, concrete task, budget $40-$150) seen in the last 2 weeks across all samples: Apps Script classroom $150, Pensoft sheet template $40, Discord setup $75, Selenium bot patch $50, Hermes agent setup $75, scraper for leads $100, Malaysian business scrape $50, Brazil register scrape $100, St. Gallen pipeline $80, AI chat bot review $110, Power Automate tracker $125, Grok bot setup $150. That is about a dozen in two weeks from 16 keyword samples of 10 rows each; the true number is higher because each sample is capped at 10 rows, but it is clearly "a few per week per keyword", not dozens per day.
- In n8n / Make / Zapier the sub-$150 segment is dominated by templated "Automation Specialist" postings with generic text, "expert" level and $5-$50 budgets. Two were confirmed as farm-like from the client record (contracts of $10-$23 on average, 0 hours, unrelated job types, hire made within minutes). These are not real openings for an outsider even though they look like the perfect small first job.
- The label "small" is often false: several sub-$150 postings describe large scopes (Stripe subscription billing for $55, 400,000-record scrape for $100, senior backend audit for $100, "ongoing" support for $15-$20 with "more than 6 months" duration).

### Gaps
- Hourly small jobs (a few hours of work) could not be isolated; budget_max filters fixed-price only.
- Discord and WhatsApp bots were only seen through the generic "bot" under-$150 search (1 Discord, 2 WhatsApp); no dedicated searches were run because of the call budget and rate limits.
- No "claude" or "openai" title search was run; Claude-specific jobs were only seen inside the "ai agent" results (3 of 10).
- Jobs/day are lower bounds from title matches; total niche volume was not measured.
- Whether listed jobs with total_hired = 1 are still accepting proposals is not known.

## 2. How does competition compare in the first hour after posting (proposal counts vs job age)?

### Takeaway
No posting younger than 1.7 hours was in any sample, so the first hour itself was not observed; by 2-4 hours a job with a real budget already has 25-80 proposals, and AI-agent and n8n jobs pass 50 within about 2-8 hours. Only $10-$15 jobs from clients with no history stayed under 10 proposals after 2-10 hours.

### Cited Findings
Youngest jobs in the samples, sorted by age (proposal count at that age):
- 1.7 h: 44 proposals, senior multi-agent engineer, $75-100/hr — [job](https://www.upwork.com/jobs/~022127153397578386837)
- 1.9 h: 80 proposals, Claude agent engineer, $1,000 fixed — [job](https://www.upwork.com/jobs/~022127151519115443629)
- 2.2 h: 4 proposals, web scraping of seller contacts, $15 fixed, client with no history — [job](https://www.upwork.com/jobs/~022127146854677163976)
- 2.6 h: 25 proposals and 2 already invited to interview, Apps Script classroom automation, $150 fixed — [job](https://www.upwork.com/jobs/~022127140083096099994)
- 3.9 h: 30 proposals, Hermes agent VPS setup, $75 fixed — [job](https://www.upwork.com/jobs/~022127121060908113120)
- 4.8 h: 14 proposals, GoHighLevel + ManyChat, $10 fixed, already hired 1 — [job](https://www.upwork.com/jobs/~022127107153250274709)
- 5.1 h: 61 proposals, n8n / Make / Zapier automation specialist, $100 fixed — [job](https://www.upwork.com/jobs/~022127101836894543072)
- 5.4 h: 7 proposals, featured Google Sheets fact-checking job with 50 invites sent and 5 invited to interview — [job](https://www.upwork.com/jobs/~022127098186799447469)
- 7.5 h: 221 proposals, Claude agents for claims automation, hourly — [job](https://www.upwork.com/jobs/~022127066783995930502)
- 7.8 h: 26 proposals, AI agent training sessions, $30-60/hr — [job](https://www.upwork.com/jobs/~022127062363913777744)
- 7.9 h: 54 proposals, price-comparison scraper, hourly — [job](https://www.upwork.com/jobs/~022127060945625624520)
- 8.7 h and 10.7 h: 7 and 8 proposals, $10 social media automation (client with 6 jobs, no spend) — [job](https://www.upwork.com/jobs/~022127048644249001114)
- 10.8 h: 73 proposals, "Simple Web Scraper", hourly — [job](https://www.upwork.com/jobs/~022127016621727816858)
- 14.8 h: 24 proposals, Power Automate tracker, $125 fixed — [job](https://www.upwork.com/jobs/~022126956328760835501)
- 16 h: 35 proposals, senior Python Telegram bot, with 42 client invites sent — [job](https://www.upwork.com/jobs/~022126936396140576173)
- 16.5 h: 36 proposals, $20 Gemini invoice app fix, already hired — [job](https://www.upwork.com/jobs/~022126930953047514336)
- 16.7 h: 80 proposals, "Simple Document Automation Job", $100 fixed, entry level — [job](https://www.upwork.com/jobs/~022126926842741543805)

Final proposal counts on older jobs by sub-niche (from the raw rows in section 1):
- n8n: 26 to 62 on all 10; none below 26 — [example](https://www.upwork.com/jobs/~022126369103176829046)
- Telegram bot: 22 to 73 after 1 to 6 weeks; the $200 AI tutor bot closed a hire with 24 proposals — [job](https://www.upwork.com/jobs/~022117976558421471837)
- Apps Script automation: 16 to 25 on three jobs (classroom, healthcare onboarding, AppSheet conversion), 51 to 115 on three others — [job](https://www.upwork.com/jobs/~022123861184049577058)
- AI chatbot / agent: 134, 138, 221, 253, 483 on five jobs within a week — [job](https://www.upwork.com/jobs/~022125516279130673918)
- Small scraping: 17 to 60 — [job](https://www.upwork.com/jobs/~022125251302400940587)
- Small API fixes: 11 to 86 — [job](https://www.upwork.com/jobs/~022125845779747053802)

Cost of competing:
- Connects required on the four jobs read in detail: 10 (for a $20 job), 14 ($50), 16 ($150), 18 ($75); the account's Connects balance was 97 at the time of reading — [job](https://www.upwork.com/jobs/~022127121060908113120), [job](https://www.upwork.com/jobs/~022127140083096099994)

External context (web search snippets, not opened in full):
- A job-alert vendor's analysis of about 1.7 million Upwork jobs (Sep 2025 to Aug 2026) is reported as: 13.4 proposals per hire on average, only 40% of jobs hire anyone, and a software job that hired rose from 20 proposals in Feb 2026 to 35 in Aug 2026. The source sells a product; figures were read from a search summary only — [UpHunt](https://uphunt.io/blog/upwork-low-competition-high-paying-jobs-2026)
- A DEV article cites a Reddit example of 49 proposals sent in 90 days with only 7 viewed — [DEV Community](https://dev.to/mxomasuku/the-people-on-the-other-side-of-your-upwork-proposal-4pno)
- Upwork states that when a client receives many proposals it shows the closest matches first, and that generic cover letters are a common reason proposals go unseen — [Upwork](https://www.upwork.com/resources/why-are-my-proposals-not-being-viewed)

### Inferences
- A proposal sent more than 2-3 hours after posting in n8n, AI agent or scraping lands behind 25-80 others; that matches the freelancer's result of about 14 unviewed proposals in exactly these keywords (n8n, RAG chatbots, AI agents, Python pipelines).
- With 97 Connects and 10-18 Connects per proposal, the account can send roughly 5 to 9 more proposals before buying Connects, so the target list has to be narrow.
- Speed matters more than polish for the genuine small jobs: the Apps Script classroom job had 2 interview invitations out within 2.6 hours.
- Low proposal counts (4 to 8) appear only on $10-$15 jobs from clients with no spend, which are weak review sources.

### Gaps
- True first-hour numbers were not observed (no sampled job was under 1.7 h old).
- No comparison data for website work was collected in this task, so "less competition than website work" cannot be stated from these notes.
- Whether the freelancer's earlier proposals were boosted, and at what job age they were sent, is unknown.
- The UpHunt and DEV figures were not verified against the original pages.

## 3. Where does his real proof (Telegram bots, Node.js, Claude API) match the jobs most directly?

### Takeaway
The closest matches are "set up / deploy an AI assistant with Telegram on a VPS" jobs and AI-powered Telegram bots, but the first kind is rare (1 seen) and Telegram bot postings mostly ask for Python, not Node.js. Claude-named jobs exist daily but are $300-$1,000+ or hourly with 69 to 221 proposals within 12 hours.

### Cited Findings
- The Hermes agent job asks for: VPS install, OpenAI API connection, 24/7 operation with auto-restart, Telegram personal assistant, isolated memory per assistant, scheduled automations, basic security, a walkthrough; budget $75; it explicitly asks for previous Hermes experience and says the client is not looking to build an agent from scratch; 30 proposals at 3.9 h; no preferred qualifications set — [job](https://www.upwork.com/jobs/~022127121060908113120)
- AI-powered Telegram bot with LLM, data API, notifications and paid subscriptions: $1,000, first-time client, 73 proposals, hired 1; skills listed are Python, API, chatbot development — [job](https://www.upwork.com/jobs/~022119475010848570457)
- Telegram AI English tutor bot: $200, 24 proposals, hired 1, client with 2 jobs and no prior spend; stack in the skills list is Python, FastAPI, SQLAlchemy, Redis, Docker, anthropic, Gemini API — [job](https://www.upwork.com/jobs/~022117976558421471837)
- Price-drop and airfare alert bot (Telegram + Stripe + scraping): $800, Python, 49 proposals, hired 1 — [job](https://www.upwork.com/jobs/~022124188763517115038)
- Node.js is the stated stack in: the Spain backend + WhatsApp/Telegram AI bot job (hourly, expert, 51 proposals, open 41 days, hired 0) — [job](https://www.upwork.com/jobs/~022112208488561678888); the $20 Gemini invoice-app fix (Next.js, MongoDB, Node.js) — [job](https://www.upwork.com/jobs/~022126930953047514336); the $55 Stripe billing job (Node.js, MySQL) — [job](https://www.upwork.com/jobs/~022124960490668972702); the TypeScript/Python integration developer role at $35-60/hr with 147 proposals — [job](https://www.upwork.com/jobs/~022126602749609781126)
- Claude named in the title: Claude agent engineer $1,000 (80 proposals at 1.9 h, skills include Retrieval Augmented Generation, Firebase, Google Cloud) — [job](https://www.upwork.com/jobs/~022127151519115443629); Claude agents for claims documents (221 proposals at 7.5 h, skills include Claude API, Python, RAG) — [job](https://www.upwork.com/jobs/~022127066783995930502); DevOps for Claude agent systems $300 (Kubernetes, CI/CD, 69 proposals) — [job](https://www.upwork.com/jobs/~022126995996525995910)
- His job-post collector experience (RSS/Telegram collection + AI classification) overlaps with small data-pipeline jobs such as the St. Gallen event pipeline ($80, API + 2 scrapers, Python, 49 proposals, hired 1, already applied) — [job](https://www.upwork.com/jobs/~022122320755585381656) — and the price-comparison scraper (54 proposals at 8 h) — [job](https://www.upwork.com/jobs/~022127060945625624520)
- Platform-specific experience he does not have is named in many automation titles: GoHighLevel (5 of 20 Zapier/Make results), Voiceflow, Vapi voice agents, JobTread, Jobber, CallRail, Airtable "Certified Expert", ManyChat — [job](https://www.upwork.com/jobs/~022123884416563680910), [job](https://www.upwork.com/jobs/~022122422651859878953), [job](https://www.upwork.com/jobs/~022126369103176829046)
- Rows marked applied: true (already bid by this account) and their state: $3,000 Sheets/Apps Script CRM, 115 proposals, 5 invited, hired 0 — [job](https://www.upwork.com/jobs/~022122037532659125297); $400 Voiceflow + Make.com chatbot, 91 proposals, 22 invited, hired 0 — [job](https://www.upwork.com/jobs/~022123028061971423445); $110 AI chat bot review, 43 proposals, hired 1 — [job](https://www.upwork.com/jobs/~022123110709519589589); $80 event pipeline, 49 proposals, hired 1 — [job](https://www.upwork.com/jobs/~022122320755585381656)

### Inferences
- His strongest, most literal proof ("I run my own Telegram + Claude assistant on a server with reminders and monitoring") maps onto assistant-deployment jobs (Hermes, Grok bot setup, OpenClaw-style setups) better than onto "build me an n8n workflow" jobs. These are small ($75-$150), need no client-work history in a named SaaS, and can be done in writing.
- For Telegram bot builds the proof matches but the language does not: 5 of 8 postings name Python. A proposal would have to argue for Node.js/TypeScript or he would need to accept Python.
- Telegram bot buyers in the sample are mostly first-time clients (6 of 8 with no spend) who still hired (3 of those 6). First-time clients cannot filter by the freelancer's history as strictly as agencies do, and proposal counts (24 to 73 over weeks) are the lowest of the AI-related keywords. Budgets there are $200-$1,000, not under $150.
- Two of the four jobs he already applied to hired someone else, and the other two have 91 and 115 proposals with 5 to 22 interviews under way, so his earlier targets were among the most crowded postings in the family.

### Gaps
- Only 1 assistant-deployment job was seen; how often such jobs appear per week was not measured (a search on titles like "agent setup", "openclaw", "hermes", "vps" was not run).
- Stack requirements were read from titles, skills and 200-character snippets for most jobs; full descriptions were read for only 4 jobs.
- Whether clients accept Node.js when the post says Python is unknown.

## 4. Is there a sub-niche with clearly less competition than website work, or is this family hopeless for a profile with zero reviews?

### Takeaway
The family is not uniformly hopeless, but four of the seven sub-niches (n8n, Make/Zapier, AI chatbots/agents, generic API integration) are poor places for a first contract: 26 to 483 proposals per job and a cheap segment dominated by farm-like clients. The comparatively workable pockets are Apps Script automation, small bot/assistant setup jobs and Telegram bots, each with only a few suitable postings per week; whether they beat website work cannot be answered from this data.

### Cited Findings
Stated requirements that can block a newcomer:
- None of the 4 jobs read in detail set preferred qualifications: job success score 0, earnings "Any", English "Any", Rising Talent not required, all freelancer types — [job](https://www.upwork.com/jobs/~022127121060908113120), [job](https://www.upwork.com/jobs/~022127140083096099994), [job](https://www.upwork.com/jobs/~022126905231581052333), [job](https://www.upwork.com/jobs/~022126258732616522976)
- "Expert" experience level is set on 6 of 10 n8n jobs, including $5 and $20 ones — [job](https://www.upwork.com/jobs/~022126657402675589712)
- Named-tool experience requested: Hermes — [job](https://www.upwork.com/jobs/~022127121060908113120); "Certified Expert" for Airtable/Make with a stated preference for freelancers in Asian countries — [job](https://www.upwork.com/jobs/~022122422651859878953); HIPAA context — [job](https://www.upwork.com/jobs/~022120810698230633978)
- "We do not review proposals written by AI" — [job](https://www.upwork.com/jobs/~022123861184049577058)
- GitHub profile and an open-source repository reviewed before starting — [job](https://www.upwork.com/jobs/~022125930479946617598)
- Live training sessions (3-6 hours) required in one AI agent job, which conflicts with "no calls" — [job](https://www.upwork.com/jobs/~022127062363913777744)
- Client invitations drive some hires: 42 invites sent on the senior Telegram bot job, 50 on the featured Sheets research job, 22 interviews on the Voiceflow job — [job](https://www.upwork.com/jobs/~022126936396140576173), [job](https://www.upwork.com/jobs/~022123028061971423445)

Client genuineness by sub-niche (counts from the summary table; farm-like = many jobs, under about $30 per posted job):
- Farm-like or confirmed farm clients sit in the cheapest jobs of every sub-niche: 4 of 10 n8n, 3 of 10 Zapier, 2 of 8 Telegram (both under-$150 jobs), 3 of 10 small API, 2 of 10 small scraping, 2 of 4 small Apps Script automation — examples: [job](https://www.upwork.com/jobs/~022126384096281939349), [job](https://www.upwork.com/jobs/~022125531371403752621), [job](https://www.upwork.com/jobs/~022122218428871838769)
- Farm-like jobs fill immediately: hired 38 minutes after posting on the $20 n8n fix; hired within 4.8 hours on the $10 GoHighLevel job; hired within 18 hours on the $50 automation job — [job](https://www.upwork.com/jobs/~022126258732616522976), [job](https://www.upwork.com/jobs/~022127107153250274709), [job](https://www.upwork.com/jobs/~022126905231581052333)
- Upwork's own guidance says fake jobs are not common and that some red flags are only signs of a new client; no verified 2026 measurement of farm postings was found — [Upwork](https://www.upwork.com/resources/spotting-fake-job-posts)

Outcomes (hire visible on the listing):
- Telegram bot title search: 4 of 8 hired; hires on $200, $800 and $1,000 jobs came from clients with no prior spend — [job](https://www.upwork.com/jobs/~022124188763517115038)
- Small scraping: 4 of 10 hired; small API: 5 of 10; "ai agent" (jobs under 27 h old): 1 of 10 — [job](https://www.upwork.com/jobs/~022123419451089478086)
- Long-open jobs with many interviews and no hire: Voiceflow + Make ($400, 22 invited), Sheets CRM ($3,000, 5 invited), Etsy to Sheets ($50, 19 invited) — [job](https://www.upwork.com/jobs/~022122912024892006854)

### Inferences
- Ranking for a first small contract, based only on this sample:
  1. Assistant / bot setup and small bot fixes ($50-$150): direct proof match, 15 to 43 proposals, genuine clients in about half the cases, but only roughly 3 real jobs per week by title.
  2. Google Apps Script automation ($40-$150 and $10-20/hr): mostly genuine clients, 16 to 25 proposals on half of the real jobs, about 2 per week; he has only familiarity here, no shipped proof, and interviews start within 2-3 hours.
  3. Telegram bots: lowest proposal counts among AI-flavoured work and first-time clients who do hire, but about 1.5 postings per week, budgets $200-$1,000 and Python expected.
  4. Small scraping / data scripts: about 5 small postings per week, 17 to 60 proposals, mostly Python, several underpriced scopes.
  5. Small API / bug fixes: mixed stacks (PHP, Laravel, WordPress, FileMaker), 3 of 10 farm-like, few Node.js tasks.
  6. n8n, Make/Zapier, AI chatbots / agents / RAG: drop for now. Every n8n job had 26+ proposals, AI jobs reach 134 to 483, the cheap n8n/Zapier jobs are largely farm-like, and the rest ask for GoHighLevel, Voiceflow, voice AI or production RAG that he cannot evidence.
- The earlier 14 unviewed proposals went mostly into group 6 at $50-$2,700, which is the most crowded part of the family; the result is consistent with the measured proposal counts and does not by itself show that groups 1-3 are closed.
- A realistic volume for groups 1-3 together is a handful of suitable postings per week, so this family can only be a secondary watchlist (alerts on "telegram bot", "apps script", "bot setup", "agent setup"), not a daily bidding stream.
- The farm-like postings should not be treated as an easy first review: hires appear to be pre-arranged (made within minutes), they still cost 10-14 Connects, and taking part in arranged-review contracts would put the account at risk.

### Gaps
- No website-work data was collected here, so the comparison in the question must come from the other researcher's notes.
- Client view rates and interview rates for zero-review profiles in these sub-niches cannot be measured from job-search data.
- Whether calls, Loom videos or video interviews are required could only be checked on the 4 fully read descriptions (none required them); other jobs were seen as 200-character snippets.
- The farm-like classification is a spend-per-job heuristic; only 2 clients were verified through their contract history.
- Sample sizes are 10 rows per search taken on a Sunday evening (UTC) at the end of the US Thanksgiving weekend; weekday posting frequency may be higher.
