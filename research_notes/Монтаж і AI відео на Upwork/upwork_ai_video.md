# Upwork market for AI VIDEO creation: live data, 30 Nov 2026

Method: I made 20 read-only calls to `find_jobs`: 15 searches plus 5 `get` calls. Every search used `verified_payment_only:true`, `sort:recency`, `limit:10`. Data was pulled on 30 Nov 2026 at about 01:30–01:55 UTC. Proposal counts are snapshots taken at that time. Job age is measured from `published_date`.
Keywords: "ai video", "ai generated video", "runway", "kling", "veo", "heygen", "ai avatar", "ai ugc", "faceless", "ai animation", "ai commercial", "ai video" (fixed, budget ≤150), "image to video", "product animation", "n8n video".
Limits: these are title searches, so they undercount. Jobs titled "AI Video Creator" with Kling named only in the description do not show up under "kling". Many jobs also appear in several searches, so I deduplicated before counting. I only saw the full text of the 5 jobs I opened with `get`. For every other job I saw a ~250-character snippet, so anything not in that snippet (credits, disclosure, likeness) is unknown. Each job URL below has the form https://www.upwork.com/jobs/~02{id}.

---

## 1. How many real AI-video jobs are posted, per sub-niche (frequency, budgets, competition, genuineness, outcomes)

### Takeaway
AI-video demand on Upwork is real and steady. The broad "ai video" title search returned 10 verified-payment jobs in about 7 hours. Two things drag it down: the budget for a single short video is usually $5–$50, and a large share of the cheapest postings come from review-farm-like clients. Mid-budget jobs ($100–$500+) from genuine clients pull 40–90 proposals, and most of them want an existing AI-video reel.

### Cited Findings

