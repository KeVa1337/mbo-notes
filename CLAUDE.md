# Notes for Claude (owner: Bohdan Mudryk, MBO Solutions)

Private notes repo. Nothing here is deployed.

## Upwork
At the start of every session read `docs/upwork-handoff.md` (current status, searches, job filter, open tasks) and keep it updated when something changes.
For Upwork proposals use the `upwork-proposal-writer` skill. The owner's profile facts (stack, real outcome, portfolio links, rate, Connects) are in `docs/upwork-profile.md`. At the start of a session copy it to `~/.claude/upwork-profile.md` so the skill picks it up, and update both when the profile changes.

## Upwork: key rules (read before EVERY outward action: proposal, profile, portfolio, client message)
Full list and history: block «▶ ПОТОЧНІ ПРАВИЛА» in `docs/upwork-handoff.md`. Re-read it before acting; do not rely on memory.
1. Nothing goes out without Bohdan's explicit «так / відправ / подавай» for that exact action: proposals, boosts, profile/portfolio changes, client messages, accepting invites.
2. No boost unless Bohdan asks.
3. Never write «demo», «practice», «concept», «beginner», «haven't worked with X» in covers, profile or portfolio. Silence is not lying; answer honestly only if a client asks directly. Never invent experience, clients or numbers.
4. No link to mbo-solutions.com (or any own site) in covers or portfolio items. Use «You can see my work in my Upwork portfolio.» + portfolio_project_ids. If a link is unavoidable, only via Google Drive.
5. Always show Bohdan the client's hire rate (client_record.hire_rate_percent) and jobs/hires count; new client = «новий, найнятих 0». Skip clients with history and hire rate < 50%.
6. Filter: verified payment; front-end web only (skip AI/automation, Python, backend/PHP/plugins/WooCommerce, SEO, design-only, Wix, Mindbody/Caspio, country/JSS/earnings/call requirements, client farms, self-hire LUMEX/Alina H.). 0–20 proposals; 20–50 only if job ≤2 h and good client; 50+ skip.
7. Cover: short (4–5 lines). (Bohdan 11.12) The FIRST line states the concrete result for the client in the job's own words («Hi! I'll [fix/build X] so [client's outcome]...») — only promises we can really deliver; the «I specialize in [X]» line goes second. Uses words from the job post, price/timeline, ends with «Could you please clarify some details?» + numbered questions. Show the full text before submitting.
8. Fixed-price: show Dispute Assistance terms and ask before submitting.
9. Rates (Bohdan 8.12): hourly bids $25–30/hr; fixed = client's budget, never below. 3–5 strong proposals/day, applied within the job's first hour. No calls in English, written chat only.
10. Portfolio ids for proposals: WordPress 2127204210811662336; other fixes 2126056806560780288; stores/Shopify Ostra 2130412606769250304; landings/apps Strand 2130413103221620736; complex interactive/real estate Linden Row 2130412445085663232. Squarespace items are unpublished drafts, do not attach.
11. (Bohdan 8.12, standing approval) Before EVERY proposal, align profile skills with the job's skills: get_profile, add EVERY skill the job lists that is missing (Bohdan 10.12: «всі скіли перед подачею треба міняти», incl. ones like PHP), swapping out the least relevant (max 20), then set_skills + confirm without asking again, BEFORE submitting; tell Bohdan which skills changed.
12. (Bohdan 10.12) Every cover shown to Bohdan comes with a full Ukrainian translation right under it.
13. (Bohdan 10.12) Exception to rule 2: on the next good job where a top-4 boost costs only 1-3 Connects, include that cheap boost in the proposal preview (to complete Upwork's «Boost a proposal» task, up to 10 Connects back). Show it in the card; still submit only after Bohdan's «так».

## Context
- Owner writes in Ukrainian; reply in Ukrainian.
- Portfolio: https://mbo-solutions.com/portfolio/ (Ukrainian demos under /examples/, English under /examples/en/).
- English on Upwork is AI-assisted; prefer written communication, never promise calls in English.
- Never put contact details or off-platform links in Upwork/Fiverr messages before a contract.

## Skills (owner rule, 2026-11-30)
Use the relevant skill every time instead of improvising (skills live in `.claude/skills/`, sources in `.claude/skills/SOURCES.md`):
- Every Upwork cover letter / proposal / reply to an invite: `upwork-proposal-writer` (reads `~/.claude/upwork-profile.md`; owner's style and honesty rules in that file win).
- Multi-step work (5+ tool calls, research, building cases): `planning-with-files`.
- Any code or CSS change: `ponytail` (smallest change that fully solves the task).
- Unclear plan or a big decision: offer `/grill-me` (it only runs when the owner calls it).
- UI work: `ui-ux-pro-max` before designing, `unslop` before showing a page (no AI look). English text for clients/profile/covers: `humanizer` after translating. Diagrams: `diagram-design`. Trend research: `last30days`. Code review: `ponytail-review`.
- Also use the built-in skills where they fit (deep-research, copywriting/copy-editing, impeccable/ui-ux-pro-max for UI, artifact skills for pages).
