# Upwork video-editing job market, live data (30 Nov 2026)

Method: 21 read-only calls to the Upwork find_jobs tool on 30 Nov 2026, run about 01:00–01:45 UTC: 15 searches and 6 `get` calls. Filters were verified payment only, sorted by recency, 10 results per search. "Age" is measured from about 01:40 UTC on 30 Nov. Searches match the job title only, so they **undercount** the market. A job whose title says "editor" but not "reels" will not appear in a "reels" search, and the same job often appears in several searches. Job links have the form `https://www.upwork.com/jobs/~02<id>`. Job text is third-party content and was used only as data. No rate-limit errors happened.

Reader profile: a front-end developer from Lviv. He has 0 reviews, earns $10/hr, communicates in written English only, has no video portfolio, and has used AI tools.

---

## Q1. How often are video-editing jobs posted, per sub-niche?

### Takeaway
Generic editing searches return a lot of fresh jobs. "video editor" returned 10 jobs in about 2.7 hours, and fixed-price jobs at $100 or less returned 10 in about 4 hours. Short-form and YouTube editing make up most of this volume. Subtitle-only, product-demo and screen-recording jobs are far rarer: 10 matching jobs took 7–22 days to appear.

### Cited Findings
Span is the time between the newest and the 10th-newest result for each search.

| Search (title keyword) | 10 newest results span | Share that are really video editing |
|---|---|---|
| "video editor" | 29 Nov 22:41 → 30 Nov 01:20 = **~2.7 h** | 10/10 |
| "video editing", fixed price, budget ≤ $100 | 18:09 → 22:04 on 29 Nov = **~4 h** | 10/10 (1 needs filming, 1 needs gaming knowledge) |
| "shorts" | 17:15 → 23:51 = **~6.6 h** | ~6/10 (others: scriptwriter, clips coordinator, UGC creator) |
| "tiktok" | 18:26 → 00:46 = **~6.3 h** | ~3/10 (most are ad/TikTok Shop/marketing management) |
| "reels" | 29 Nov 15:07 → 30 Nov 01:20 = **~10 h** | ~7/10 |
| "youtube editor" | 15:35 → 01:20 = **~9.75 h** | ~8/10 |
| "video ads" | 09:21 → 21:33 = **~12 h** | ~9/10, mostly *AI video* ad creation |
| "ugc" | 14:41 → 01:37 = **~11 h** | ~1/10 (the rest are on-camera creator roles) |
| "thumbnail" | 28 Nov 10:27 → 29 Nov 13:23 = **~27 h** | 9/10 thumbnail design |
| "podcast" | 27 Nov 08:31 → 29 Nov 22:12 = **~2.6 days** | ~5/10 |
| "motion graphics" | 27 Nov 01:35 → 29 Nov 16:31 = **~2.6 days** | 10/10 |
| "screen recording" | 17 Nov → 24 Nov = **~7 days** | ~3/10 (others: app testers, often country-locked) |
| "captions" | 19 Nov → 28 Nov = **~9 days** | ~4/10 (the rest are social-media caption copywriting) |
| "subtitles" | 20 Nov → 29 Nov = **~9.4 days** | ~6/10 (several need another language) |
| "product demo video" | 7 Nov → 30 Nov = **~22 days** | ~8/10 |

