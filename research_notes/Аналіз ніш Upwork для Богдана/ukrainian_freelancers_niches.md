# Ukrainian freelancers on Upwork: niches and first contracts (Nov 2026)

> STATUS: THE PRIMARY DATA WAS NOT COLLECTED. On 2026-11-29 every Upwork search call
> (4 attempts: a batch of 3, then one single retry after a pause) returned
> `SENSITIVE_RATE_LIMIT_EXCEEDED` (shared account limit, ~12 requests/min). Following the
> assignment rule (retry once, then stop), no further Upwork calls were made.
> Zero freelancer profiles, rates, earnings or work histories were retrieved.
> Nothing below is live Upwork marketplace data. The only content is (a) what the tool can
> and cannot measure, for a re-run, and (b) three weak web-search results.
> No numbers about Ukrainian freelancers in this file should be quoted in the report as measured.

Upwork calls used: 6 of 30 (2 get_tool_help succeeded, 4 find_freelancers search failed). Web searches used: 3 of 3.

## Which niches do Ukrainian web/automation freelancers cluster in, and which look saturated?

### Takeaway
Not measured: all searches failed on the rate limit. The only related evidence is one 2024 opinion on DOU that Upwork competition in general became very harsh for newcomers.

### Cited Findings
- In DOU's 2024 freelance review, one Ukrainian freelancer (Volodymyr Fedorychak) says competition on Upwork "has become hellish" and that newcomers compete on price with low-cost regions. This is a single opinion from 2024, not 2026 data, and was seen only as a search-result snippet (page not fetched) — [DOU](https://dou.ua/lenta/articles/freelance-and-direct-contracts-2024/)

### Inferences
- None that are supported by data. Saturation per niche cannot be inferred without the search results.

### Gaps
- Per-keyword counts, rate ranges, earnings and title wording for "wordpress", "shopify", "webflow", "squarespace", "wix", "react/front-end", "landing page", "figma to html", "n8n/automation", "telegram bot", "ai chatbot", "web scraping" among Ukraine-based freelancers: not collected (rate limit).
- Note for a re-run: the search action does not return a total match count in its documented output, so "how many Ukrainian freelancers appear" may only be measurable as "at least N" via pagination (limit max 25, offset max 300). This is from the tool documentation, untested.

## What hourly rates do Ukrainian beginners (under 10 jobs) list versus established ones in each niche?

### Takeaway
Not measured.

### Cited Findings
- None.

### Inferences
- None.

### Gaps
- No rate data collected. For a re-run the tool supports exactly the filters needed (per its own help text): `country: "Ukraine"`, `total_jobs_min` / `total_jobs_max`, `earnings_min` / `earnings_max`, `no_earnings`, `rate_min` / `rate_max`, `rising_talent`, `top_rated`, `job_success_min`, `title`, `limit` up to 25, `offset` up to 300. `query` is AND-matched against profile text and should be short; technologies go in `skills` (a name that is not a real Upwork skill is silently downgraded to free text, check `filters_ignored`).
- No sort parameter is documented, so "newest profiles" cannot be requested directly; beginners have to be isolated with `total_jobs_max` / `earnings_max`.

## What exactly were the first 1-5 contracts of recent beginners?

### Takeaway
Not measured: no `get_profile` call was made, so no work histories were read.

### Cited Findings
- Two Ukrainian first-project anecdotes surfaced on DEV.UA, neither from a web developer, both seen only as search snippets: a Senior QA engineer describes her first Upwork project as 15+ retests and about 20 hours of work for $100 — [DEV.UA](https://dev.ua/news/nevdalyi-pershyi-proiekt-na-upwork-testuvalnytsi-z-ukrainy-1747399661); another freelancer took a first fixed-price project for $50 and could not estimate the scope — [DEV.UA](https://dev.ua/news/50-baksiv-1741004728)

### Inferences
- The two anecdotes are consistent with first contracts being small fixed-price jobs ($50-$100) that are easy to under-scope, but two non-web cases prove nothing about the web/automation niches.

### Gaps
- First-contract titles, amounts, dates, fixed vs hourly and client feedback for 8-12 Ukrainian beginners: not collected.
- First contracts of 3-5 established ($10K+) Ukrainian profiles: not collected.
- For a re-run: per the tool help, `get_profile` (by `profile_key` starting with `~`) returns `work_history` with each contract's title, dates, status, amount earned and client review. `get_freelancer_work` returns only portfolio and catalog, not work history, so it is not needed for this question. Whether work history is returned oldest-to-newest and whether it is truncated for long histories is unknown (untested).

## Is there a niche where beginners with a profile similar to the reader's got started noticeably more often?

### Takeaway
Cannot be answered from the data collected (none).

### Cited Findings
- None.

### Inferences
- None.

### Gaps
- Requires the beginner work histories above. No reliable 2025-2026 write-up by a Ukrainian front-end freelancer about a first Upwork contract was found in three web searches (no r/Upwork thread and no DOU article matched).

## What do beginner profiles that succeeded have in common?

### Takeaway
Not measured on real profiles. Web results gave only generic, non-Ukraine-specific advice of low evidential value.

### Cited Findings
- A 2026 beginner guide advises a narrow offer and a small first milestone, and expects several weeks of steady effort before a first contract (generic advice blog, no data behind it) — [snipework.com](https://snipework.com/blog/first-upwork-job-2026)
- Upwork's own beginner guide says to keep all communication on Upwork until a contract is in place, and that fixed-price funds are deposited by the client before work begins — [Upwork](https://www.upwork.com/resources/upwork-for-beginners)
- A DOU events listing advertised a webinar on getting a first Upwork order without reviews in 2026-2027; it is an announcement, not evidence — [DOU](https://dou.ua/calendar/58638/?from=tg)

### Inferences
- None beyond generic advice; common traits of successful Ukrainian beginner profiles (title wording, portfolio, rate) remain unknown.

### Gaps
- Title wording, portfolio presence and rates of successful beginner profiles: not collected.
- Web search snippets conflicted on Upwork's fee (one says 20% on the first $500 per client, another 0-15% variable); neither was verified, do not cite either.

## Suggested re-run plan (when the rate limit is free)
One call at a time, not batches of 3 (the batch of 3 was rejected whole):
1. 12 searches: `{"query": "<keyword>", "country": "Ukraine", "limit": 25}`.
2. 2-3 beginner searches: add `"total_jobs_min": 1, "total_jobs_max": 10, "earnings_max": 3000` and optionally `"rate_max": 20` or `"rising_talent": true`.
3. 8-12 `get_profile` calls on beginners, 3-5 on $10K+ profiles.