**Posting frequency (time between newest and 10th-newest result; title search undercounts):**
| Search | Span for 10 results | Note |
|---|---|---|
| "ai video" | ~7.2 h (30 Nov 01:25 → 29 Nov 18:14 UTC) | includes 3 off-target jobs (human UGC, AI-training POV recording) — [newest](https://www.upwork.com/jobs/~022127212396248308890), [10th](https://www.upwork.com/jobs/~022127104001921787782) |
| "faceless" | ~14.7 h | mostly classic YouTube editing, not AI generation — [e.g.](https://www.upwork.com/jobs/~022126959089304927661) |
| "ai video" fixed ≤$150 | ~17.7 h | [newest](https://www.upwork.com/jobs/~022127212396248308890), [10th](https://www.upwork.com/jobs/~022126945194630640208) |
| "ai animation" | ~1.7 days | [e.g.](https://www.upwork.com/jobs/~022126852603568389549) |
| "ai ugc" | ~2.3 days | 3 of the 10 are an unrelated "creator program manager" role ([e.g.](https://www.upwork.com/jobs/~022126362444368379309)) |
| "ai commercial" | ~3.3 days | [e.g.](https://www.upwork.com/jobs/~022125241387578711803) |
| "ai avatar" | ~5.6 days | [e.g.](https://www.upwork.com/jobs/~022126721819173768597) |
| "product animation" | ~6.3 days | mostly classic 3D (Blender/C4D/KeyShot) — [e.g.](https://www.upwork.com/jobs/~022125109275200183800) |
| "kling" | ~9.9 days | [e.g.](https://www.upwork.com/jobs/~022126969500106497178) |
| "ai generated video" | ~12.0 days | [e.g.](https://www.upwork.com/jobs/~022126994391873564616) |
| "heygen" | ~12.8 days | [e.g.](https://www.upwork.com/jobs/~022125979878114740074) |
| "runway" | ~28.9 days | some results are fashion "runway" — [e.g.](https://www.upwork.com/jobs/~022125850863581279405) |
| "veo" | only 8 results back to 14 Oct | [e.g.](https://www.upwork.com/jobs/~022126047852738123360) |
| "image to video" | only 4 results back to 9 Oct | [e.g.](https://www.upwork.com/jobs/~022125555044641880711) |
| "n8n video" | only 3 results back to 5 Aug | [e.g.](https://www.upwork.com/jobs/~022120739406241490032) |

**Sub-niche table (deduplicated postings from the sample; "farm-like" = dozens to hundreds of jobs at under ~$30 spent per job, $5–$20 budgets, templated text):**

| # | Sub-niche | Fixed budgets seen (sorted) | Median fixed | Hourly ranges seen | Proposals vs age (examples) | Genuine / farm-like / brand-new (my classification) |
|---|---|---|---|---|---|---|
| 1 | AI ad/product/commercial video (Runway, Kling, Veo, Higgsfield, Seedance) incl. "AI-first" editing | 5,5,5,5,5,10,20,30,50,50,50,50,50,80,100,150,200,200,300,400,500,1000,1200,1500 (n=24) | **$50** | $5–10 (full-time), $15–30, $20–50, $25–50 | 20→23 props in <1 h ($50); 28 in ~16.5 h ($300); 28 in ~6.5 h ($1000); 43 in ~4.2 d ($80); 84 in ~5.7 d ($200); 91 in ~12 d ($1500); 73 in ~31 d (hourly) | ~15 genuine / ~7 farm-like / ~8 new or near-zero-spend |
| 2 | AI avatar / talking head (HeyGen etc.) + AI UGC ads | 5,5,10,10,10,10,20,125,200,500 (n=10) | **$10** | $4–7, $5–8, $10–27, $14–31, $15–30, $15–40, $15–50, $25–35 | 20 in ~7.4 h ($5 farm); 33 in ~5 d ($20 farm); 40 in ~1.5 d (hourly); 65 in ~4.3 d (hourly); 38 in ~5.4 d; **2 in ~7 d** (expert full-time editor) | ~9 genuine / ~8 farm-like / ~6 new |
| 3 | Faceless YouTube / AI shorts | 10,10,10,10,15,20,30,30,100,200 (n=10) | **$17.50** | $10–36 (consulting by call) | 5–12 props in ~12 h ($10–15 jobs); 32 in ~17 h (hourly editor); 19 in ~7.6 d ($200 for 100 videos) | ~4 genuine / ~5 farm-like / ~5 new |
| 4 | AI animation / music video / cinematic AI films | 30,100,100,100,750,2150 (n=6) | **$100** | $15–20, $18–35, $20–50 | 40 in ~18.5 h ($15–20/h); 66 in ~24 h; 80 in ~15 h; 21 in ~21 h; 16 in ~2 d | ~8 genuine / ~1 farm-like / ~5 new |
| 5 | Image-to-video, e-commerce product motion, visuals for websites | 5,5,100,120,125,500 (n=6) | **$110** | $12–15, $15–45, $20–40, $25–45 | 9 in ~1.7 h ($12–15/h); 17 in ~3.2 d ($120); 27 in ~16 h (flooring site); 31 in ~4.6 d; 35 in ~3.5 h (3D studio); 43 ($125 team role); 77 (Amazon/Shopify 3D) | ~8 genuine / ~2 farm-like / ~3 new |
| 6 | n8n/Make video automation (reference) | 50/week ($200/month), 1500 (Aug, stale) | n/a | unstated | 22 (n8n slideshow), 49 (n8n TikTok), 46 (Aug pipeline) | 1 genuine / 0 / 2 new or near-zero |

Sources for the table rows (selection):
- Sub-niche 1: [$50 cheetah character](https://www.upwork.com/jobs/~022127212396248308890), [$1000 restaurant reels](https://www.upwork.com/jobs/~022127122167897008006), [$1200 AI editor](https://www.upwork.com/jobs/~022127109862433903485), [$500 GenAI commercial](https://www.upwork.com/jobs/~022125800436753899754), [$200 Austin reel](https://www.upwork.com/jobs/~022123839821469152239), [$50 Runway ad](https://www.upwork.com/jobs/~022125531786701912711), [$1500 Runway polish](https://www.upwork.com/jobs/~022122815347749405737), [$300 Pure Blood](https://www.upwork.com/jobs/~022126969500106497178), [$80 NYC app](https://www.upwork.com/jobs/~022125699808384669656), [$50 automotive ×3](https://www.upwork.com/jobs/~022126141510397129296), [$150 sports car](https://www.upwork.com/jobs/~022125694547845849322), [$5–10/h ecom ads](https://www.upwork.com/jobs/~022125501931515597566), [$50 DTC beverage](https://www.upwork.com/jobs/~022125241387578711803), [$400 AE+AI](https://www.upwork.com/jobs/~022125214116381153835), [$200 watch](https://www.upwork.com/jobs/~022125171342683545813), [food brand](https://www.upwork.com/jobs/~022125156904187157035), [$20 Meta ad](https://www.upwork.com/jobs/~022127095026765737928), [$5 google flow](https://www.upwork.com/jobs/~022126945194630640208), [$100 Dubai](https://www.upwork.com/jobs/~022126966423184945096), [Leucadia $20–50/h](https://www.upwork.com/jobs/~022115925781189260606), [Studio Caviar $25–50/h](https://www.upwork.com/jobs/~022120680184763046851)
- Sub-niche 2: [HeyGen $125](https://www.upwork.com/jobs/~022125979878114740074), [HeyGen social $10–27/h](https://www.upwork.com/jobs/~022125265115685986517), [Silver Bay recruiting $25–35/h](https://www.upwork.com/jobs/~022124332645574648021), [realtor digital twin $14–31/h](https://www.upwork.com/jobs/~022122779707732679326), [e-learning avatar $15–50/h](https://www.upwork.com/jobs/~022125658905747403949), [UAE explainer $200](https://www.upwork.com/jobs/~022125887779067025368), [Idolfluence $15–40/h](https://www.upwork.com/jobs/~022126690626650960464), [avatar TikTok Shop $15–30/h](https://www.upwork.com/jobs/~022126721819173768597), [daily avatar $500](https://www.upwork.com/jobs/~022110386915494185420), [Ambrose editor](https://www.upwork.com/jobs/~022124706749641269461), [$5 NGA AI UGC](https://www.upwork.com/jobs/~022127108080056030077), [$10 air freshener](https://www.upwork.com/jobs/~022122648625568773103), [$20 UK avatar UGC](https://www.upwork.com/jobs/~022125571159652356862), [$10 Higgsfield UGC](https://www.upwork.com/jobs/~022126605375441217414), [$5 AUS UGC](https://www.upwork.com/jobs/~022124366921893698206), [$10 Oman UGC](https://www.upwork.com/jobs/~022126388943003778477)
- Sub-niche 3: [$10 script→faceless](https://www.upwork.com/jobs/~022122663337661586078), [$200 for 100 dachshund videos](https://www.upwork.com/jobs/~022124461744134924424), [$20 stick figure](https://www.upwork.com/jobs/~022127180909212807112), [$10 Pakistan](https://www.upwork.com/jobs/~022127039582960549293), [$10 US clone](https://www.upwork.com/jobs/~022127031072466817917), [$15 AI news](https://www.upwork.com/jobs/~022126985226611596442), [$100 documentary](https://www.upwork.com/jobs/~022127024755997285600), [$30 fitness](https://www.upwork.com/jobs/~022127160430196052861), [geography editor](https://www.upwork.com/jobs/~022126959089304927661), [$30 French no-AI](https://www.upwork.com/jobs/~022124270327101938334)
- Sub-niche 4: [$2150 AI film director](https://www.upwork.com/jobs/~022125646553374053118), [$750 micro-drama](https://www.upwork.com/jobs/~022122810452680340463), [$100 Nepali](https://www.upwork.com/jobs/~022124381740648561674), [$100 nursery](https://www.upwork.com/jobs/~022126773994951288710), [$100 toddler](https://www.upwork.com/jobs/~022126401408825347477), [$30 aviation](https://www.upwork.com/jobs/~022126440607103210365), [drama series $20–50/h](https://www.upwork.com/jobs/~022126994391873564616), [Seedance animator $15–20/h](https://www.upwork.com/jobs/~022126939521120415688), [feature film $18–35/h](https://www.upwork.com/jobs/~022125281648943157659), [Pixar-like ads](https://www.upwork.com/jobs/~022126852603568389549), [2D reels](https://www.upwork.com/jobs/~022126477226183438280)
- Sub-niche 5: [$120 animate 10 pics](https://www.upwork.com/jobs/~022126047852738123360), [$125 Medevice](https://www.upwork.com/jobs/~022118974522606284548), [$5 product image+video](https://www.upwork.com/jobs/~022125151817696389256), [$5 3D product ad](https://www.upwork.com/jobs/~022124897566110302899), [$100 bottle](https://www.upwork.com/jobs/~022124872786373697991), [$12–15/h clothing](https://www.upwork.com/jobs/~022127193556523498872), [flooring site](https://www.upwork.com/jobs/~022126978316599306118), [SAB TECH](https://www.upwork.com/jobs/~022125555044641880711), [3D studio hero animations](https://www.upwork.com/jobs/~022125810693086656539), [Amazon/Shopify 3D](https://www.upwork.com/jobs/~022125109275200183800), [jewelry](https://www.upwork.com/jobs/~022127104001921787782)
- Sub-niche 6: [n8n slideshow $50/wk](https://www.upwork.com/jobs/~022120739406241490032), [n8n TikTok](https://www.upwork.com/jobs/~022119744370088441812), [Aug pipeline $1500](https://www.upwork.com/jobs/~022084831969126620796)

**Per-video prices (where stated or derivable):**
- $200 for 100 videos of 60–90 s each, so $2 per video — [Source](https://www.upwork.com/jobs/~022124461744134924424)
- $50 for 3 automotive commercials of 30–60 s, about $17 each — [Source](https://www.upwork.com/jobs/~022126141510397129296)
- $100 for 3 renovation videos of 50–60 s plus 6 stills, about $33 each — [Source](https://www.upwork.com/jobs/~022126966423184945096)
- $120 to animate about 10 images, about $12 per clip — [Source](https://www.upwork.com/jobs/~022126047852738123360)
- The NYC app pays $50–80 for a paid test of one 15–30 s ad plus 3 hook variations, then buys packs of 5–10 concepts a month. Bids recorded on the job: min $50, avg $81.23, max $150; the basis (hourly or total) is unspecified — [Source](https://www.upwork.com/jobs/~022125699808384669656)
- The cheetah-character job asks for a bid per 30-second video. Bids recorded: min $25, avg $64.16, max $100; basis unspecified — [Source](https://www.upwork.com/jobs/~022127212396248308890)
- Farm-like single-video jobs pay $5–$10 each — [Source](https://www.upwork.com/jobs/~022123821776580401822), [Source](https://www.upwork.com/jobs/~022122648625568773103)

**Who pays for tool credits:**
- The one genuine client whose full text I read says "You cover generation credits, or say how you price them." — [Source](https://www.upwork.com/jobs/~022125699808384669656)
- The other opened jobs say nothing about credits, which in practice leaves them with the freelancer — [Source](https://www.upwork.com/jobs/~022126047852738123360), [Source](https://www.upwork.com/jobs/~022126966423184945096), [Source](https://www.upwork.com/jobs/~022127212396248308890)
- None of the 5 fully read jobs said the client provides tool access.

**Outcomes (total_hired / invited_to_interview):**
- Farm-like $5–$10 jobs often already showed hired=1 with 0–1 interview, for example 4 separate postings from one Canadian client (113 jobs, $1,094 spent) — [Source](https://www.upwork.com/jobs/~022123821776580401822), [Source](https://www.upwork.com/jobs/~022123386685470241775), [Source](https://www.upwork.com/jobs/~022126339116754727504), [Source](https://www.upwork.com/jobs/~022122663337661586078)
- Genuine mid-budget jobs interview many people. DTC beverage: 28 invites, 18 interviews, 4 hired — [Source](https://www.upwork.com/jobs/~022125241387578711803). Idolfluence: 20 invites, 19 interviews, 0 hired — [Source](https://www.upwork.com/jobs/~022126690626650960464). $500 commercial: 9 interviews, 0 hired — [Source](https://www.upwork.com/jobs/~022125800436753899754). Ecom ads at $5–10/h full time: 3 hired — [Source](https://www.upwork.com/jobs/~022125501931515597566)

**Connects cost (from `get`):** 9–15 Connects per job (9, 11, 11, 14, 15). Account balance was 97 Connects — [Source](https://www.upwork.com/jobs/~022127212396248308890), [Source](https://www.upwork.com/jobs/~022126978316599306118)

### Inferences
- Taking the "ai video" title alone, roughly 30 verified-payment jobs a day touch AI video. After removing farm-like clients, editing-only jobs and off-target matches, maybe a third to a half are genuine AI-generation work. This is an estimate from 10-result windows, not a full count.
- Sub-niches 1 (ads/commercials) and 4 (animation/cinematic) carry most of the genuine money. Sub-niche 2 (AI UGC) has the most postings but the worst economics: median $10 and heavy farm presence.
- Tool credits are a real cost at $5–$50 per video. A freelancer who pays generation credits out of a $10–$50 fee can lose money on retries.

### Gaps
- I could not get a true total job count per sub-niche; the tool has no count field and title search undercounts.
- Tool subscription and credit prices (Higgsfield, Kling, Veo, Runway) were not measured. This was Upwork-only research.
- Bid amounts have no stated basis, so per-video market rates come from budgets, not from bids.
- Hiring outcomes for jobs posted in the last few hours are not final.

---

## 2. Which sub-niche is most realistic for this beginner (0 reviews, $10/hr, written English only), at what price, with what tool costs?

### Takeaway
The best fit is sub-niche 5: simple image-to-video and product or website motion work. Examples are animating supplied images, or short product clips for e-commerce and website heroes. Jobs here often state no portfolio or JSS requirement, budgets are around $100–$125, and the work overlaps with his web skills. The second option is entry-level parts of sub-niche 1 from genuine clients, but most of those want a reel of AI ads and shareable ad metrics. AI UGC/avatar work (sub-niche 2) is the easiest to enter and the worst to stay in, because of $5–$10 farm jobs and ethics problems.

### Cited Findings
- "Animate ~10 static images with Veo 3.1/Sora/Seedance under a song", $120 fixed, entry level. It sets no preferred qualifications: any English, no portfolio, JSS 0. Connects: 11. It had 17 proposals and 3 interviews at ~3.2 days. The client is genuine but small: 62 jobs, 34 contracts, $2,652.50 spent, 4.86 rating, 47% hire rate — [Source](https://www.upwork.com/jobs/~022126047852738123360)
- The same client has a second similar open job: 10 pics, 8–11 s each — [Source](https://www.upwork.com/jobs/~022123797513238412298)
- AI 3D animated videos for a flooring e-commerce website. Hourly, budget not stated, no qualification requirements, 15 Connects. Brand-new client (2 jobs, $0 spent); 27 proposals at ~16 h; recorded bids $5–$80, avg $28.80, basis unspecified — [Source](https://www.upwork.com/jobs/~022126978316599306118)
- A UK video studio with $768,841 spent across 533 jobs posted "AI Video Animator: Bring Images to Life" as an ongoing team role at $125 fixed, 2 hires. It had 43 proposals and 5 interviews — [Source](https://www.upwork.com/jobs/~022118974522606284548)
- Genuine clothing brand, $12–15/h, 3–5 high-end AI lifestyle/product images per week plus video. It already had 1 hire and 9 proposals at ~1.7 h — [Source](https://www.upwork.com/jobs/~022127193556523498872)
- A junior AI video producer role (Google Veo) at $3–5/h says beginners are welcome. 21 proposals, 12 interviews; client spent $28,108 — [Source](https://www.upwork.com/jobs/~022113525107666691179)
- "Ai video content" (a cheetah character for life-insurance lead videos) has a $50 fixed budget and asks for a bid per 30 s video. No qualification requirements; 9 Connects. The client has 320 jobs and $10,477 spent (about $33 per job), a 40% hire rate and a 4.87 rating. Its recent contracts include GoHighLevel website design, a GHL funnel and WooCommerce sync, so this client also buys web work. It had 20 proposals by ~0.5 h and 23 shortly after — [Source](https://www.upwork.com/jobs/~022127212396248308890)
- Small AI ad jobs with low requirements: a $20 urgent Meta ad had 10 proposals, 3 interviews, 1 hired — [Source](https://www.upwork.com/jobs/~022127095026765737928). A $50 Runway 30–35 s vertical ad from a reference video had 10 proposals and 3 interviews; client spent $567 — [Source](https://www.upwork.com/jobs/~022125531786701912711)

### Inferences
- A realistic first price is $10–$40 per short clip or $50–$120 per small package. Below that, tool credits (paid by the freelancer by default) can eat the fee.
- He already has Higgsfield access, which several ad jobs list ([Source](https://www.upwork.com/jobs/~022120680184763046851), [Source](https://www.upwork.com/jobs/~022126605375441217414)). That lowers his marginal tool cost compared with buying a new subscription, but each generation still uses credits.
- His AI frame sequence for a website 3D walkaround is the closest thing he has to a relevant sample. It fits image-to-video and website-motion jobs better than UGC ads or cinematic films.
- Without a reel he should expect to lose most mid-budget jobs. The lowest-friction path is to make 3–5 short sample clips (product motion, image animation, a website hero loop) before applying.

### Gaps
- I could not check whether jobs without a stated portfolio requirement actually hire freelancers with 0 reviews; Upwork does not expose the hired freelancer's profile.
- I could not measure tool cost per finished clip.

---

## 3. How does competition compare with website-fix jobs (20–70 proposals in hours) and AI automation jobs (26–483 proposals)?

### Takeaway
Competition for small AI-video jobs is similar to website-fix jobs: about 20–28 proposals within 1–7 hours on cheap fixed jobs. Genuine mid-budget AI-video jobs reach 40–90 proposals within 1–5 days. That is below the top of the automation range (483), but still crowded. Low-proposal pockets do exist: long-form or expert editor roles (2 proposals in ~7 days), niche HeyGen help jobs (9), and some faceless jobs (4–12).

### Cited Findings
- Fast fill on cheap jobs: $50 "Ai video content" had 20 proposals at ~0.5 h, then 23 — [Source](https://www.upwork.com/jobs/~022127212396248308890). $10 AI editor had 23 at ~6 h — [Source](https://www.upwork.com/jobs/~022127129471098704765). $5 AI UGC had 20 at ~7.4 h — [Source](https://www.upwork.com/jobs/~022127108080056030077). $1000 restaurant reels had 28 at ~6.5 h — [Source](https://www.upwork.com/jobs/~022127122167897008006)
- Mid-budget and cinematic jobs: AI drama series at $20–50/h had 80 at ~15 h — [Source](https://www.upwork.com/jobs/~022126994391873564616). Pixar-style ad specialist had 66 at ~24 h — [Source](https://www.upwork.com/jobs/~022126852603568389549). $200 watch commercial had 84 at ~5.7 d — [Source](https://www.upwork.com/jobs/~022125171342683545813). $1500 Runway polish had 91 at ~12 d — [Source](https://www.upwork.com/jobs/~022122815347749405737). Realistic AI videos (full-time) had 59 at ~3.2 d — [Source](https://www.upwork.com/jobs/~022126055886260325781). $500 commercial had 54 at ~4 d — [Source](https://www.upwork.com/jobs/~022125800436753899754)
- AI video engineering (a generative video pipeline developer job): 90 proposals at ~10 d — [Source](https://www.upwork.com/jobs/~022123514669838654110)
- Low-competition examples: AI-avatar YouTube editor from a client with $173,117 spent had 2 proposals at ~7 d — [Source](https://www.upwork.com/jobs/~022124706749641269461). $20 stick-figure faceless had 4 — [Source](https://www.upwork.com/jobs/~022127180909212807112). HeyGen lip-sync help had 9 — [Source](https://www.upwork.com/jobs/~022122821506474931183). $400 AI + After Effects had 6 — [Source](https://www.upwork.com/jobs/~022125214116381153835)
- n8n video automation (reference): 22, 46 and 49 proposals — [Source](https://www.upwork.com/jobs/~022120739406241490032), [Source](https://www.upwork.com/jobs/~022084831969126620796), [Source](https://www.upwork.com/jobs/~022119744370088441812)

### Inferences
- AI video is not a quiet corner. Cheap jobs fill as fast as website fixes, and the better-paid ones look like mid-tier automation jobs.
- Low-proposal jobs tend to be expert, long-form, full-time editing roles, or jobs that need spoken language or calls. Those are exactly what this freelancer cannot easily take.

### Gaps
- I have only one snapshot per job, so these are not full proposal-velocity curves.
- I could not see how many proposals were "viewed" by the client or whether invited freelancers dominate (`proposals_tier_unavailable`).

---

## 4. What proof do clients ask for?

### Takeaway
Most genuine clients ask for links to AI videos the freelancer personally made, often in a specific tool (HeyGen, Runway, Kling/Seedance). Ad-focused clients also want performance data (CTR, CPI/CPA, Meta Ad Library links), fluent English, and a JSS of 90 or more. Several small jobs set no formal requirement but still ask for 2–3 portfolio links in the proposal.

### Cited Findings
- NYC app ($80). Preferred qualifications: English "Fluent", has_portfolio=true, min JSS 90. Screening questions ask for 3 AI video ad links with the tool used and what the applicant personally did, app/SaaS results (CTR, CPI/CPA, spend, views), pricing for packs of 5 and 10, overlap with US Eastern hours (9am–1pm ET preferred), and how they keep characters consistent and UI accurate. Requirements also include full commercial rights and no AI artifacts in hands, faces or text — [Source](https://www.upwork.com/jobs/~022125699808384669656)
- "MUST SEND 5 SAMPLES of HeyGen videos you produced yourself" ($125 for a 9–10 minute presenter video) — [Source](https://www.upwork.com/jobs/~022125979878114740074)
- "If you don't have direct, hands-on experience creating AI avatar videos with tools like Seedance, Kling, Veo 3 and Nano Banana, please don't apply" — [Source](https://www.upwork.com/jobs/~022110386915494185420)
- Runway feature film: wants someone "very experienced with Runway" who "has completed at least one or two short films" — [Source](https://www.upwork.com/jobs/~022125281648943157659)
- Dubai renovation ($100): no formal requirements, but the proposal must include 2–3 relevant portfolio links (real estate, before/after, or photorealistic AI video) — [Source](https://www.upwork.com/jobs/~022126966423184945096)
- Flooring site: "share your portfolio and pricing offers" — [Source](https://www.upwork.com/jobs/~022126978316599306118). $5 AI video generation: "apply with some samples" — [Source](https://www.upwork.com/jobs/~022126945194630640208)
- Paid or cheap tests: NYC app paid test at $50–80 — [Source](https://www.upwork.com/jobs/~022125699808384669656). "Short paid test project" at $10 — [Source](https://www.upwork.com/jobs/~022126605375441217414). "Small test project" at $5 — [Source](https://www.upwork.com/jobs/~022126339116754727504)
- Calls or spoken language as blockers: training via video call — [Source](https://www.upwork.com/jobs/~022121845771550690353). Faceless consulting via video calls — [Source](https://www.upwork.com/jobs/~022127155891738178128). Spoken Spanish and a video call mandatory — [Source](https://www.upwork.com/jobs/~022123456033354684046)
- Jobs where "reference style" means copying an existing channel's look: [Zyka-style](https://www.upwork.com/jobs/~022127180909212807112), [urban stories](https://www.upwork.com/jobs/~022127026070637782918), [Ambrose discovery](https://www.upwork.com/jobs/~022124706749641269461), [lorelooor 2D](https://www.upwork.com/jobs/~022126477226183438280)

### Inferences
- With zero AI-video work to show, he should not apply to ad-performance jobs (which need CTR/CPI proof) or tool-specific "expert" jobs (which need 5 HeyGen samples). A self-made sample reel is a precondition.
- The US Eastern overlap of 9am–1pm ET is 16:00–20:00 in Lviv, which works for written-only communication.

### Gaps
- I saw full screening questions only for the 5 jobs I opened.

---

## 5. Is there overlap with his web skills?

### Takeaway
Yes, mainly in sub-niche 5 and some of sub-niche 1. Relevant jobs include AI or 3D video for e-commerce websites, website hero animations, product listing animations, app-UI ads where screens must stay readable, and SaaS UI motion. One AI-video client also buys website, funnel and WooCommerce work, so there is cross-sell potential.

### Cited Findings
- "AI 3D animated videos (approx. 2–3 minutes each) for our flooring e-commerce website" — [Source](https://www.upwork.com/jobs/~022126978316599306118)
- A 3D studio role covering "launch films, website hero animations, product detail shots", $15–45/h, 55 proposals; the client has 175 jobs and $8,388 spent — [Source](https://www.upwork.com/jobs/~022125810693086656539)
- Jewelry brand: enhance photos and videos "giving our website a more l[uxurious]..." look with AI and 3D, hourly, 18 proposals, 30 invites, 10 interviews — [Source](https://www.upwork.com/jobs/~022127104001921787782)
- Product listing images and animations for Amazon and Shopify, $25–45/h, 77 proposals — [Source](https://www.upwork.com/jobs/~022125109275200183800)
- App UA ads where "Our app screens must stay clean and readable" and "App UI shown correctly" is an acceptance criterion — [Source](https://www.upwork.com/jobs/~022125699808384669656)
- Motion graphics and UI animation for a SaaS product launch video (After Effects), 39 proposals, 7 interviews — [Source](https://www.upwork.com/jobs/~022126569157656845466)
- The cheetah AI-video client's recent contracts include "GHL website design", "GHL Funnel" and "WooCommerce sync & website updates" — [Source](https://www.upwork.com/jobs/~022127212396248308890)
- 100 images turned into 5-second loopable videos, "with AI or without" (October, 44 proposals, 2 hired). This is a web-loop-style deliverable — [Source](https://www.upwork.com/jobs/~022108609115690892400)

### Inferences
- The cleanest positioning is "AI motion for websites and stores": hero loops, product image-to-video, animated sections. He can deliver the video and also embed and optimize it on the site, which pure video freelancers usually cannot. This framing also keeps his existing website-fix profile coherent.
- Pure 3D product animation jobs (Blender, C4D, KeyShot) are a different skill set and not a realistic target.

### Gaps
- I did not search "hero video" or "website animation" directly, to stay within the call budget, so web-overlap demand is probably undercounted.

---

## 6. Client genuineness and legal/ethical risk patterns

### Takeaway
Farm-like clients are common at the cheap end: about 16 postings from about 14 accounts in a deduplicated sample of roughly 90 AI-video-relevant postings. They cluster in AI UGC, faceless and $5 "test" jobs, and one account posted 4 times. The most common ethical risk is AI UGC ads with photorealistic "fictional human presenters" or "AI influencers" styled as real customer testimonials. None of the snippets I saw mentioned disclosure. Likeness cloning in the sample was of the clients themselves. One job pushes reuse of third-party YouTube footage presented as authentic work.

### Cited Findings
**Farm-like examples (jobs posted / total spent / ≈ per job):**
- Canada: 113 / $1,094 / $9.7, with 4 postings at $5–$10, each already hired — [Source](https://www.upwork.com/jobs/~022123821776580401822)
- US: 886 / $11,520 / $13, 805 reviews, $10 AI UGC — [Source](https://www.upwork.com/jobs/~022122648625568773103)
- NGA: 149 / $2,371 / $16, $5 AI UGC — [Source](https://www.upwork.com/jobs/~022127108080056030077)
- US: 209 / $4,034 / $19, $15 for an 8–10 minute faceless video — [Source](https://www.upwork.com/jobs/~022126985226611596442)
- US: 105 / $2,772 / $26, $5 — [Source](https://www.upwork.com/jobs/~022125151817696389256)
- US: 176 / $2,184 / $12, $5 3D ad — [Source](https://www.upwork.com/jobs/~022124897566110302899)
- Canada: 260 / $3,730 / $14, $30 aviation — [Source](https://www.upwork.com/jobs/~022126440607103210365)
- US: 275 / $715 / $2.6, $125 HeyGen with a "first word must be LANTERN" filter — [Source](https://www.upwork.com/jobs/~022125979878114740074)
- AUS: 30 / $690 / $23 — [Source](https://www.upwork.com/jobs/~022124366921893698206)
- UK: 17 / $155 / $9 — [Source](https://www.upwork.com/jobs/~022125571159652356862)
- USA: 16 / $265 / $17 — [Source](https://www.upwork.com/jobs/~022126605375441217414)
- Nigeria: 33 / $256 / $7.8 — [Source](https://www.upwork.com/jobs/~022125694547845849322)
- ISR: 124 / $919 / $7.4 — [Source](https://www.upwork.com/jobs/~022127024755997285600)
- **Templated or cloned texts:**
  - The NYC-app job text was posted both by a genuine client ($93,679 spent, $80) and by a separate account (11 jobs, $65 spent, $5) — [Source](https://www.upwork.com/jobs/~022125699808384669656), [Source](https://www.upwork.com/jobs/~022126072431645581298)
  - "Faceless Video Creator Needed for Health & Fitness Channel (50+ Audience)" was posted by two different accounts at $10 each — [Source](https://www.upwork.com/jobs/~022127039582960549293), [Source](https://www.upwork.com/jobs/~022127031072466817917)
- **Genuine examples with high spend:**
  - US $894,793 (57 jobs) — [Source](https://www.upwork.com/jobs/~022126852603568389549)
  - UK studio $768,841 (533 jobs) — [Source](https://www.upwork.com/jobs/~022118974522606284548)
  - US $613,109 (115 jobs) — [Source](https://www.upwork.com/jobs/~022122815347749405737)
  - US $417,776 (26 jobs) — [Source](https://www.upwork.com/jobs/~022115925781189260606)
  - US $333,315 (98 jobs) — [Source](https://www.upwork.com/jobs/~022125501931515597566)
  - US $268,503 (107 jobs) — [Source](https://www.upwork.com/jobs/~022125241387578711803)
- **Brand-new or near-zero-spend clients:** about 25 postings. Examples: AUS with 5 jobs and $140 spent posting $500 commercials — [Source](https://www.upwork.com/jobs/~022125800436753899754). A supplement brand with $5 spent — [Source](https://www.upwork.com/jobs/~022126969500106497178)
- **AI UGC with synthetic people styled as real users:** "fictional human presenters, natural-sounding voiceovers" — [Source](https://www.upwork.com/jobs/~022122648625568773103). "Talking-head stories... street-interview style" — [Source](https://www.upwork.com/jobs/~022125699808384669656). "AI influencers to create and distribute promotional content" for faceless affiliate channels — [Source](https://www.upwork.com/jobs/~022126690626650960464). "Ultra-realistic AI-generated human avatars and virtual influencers for faceless TikTok Shop affiliate marketing" — [Source](https://www.upwork.com/jobs/~022126721819173768597). "Realistic AI avatars and influencer videos" — [Source](https://www.upwork.com/jobs/~022125571159652356862). I count about 12 postings in this pattern, and no snippet mentioned disclosure.
- **Likeness and voice cloning** in the sample was of the client themselves (consent implied): realtor digital twin — [Source](https://www.upwork.com/jobs/~022122779707732679326); founder avatar plus voice clone — [Source](https://www.upwork.com/jobs/~022125658905747403949); "a realistic AI avatar of myself" — [Source](https://www.upwork.com/jobs/~022122615717996783813); lip-sync bubble of the client — [Source](https://www.upwork.com/jobs/~022122821506474931183). I saw no visible request to clone a third party.
- **Copyright / misleading:** the Dubai job tells the freelancer to find "authentic 'before' footage on YouTube" of named towers, or AI-generate clips that "feel completely realistic", for "authentic luxury... transformations" — [Source](https://www.upwork.com/jobs/~022126966423184945096)
- **Adult content:** none seen in the sample snippets.

### Inferences
- The cheap, fast-hiring AI UGC jobs look like review-farm or work-sample harvesting. One account posted 4 near-identical $5 jobs, each hired immediately, and cloned texts appear across accounts. A beginner might use one for a first review, but should expect $5–$10 pay and no follow-on work.
- Making AI "customer" testimonials without disclosure could break platform ad policies and consumer-protection rules. This is a reason to steer toward product, website and brand motion instead of AI UGC "people".

### Gaps
- Full descriptions were read for only 5 jobs, so disclosure terms, rights clauses and third-party likeness requests in the other jobs are unknown.
- The farm classification is a heuristic (spend per job, review count, budget, templated text), not a verified fact.