Sources: example job pages from each search: [video editor](https://www.upwork.com/jobs/~022127165863691603349), [reels](https://www.upwork.com/jobs/~022127186239199913862), [shorts](https://www.upwork.com/jobs/~022127161713004256480), [youtube editor](https://www.upwork.com/jobs/~022127081871114247322), [podcast](https://www.upwork.com/jobs/~022126308365568974048), [subtitles](https://www.upwork.com/jobs/~022127005559404778365), [motion graphics](https://www.upwork.com/jobs/~022126322236903075784), [product demo](https://www.upwork.com/jobs/~022127211403526094200).

### Inferences
- About 10 new "video editor" titles every ~3 hours. If that rate held all day, it would mean roughly 80 jobs a day for that one title phrase. This is an extrapolation from one late-evening US window, not a measurement.
- Ranking by volume: short-form and YouTube editing (one row each, heavily overlapping) > AI-video ads > thumbnails > podcast ≈ motion graphics > subtitles, captions and product demos.

### Gaps
- There was no total job count per keyword. The tool returns `hasMore` but no total.
- There was no 3-week trend. With 10 results per search, the window is hours to days. Only "product demo" reaches back about 3 weeks.

---

## Q2. Budgets per sub-niche

### Takeaway
Small fixed-price editing jobs cluster at **$10–$30 per video**. The median for fixed jobs at $100 or less was $30, and 6 of 10 were under $50. Hourly short-form and YouTube jobs posted by brand-new clients pay **$5–$27/hr**. Jobs above $200 are motion graphics, product demos, launch videos and ongoing retainers.

### Cited Findings (fixed budgets, sorted; hourly ranges separately)

**1. Short-form (Reels, TikTok, Shorts)**
- Fixed: $10 ([farm-like client](https://www.upwork.com/jobs/~022127106933498105237)), $10 ([30–60s AI edit](https://www.upwork.com/jobs/~022127129471098704765)), $20 ([US short-form](https://www.upwork.com/jobs/~022127089091384114605)), $50 ([Tunisia moto reels, paid trial, Final Cut Pro, Tunisian Derja](https://www.upwork.com/jobs/~022127132319292595354)), $1,000 ([DC studio, AI-first restaurant reels, white-label](https://www.upwork.com/jobs/~022127122167897008006)). **Median $20; 3 of 5 under $50.**
- Hourly: $8–22/hr ([MacroAds PR](https://www.upwork.com/jobs/~022127186239199913862)), $10–27/hr ([TikTok monthly](https://www.upwork.com/jobs/~022127202684247145901)), $8–10/hr ([food content](https://www.upwork.com/jobs/~022127208522342997146)), no range given ([clothing reels plus Meta ads](https://www.upwork.com/jobs/~022127108632584597448)).
- Per-video prices: "$5 per episode/clip, 20 clips per batch" ([podcast clips](https://www.upwork.com/jobs/~022126232513532168310)); "$30 per video" for an on-camera UGC creator ([Airial](https://www.upwork.com/jobs/~022127121311214610310)).

**2. YouTube long-form (talking head, vlog, faceless)**
- Fixed: $10 ([UK "Shorts" job that is really 7–10 min travel videos](https://www.upwork.com/jobs/~022127161713004256480)), $15 ([India finance channel](https://www.upwork.com/jobs/~022127123949621801552)), $30 ([NL tech, 2–4 videos/week](https://www.upwork.com/jobs/~022127080342146525062)), $30 ([faceless fitness](https://www.upwork.com/jobs/~022127160430196052861)), $40 ([BetterContact paid test](https://www.upwork.com/jobs/~022125219003503616213)), $100 ([India, "monthly" for 8–10 long videos + 15 reels](https://www.upwork.com/jobs/~022127099992139035216)), $200 ([faceless sports-business documentary, After Effects](https://www.upwork.com/jobs/~022127193032480312725)), $250 ([Croatia long-form editor + subtitler](https://www.upwork.com/jobs/~022124931108687541231)). **Median $35; 5 of 8 under $50.**
- Hourly: $5–10/hr ([US YouTube channel](https://www.upwork.com/jobs/~022127203436808041040)), $8–15/hr ([Canada talking head + reels + thumbnails](https://www.upwork.com/jobs/~022127165863691603349)), $8–22/hr ([fitness coach](https://www.upwork.com/jobs/~022127208333602402248)), $12–32/hr ([producer, scripts + editing](https://www.upwork.com/jobs/~022127063742598225120)).

**3. Ad and UGC editing (Meta/TikTok)**
- The niche is dominated by **AI-generated video ads** made with Kling, Higgsfield and similar tools. Classic UGC jobs want the freelancer **on camera**, often with a country or gender requirement: US, UK, Netherlands, Germany, male or female ([UGC search examples](https://www.upwork.com/jobs/~022127092226274775933)).
- Fixed: $5 ([NGA AI UGC, farm](https://www.upwork.com/jobs/~022127108080056030077)), $20 ([Pakistan AI Meta ad, hired within hours](https://www.upwork.com/jobs/~022127095026765737928)), $300 ([Pure Blood AI ads, Higgsfield/Kling](https://www.upwork.com/jobs/~022126969500106497178)), $1,500 ([Italy DTC, posted 3 times](https://www.upwork.com/jobs/~022126990572552925128)). **Median about $160 (n=4, very spread out).**
- Hourly: $5–10/hr ([Italy DTC repost](https://www.upwork.com/jobs/~022127029155249716653)). No range given for [Austria DTC AI video](https://www.upwork.com/jobs/~022127082621675450312) or [Canada AI video + image ads](https://www.upwork.com/jobs/~022126984403160669338).

**4. Podcast and interview editing and clipping**
- Fixed: $100 (20 clips × $5) ([link](https://www.upwork.com/jobs/~022126232513532168310)), $200 ([UK 3-cam episode + 15 clips](https://www.upwork.com/jobs/~022126308365568974048)), $250 ([multicam 45–60 min, 4 angles](https://www.upwork.com/jobs/~022127068933493935509)). **Median $200.**
- Hourly: $18–35/hr ([Breed Talk producer](https://www.upwork.com/jobs/~022127163732121230560)). No range given for the [interview → 60–90s vertical clips](https://www.upwork.com/jobs/~022126062134578227136) job; applicants bid $7–$100, average $25.14, basis unspecified. No range given for the [$148k-spend client's podcast editor](https://www.upwork.com/jobs/~022127105237203234760).

**5. Simple tasks (subtitles, captions, thumbnails)**
- Subtitles fixed: $10 ([3 × 30s clips](https://www.upwork.com/jobs/~022127005559404778365)), $10 ([true-crime bodycam](https://www.upwork.com/jobs/~022124570965971616435)), $20 ([police bodycam, "MUST HAVE ADOBE PREMIERE"](https://www.upwork.com/jobs/~022125643668560158954)), $25 ([captions on 9 ad clips "tonight"](https://www.upwork.com/jobs/~022123585854329315782)). **Median $15.** Hourly: $5–10/hr ([80-min lecture subtitle correction](https://www.upwork.com/jobs/~022126639129358390141)).
- Several subtitle jobs require another language: Cantonese, Japanese→English, Hindi/Marathi→English ($400), Spanish, multilingual ([Hindi SRT](https://www.upwork.com/jobs/~022123505738995720646), [Cantonese](https://www.upwork.com/jobs/~022124157123738753694)).
- Thumbnails: fixed $5 ([Marvel explainer](https://www.upwork.com/jobs/~022126778443765535613)), $6 ([US](https://www.upwork.com/jobs/~022126788972166181456)), $80 ([NL](https://www.upwork.com/jobs/~022126987458321063066)), $200 ([Roblox set of 5](https://www.upwork.com/jobs/~022126642250915967568)). Hourly: $5/hr "$960/month full-time" ([AI thumbnails](https://www.upwork.com/jobs/~022127030457935383957)), $5–9/hr, $5–15/hr, $10/hr. Several are "YouTube automation" posts with near-identical templated text.

**6. Motion graphics and explainers (reference point)**
- Fixed: $30 ([AI hero video for websites](https://www.upwork.com/jobs/~022126438249371805574)), $35 ([Lottie banner](https://www.upwork.com/jobs/~022126476925419265248)), $100 ([5 app videos](https://www.upwork.com/jobs/~022126901246024230790)), $200 ([45–60s explainer](https://www.upwork.com/jobs/~022126127675937250896)), $900 ([projection mapping](https://www.upwork.com/jobs/~022126224078151624582)), $2,000 ([fintech app demo, 2–3 min](https://www.upwork.com/jobs/~022126143238065183601)), $2,500 ([startup launch video](https://www.upwork.com/jobs/~022126322236903075784)). **Median $200.** Hourly: $20–50/hr ([real estate](https://www.upwork.com/jobs/~022127064448021492304)).

**Extra row: product demos, screen recordings and app walkthroughs (overlap with web skills)**
- Fixed: $20 ([farm-like SaaS explainer](https://www.upwork.com/jobs/~022119805282961996889)), $40 ([BetterContact SaaS tutorials, paid test](https://www.upwork.com/jobs/~022125219003503616213)), $200 ([startup demo 60–90s](https://www.upwork.com/jobs/~022127211403526094200)), $600 ([polish existing demo](https://www.upwork.com/jobs/~022125208594729262584)). **Median $120.**
- Hourly: $5–15/hr ([machine demos, 2 editors](https://www.upwork.com/jobs/~022124360912933012147)), $10–27/hr ([AI computer demo](https://www.upwork.com/jobs/~022119091257828538324)), $12–32/hr ([Sim-Script walkthroughs](https://www.upwork.com/jobs/~022120929127721815611)), $15–40/hr ([edtech demo](https://www.upwork.com/jobs/~022120548193234316959)), $24–100/hr ([Sumeru AI demo](https://www.upwork.com/jobs/~022124944944216955550)), $5–20/hr ([iOS App Store recording](https://www.upwork.com/jobs/~022123489428922921967)). No range given for the [Camtasia Excel demo](https://www.upwork.com/jobs/~022127171039374744800).

**Overall:** the "video editing", fixed price, budget ≤ $100 search returned $10, $30, $80, $100, $10, $15, $60, $30, $10, $100. **Median $30; 6 of 10 under $50** ([list example](https://www.upwork.com/jobs/~022127117416565447904)).

### Inferences
- A beginner taking per-video work at $10–$30 for a 7–10 min YouTube edit or a reel is paid well below his $10/hr profile rate once editing time is counted. Example: the UK $10 job asks for keyframed images in 7–10 min videos.
- Better-paid work at $200–$2,500 is motion, demo and launch video, where proposal counts are highest (see Q3).

### Gaps
- Budgets on many hourly jobs were "not provided".
- Final contract prices are not visible.

---

## Q3. Competition: proposals vs job age, compared with website-fix jobs

### Takeaway
Fresh editing jobs collect proposals at a pace similar to website-fix jobs: **about 10–25 proposals in the first 3–9 hours**. A well-funded client can get **49 in under an hour**. Big motion and launch jobs reach **50–167 proposals in 2–3 days**. Cheap entry-level jobs ($10) still draw 20+ proposals.

### Cited Findings
| Job | Budget | Proposals | Age |
|---|---|---|---|
| [Organic-Lock corporate videos ($702k-spend client)](https://www.upwork.com/jobs/~022127205059273880144) | $30–60/hr | **49** | ~0.7 h |
| [TikTok editor, new client](https://www.upwork.com/jobs/~022127202684247145901) | $10–27/hr | 12 | ~0.9 h |
| [Canada YouTube + Reels](https://www.upwork.com/jobs/~022127165863691603349) | $8–15/hr | 7 | ~0.3 h |
| [MacroAds short-form](https://www.upwork.com/jobs/~022127186239199913862) | $8–22/hr | 13 | ~2 h |
| [Faceless doc](https://www.upwork.com/jobs/~022127193032480312725) | $200 | 9 | ~1.5 h |
| [UK $10 shorts](https://www.upwork.com/jobs/~022127161713004256480) | $10 | 10 (4 interviewed) | ~3.6 h |
| [Ethiopia $10 entry-level](https://www.upwork.com/jobs/~022127129471098704765) | $10 | **23** | ~5.7 h |
| [India finance long-form](https://www.upwork.com/jobs/~022127123949621801552) | $15 | 11 | ~6 h |
| [DC restaurant reels](https://www.upwork.com/jobs/~022127122167897008006) | $1,000 | 28 | ~6.2 h |
| [Wedding edit](https://www.upwork.com/jobs/~022127117416565447904) | $60 | 22 | ~6.5 h |
| [US short-form $20](https://www.upwork.com/jobs/~022127089091384114605) | $20 | 19 (hired 1) | ~8.4 h |
| [NL faceless 3/week](https://www.upwork.com/jobs/~022127081871114247322) | hourly | 26 (11 interviewed, hired 1) | ~8.9 h |
| [AI thumbnails $5/hr](https://www.upwork.com/jobs/~022127030457935383957) | $5/hr | 29 | ~12 h |
| [HK subtitles 3×30s](https://www.upwork.com/jobs/~022127005559404778365) | $10 | **40** (hired 1) | ~14 h |
| [Canada AI ad creator](https://www.upwork.com/jobs/~022126984403160669338) | hourly | **56** | ~15 h |
| [Lecture subtitles](https://www.upwork.com/jobs/~022126639129358390141) | $5–10/hr | 46 | ~38 h |
| [UK podcast 3-cam](https://www.upwork.com/jobs/~022126308365568974048) | $200 | 32 | ~60 h |
| [Podcast clips $5 each](https://www.upwork.com/jobs/~022126232513532168310) | $100 | 20 | ~65 h |
| [Interview → vertical clips](https://www.upwork.com/jobs/~022126062134578227136) | hourly | 35 (6 interviewed) | ~76 h |
| [Set4 launch video](https://www.upwork.com/jobs/~022126322236903075784) | $2,500 | **167** | ~59 h |
| [Explainer $200](https://www.upwork.com/jobs/~022126127675937250896) | $200 | 58 (hired) | ~72 h |
| [Fintech demo](https://www.upwork.com/jobs/~022126143238065183601) | $2,000 | 52 | ~71 h |
| [BetterContact SaaS tutorials](https://www.upwork.com/jobs/~022125219003503616213) | $40 test | 16 (0 interviewed) | ~5.5 days |
| [Edtech product demo](https://www.upwork.com/jobs/~022120548193234316959) | $15–40/hr | 72 | ~18 days |

- Connects cost per application, from `get` calls: 5 (BetterContact), 8 (farm $10 reels), 9 (UK $10), 10 (Ethiopia $10), 14 (podcast clips), 15 (interview clips) ([UK job](https://www.upwork.com/jobs/~022127161713004256480), [interview clips](https://www.upwork.com/jobs/~022126062134578227136)).

### Inferences
- Video jobs are **not less crowded** than website fixes. In the first hours they show a similar 10–25 proposals. Cheap beginner-labelled jobs ($10) draw 20–40 proposals, so the "beginner-friendly" tag pulls in a crowd.
- The least crowded niche jobs were specific ones that demand reading a long brief (BetterContact: 16 proposals in 5.5 days, code-word test) or a narrow skill (MTG multicam rough cut: 1 proposal).
- Connects cost up to 15 per application, versus a balance of 97. That means about 6–19 applications per refill, which limits a volume strategy.

### Gaps
- Proposal tiers and unanswered invites were "unavailable" from the tool. There is no direct website-fix sample in this run; the comparison uses the 20–70 figure given in the assignment.

---

## Q4. Client genuineness and outcomes

### Takeaway
Of 78 unique video-related jobs examined, **about 29 come from genuine clients** (meaningful spend, more than ~$100 per job), **about 28 come from brand-new clients** (no spend shown), **about 12 are borderline** (low spend per job) and **about 9 look farm-like**. The farm-like ones cluster in the **$5–$20 beginner jobs**: the clients a newcomer could most easily win are often the least genuine.

### Cited Findings
- **Confirmed review-farm pattern:** the "Video Editor Needed for TikTok and Instagram Reels" client ($10 fixed) shows 42 jobs posted, 46 contracts, **$537 total spent (~$11.7 per contract)**, 100% hire rate and 42 five-star reviews. Its recent contracts each lasted about 1 day and were unrelated to each other: logo, SolidWorks design, Google Ads, image annotation, AI UGC ads, video editor. It hired 1 of 11 applicants within about 7 h ([link](https://www.upwork.com/jobs/~022127106933498105237)).
- **Ethiopia $10 "AI video editor":** 19 jobs posted, 16 contracts, $906.79 total (~$57 per contract), all 5-star. Its history is 1–3 day contracts in unrelated fields (Next.js+Supabase, AR menu, UX design, AI video ads). The text targets beginners: "ideal if you are brand new… looking to earn a great review" ([link](https://www.upwork.com/jobs/~022127129471098704765)).
- Other farm-like clients by spend per job: NGA AI UGC $5 ($2,371 / 149 jobs = $16) ([link](https://www.upwork.com/jobs/~022127108080056030077)); AU Lottie banner $35 ($887 / 97 = $9, client rating 3.38) ([link](https://www.upwork.com/jobs/~022126476925419265248)); Italy DTC AI editor ($266.55 / 36 = $7, the same job posted 3 times at $5–10/hr and $1,500) ([link](https://www.upwork.com/jobs/~022127028893529341357)); Austria tutorials ($4,605 / 182 = $25, rating 3.7) ([link](https://www.upwork.com/jobs/~022122810510372168135)); AUS SaaS explainer $20 ($690 / 30 = $23) ([link](https://www.upwork.com/jobs/~022119805282961996889)); HK subtitles $10 ($10,477 / 221 = $47, 162 reviews, high-volume micro-tasks) ([link](https://www.upwork.com/jobs/~022127005559404778365)).
- **Genuine small client example (UK $10 shorts):** 31 jobs posted, 17 with hires, 55% hire rate, 28 contracts (14 active), 1,045 hours billed, $9,303 spent, rating 4.86. It is a YouTube-automation operator that also hires script writers and voice actors. It sent 6 invites and interviewed 4 within about 3.6 h ([link](https://www.upwork.com/jobs/~022127161713004256480)).
- **Genuine small client (podcast clips $5/clip):** 11 jobs posted, 7 contracts, $832.88 spent. Its history is film work (VFX, colourist, foley for a short film, "TikTok Top 10" editing) plus 2 ongoing "Video Editor for Podcast Clips" contracts started in Oct–Nov ([link](https://www.upwork.com/jobs/~022126232513532168310)).
- Larger genuine clients posting now: Organic-Lock $702k ([link](https://www.upwork.com/jobs/~022127205059273880144)); DC studio $221k ([link](https://www.upwork.com/jobs/~022127122167897008006)); podcast client $148k ([link](https://www.upwork.com/jobs/~022127105237203234760)); police-bodycam channel $69.8k ($388/job) ([link](https://www.upwork.com/jobs/~022125643668560158954)); US ad-caption client $84k ([link](https://www.upwork.com/jobs/~022123585854329315782)).
- **Outcomes (total_hired / invited_to_interview)**, taken when most jobs were under 24 h old, so most show 0/0. Hires seen: farm $10 reels 1/0; US $20 short-form 1/0 ([link](https://www.upwork.com/jobs/~022127089091384114605)); Pakistan $20 AI ad 1/3; NL faceless 1/11; HK $10 subtitles 1/0; US $25 ad subtitles 1/1; Croatia $250 1/5; Explainer $200 1/1; Lottie $35 2/1; hero-video $30 1/1. The **cheapest jobs ($10–$35) fill within hours**.

### Inferences
- Classification rule: genuine means more than ~$100 spent per job or substantial history. Borderline means $30–$100 per job, or very few jobs. Farm-like means $5–$30 per job across dozens or hundreds of jobs, near-100% hire rate, 1-day contracts in unrelated fields, or reposts. The counts above are approximate and use search-level data (spend and job counts) for 72 jobs and full `get` records for 6.
- About a third of jobs come from brand-new clients with no spend history. Many of these pay $5–15/hr.

### Gaps
- Client data on search results is partial: brand-new clients show no `total_spent`. Hire rates come only from the 6 `get` calls.

---

## Q5. What proof clients ask for, and other blockers for a newcomer

### Takeaway
The first message almost always has to include **2–3 links to similar videos the freelancer has edited**, plus a price per video. Some clients add a **paid test** ($40–$50). Upwork's own "preferred qualifications" fields were empty on all 6 jobs checked (no portfolio, JSS or English level required). The proof requirement sits in the job text itself.

### Cited Findings
- BetterContact: "2 to 3 links to videos you edited that are closest to our references, and what exactly you did on each". Screening question: "Link a video you edited that's built on screen recordings of software". Applicants must open the proposal with a code word. There is a **$40 paid test** on a 5–8 min raw clip, a 72-hour first cut, a time-zone question, and an embargo (no portfolio use before launch). Tools: Descript, Premiere or DaVinci ([link](https://www.upwork.com/jobs/~022125219003503616213)).
- Interview clips: "send 2 or 3 talking-head samples you've edited and your price per clip" ([link](https://www.upwork.com/jobs/~022126062134578227136)).
- Reference-style matching: "If you're confident you can edit something similar to this reference" ([link](https://www.upwork.com/jobs/~022127203436808041040)). Other jobs name a "MagnatesMedia style" ([link](https://www.upwork.com/jobs/~022127193032480312725)) or a "LEMMiNO" level ([link](https://www.upwork.com/jobs/~022127099992139035216)).
- Paid trials: Tunisia reels "Paid Trial, Long-Term Work", $50, Final Cut Pro, Tunisian Derja ([link](https://www.upwork.com/jobs/~022127132319292595354)).
- Software named in posts: Premiere Pro (bodycam: "MUST HAVE ADOBE PREMIERE" ([link](https://www.upwork.com/jobs/~022125643668560158954))); After Effects for motion and documentary work; Final Cut Pro; Camtasia ([link](https://www.upwork.com/jobs/~022127171039374744800)); CapCut and Descript allowed on beginner jobs ([link](https://www.upwork.com/jobs/~022127129471098704765)); Kling and Higgsfield on AI ad jobs ([link](https://www.upwork.com/jobs/~022126969500106497178)).
- Language and location locks: German, EU only ([link](https://www.upwork.com/jobs/~022126251434610272134)); Portuguese ([link](https://www.upwork.com/jobs/~022127056831782067354)); Cantonese, Japanese, Hindi; US/UK/NL-based on-camera UGC. Spoken-English jobs: "live voice-over" tutorial creator ([link](https://www.upwork.com/jobs/~022122673446144558121)); a Descript coaching job that runs as a "2-hour live session" ([link](https://www.upwork.com/jobs/~022125644399096902829)).
- Volume and retainers: "2–4 videos/week" ([NL tech](https://www.upwork.com/jobs/~022127080342146525062)); "3 videos per week" ([NL faceless](https://www.upwork.com/jobs/~022127081871114247322)); "8 to 10 long-form videos + 15 Reels per month" for $100 ([India](https://www.upwork.com/jobs/~022127099992139035216)); "20 clips per batch", weekly, 2-day turnaround ([podcast](https://www.upwork.com/jobs/~022126232513532168310)); "$960/month full-time" thumbnails at $5/hr ([link](https://www.upwork.com/jobs/~022127030457935383957)).
- Deadlines: "tonight within the next few hours" ([link](https://www.upwork.com/jobs/~022123585854329315782)); "real 48-hour turnaround" ([link](https://www.upwork.com/jobs/~022127106600129736648)).

### Scam / suspicious patterns observed
- A posting titled "Social media ad video" ($8, South Africa) carries an unrelated description: "HR Interviewer… $8 per 35-min interview… over Google Meet". The title does not match the body ([link](https://www.upwork.com/jobs/~022126978603283316141)).
- The same "AI Video Editor – DTC" job was reposted 3 times in about 2.5 h with different pay structures ($5–10/hr, $1,500, $1,500) by a client with $266 spent over 36 jobs ([link](https://www.upwork.com/jobs/~022127029155249716653)).
- UGC posts offer a "free product" in place of most of the payment ($30 + product) ([link](https://www.upwork.com/jobs/~022127208215760129429)).
- Review-farm clients are listed in Q4.
- No requests to move to Telegram or WhatsApp were seen in the 6 full descriptions read. The other 72 jobs were seen only as snippets.

### Inferences
- With no edited samples, a newcomer cannot answer the standard first-message requirement. He would need 2–3 self-made sample edits matched to a niche before applying, for example a re-edit of a public-domain talking-head clip, or a SaaS screen-recording tutorial of his own web projects.

### Gaps
- Unpaid "free test edit" requests were not observed in the sample. Only paid tests were seen, but most descriptions were truncated snippets.

---

## Q6. Which sub-niche is most realistic for this beginner, and is there overlap with web skills?

### Takeaway
On raw volume and price, **short-form clipping/captioning and simple YouTube edits** have the most beginner-accessible jobs. They pay about **$5–$30 per video or $5–15/hr**, draw 10–40 proposals, and a noticeable share come from farm-like clients. The best fit for his web skills is **product demos, SaaS screen-recording tutorials, app walkthroughs and website hero videos**. These jobs are rarer (about 10 in 3 weeks by title search) but pay $40–$600 fixed or $10–40/hr, and some clients hire for web and video at the same time.

### Cited Findings
- Web/video overlap clients: a NY trial lawyer posted a short-form clip editor job alongside "Redesign a 12-page law firm WordPress site", "build quick prototype sites in Lovable" and "AI-savvy builder" ([link](https://www.upwork.com/jobs/~022126062134578227136)). A web developer who builds sites for local businesses is hiring someone to make **cinematic hero videos for website opening sections** with Kling or Higgsfield at $30, and hired 1 ([link](https://www.upwork.com/jobs/~022126438249371805574)).
- SaaS screen-recording edits need zoom/pan on clicks, captions, blurring of sensitive data and chapters ([BetterContact](https://www.upwork.com/jobs/~022125219003503616213)). Camtasia Excel demo with narration sync and zooms ([link](https://www.upwork.com/jobs/~022127171039374744800)). "Turn our recorded product walkthroughs into polished…" (Sim-Script, $12–32/hr, hired) ([link](https://www.upwork.com/jobs/~022120929127721815611)). "Product demo… for our website and investor presentations", $200, which "need[s] to see examples" ([link](https://www.upwork.com/jobs/~022127211403526094200)). An iOS App Store screen recording at $5–20/hr drew 30 proposals ([link](https://www.upwork.com/jobs/~022123489428922921967)).
- Motion/UI animation for SaaS and websites pays more but is crowded: website animations ([39 proposals](https://www.upwork.com/jobs/~022126140116307126208)), Mornin SaaS UI animation ([39](https://www.upwork.com/jobs/~022126569157656845466)), fintech app demo ([52](https://www.upwork.com/jobs/~022126143238065183601)), launch video ([167](https://www.upwork.com/jobs/~022126322236903075784)).
- AI-video ad jobs (Kling, Higgsfield, AI UGC) are frequent: about 10 in 12 h under "video ads". They match his AI-tool experience but go to crowds and farms: 56 proposals ([Canada](https://www.upwork.com/jobs/~022126984403160669338)), 28 proposals ([Pure Blood](https://www.upwork.com/jobs/~022126969500106497178)), $5 NGA farm ([link](https://www.upwork.com/jobs/~022127108080056030077)).

### Sub-niche summary (one row each)
| # | Sub-niche | Posting frequency (title search) | Fixed budgets / median | Hourly | Proposals vs age | Client mix in sample | Main blockers |
|---|---|---|---|---|---|---|---|
| 1 | Short-form Reels/TikTok/Shorts | 10 per ~6–10 h | $10–$1,000; median $20; 3/5 < $50 | $8–27/hr | 11–28 in 2–8 h | many new + several farms ($10–20 jobs) | samples, CapCut/Premiere/FCP, monthly volume, language (Derja, PT) |
| 2 | YouTube long-form | 10 per ~10 h | $10–$250; median $35; 5/8 < $50 | $5–32/hr | 2–26 in 1–9 h | mix: new + genuine small channels | reference-style matching, 2–4 videos/week, After Effects for documentaries |
| 3 | Ads/UGC editing | 10 per ~12 h ("video ads") | $5–$1,500; median ~$160 (n=4) | $5–10/hr | 20–56 in 7–15 h | many farms and reposts; on-camera UGC needs face + country | AI tools (Kling/Higgsfield), on-camera, US/UK location |
| 4 | Podcast/interview clipping | ~5 jobs in 2.6 days | $100–$250; median $200; $5/clip | $18–35/hr | 20–35 in 2.5–3 days | mostly genuine or new | multicam, 2-day turnaround, 20 clips/batch, samples |
| 5 | Subtitles/captions/thumbnails | subtitles 10 per ~9 days; thumbnails 10 per ~27 h | subtitles median $15; thumbnails $5–$200 | $5–15/hr | 40 in 14 h; 46 in 38 h; 29 in 12 h | high-volume micro-task clients, templated "YouTube automation" posts | Premiere, other languages, Photoshop for thumbnails |
| 6 | Motion graphics (reference) | 10 per ~2.6 days | $30–$2,500; median $200 | $20–50/hr | 24–167 in 1–3 days | mostly genuine | After Effects, Lottie, portfolio |
| + | Product demo / screen recording (web overlap) | 10 per ~22 days | $20–$600; median ~$120 | $5–100/hr | 6–72; 16 in 5.5 days for a demanding brief | mostly genuine; some new | samples of software screen-recording edits, Camtasia/Descript, voice-over (spoken) for some |

### Inferences
- **Most jobs a beginner can realistically take:** rows 1, 2 and 5, at about $10–$30 per video (often under $10/hr in practice). Expect 20+ competitors and many farm or brand-new clients.
- **Best realistic angle:** SaaS and website screen-recording tutorials, product demos and website hero videos. He can show both web and video work, use his own web projects as sample material, and these clients ask for "software screen recording" samples that he can produce himself. Jobs are fewer, but competitors are weaker on the software side. This is an inference, not measured.
- Pure video editing is not easier to break into than website fixes. Competition per job looks similar, prices for beginner tasks are lower, and the first-message proof (2–3 similar edited videos) is something he does not yet have.

### Gaps
- Win rates for 0-review freelancers could not be measured.
- How many jobs are hidden from title search (e.g., "editor" without niche words) is unknown.
- Spoken-English and call requirements could be checked only in the 6 full descriptions.
