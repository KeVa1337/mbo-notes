# Upwork: where we are (handoff for the next session)

> **At the PC:** see `docs/pc-todo.md` (skills install + open decisions), saved 2026-11-25.

Updated: Nov 12, 2026. Read together with `docs/upwork-profile.md` (profile facts, rules verified against the Help Center, proposals log).

## ▶ ПОТОЧНІ ПРАВИЛА
- **(11.12 22:30, Богдан) ФОРМАТ КАВЕРА: перший рядок = конкретний результат для клієнта його ж словами з вакансії** («Hi! I'll [fix/build X] so [що отримає клієнт]...»), лише чесні обіцянки; «I specialize in [X]» — другим рядком. Старий початок «Your job is a great fit for my skills» більше не використовувати (клієнт бачить лише 1–2 рядки в списку). Перший кавер у цьому форматі: Shopify music $500 (11.12 22:28).
- (8.12, Богдан) У кожній картці вакансії і в Telegram завжди показувати hire rate клієнта (client_record.hire_rate_percent) і скільки вакансій/наймів; для нового клієнта писати «новий, найнятих 0».
- (8.12 Богдан «міняй ставку») СТАВКИ: погодинні заявки $25–30/год (не $20); фіксовані = бюджет клієнта, не нижче. Перше речення кавера — про задачу клієнта. 3–5 сильних заявок/день у першу годину вакансії.
- (8.12 Богдан, постійний дозвіл) Перед КОЖНОЮ подачею підганяти скіли профілю під скіли вакансії (set_skills, макс. 20, замінювати найменш доречні) без окремого питання; казати Богдану, що змінено.
- **(8.12 13:16, Самарина, голосові) ЛІНК НА ВЛАСНИЙ САЙТ У КАВЕРАХ ЗНОВУ ЗАБОРОНЕНО** (і /examples/en/, і окремі демо): Uma (AI Upwork) може сприйняти невідомий сайт з посиланнями на інші сайти/профіль Upwork як виведення клієнта з платформи. Замість цього: «You can see my work in my Upwork portfolio.» + portfolio_project_ids у заявці. Якщо дуже треба дати лінк — лише через Google Drive (документ із посиланням). Скасовує запис від 8.12 00:50 нижче.
- (8.12 Самарина) Клієнти з hire rate <40% = викинуті Connects; наш поріг ≥50% лишається, перевіряти ЗАВЖДИ через find_jobs get (client_record.hire_rate_percent).
- (8.12 Самарина) Обсяг: мінімум 5 заявок на день (28 за 7 днів — мало). Потрібно докупити Connects (зараз 22).
- (8.12 Самарина) Перед кожною заявкою підлаштовувати скіли профілю під вакансію (зміна профілю — лише після «так» Богдана); відеовізитку треба пофіксити.
- (8.12 Самарина) Додати в Google Doc для неї кавер-листи 5 поданих вакансій.
- (7.12) ЕТАЛОН КАВЕРА — docs/samarina-covers/README.md (2 реальні приклади Самариної + формула + адаптація під веб). Усі кавери (і автоподача) — за цією формулою: хук → «I specialize in [слова вакансії]» + портфоліо → інструменти одним реченням → ОДНЕ питання-CTA. Без «Could you please clarify some details?» зі списком, якщо питання одне.
- **(7.12 ~12:30, Богдан «давай») ЛІНК mbo-solutions.com/examples/en/ У КАВЕРАХ ЗАБОРОНЕНО** — на сторінці кнопки «Hire me on Fiverr», а логотип веде на головну з телефоном/Telegram/Viber/email (ризик блокування Upwork за off-platform). Замість рядка «You can see my portfolio here: …» писати: «You can see my work in my Upwork portfolio.» Це скасовує відповідні підказки в текстах автоперевірок. Повернути лінк лише на окрему чисту сторінку (без Fiverr/контактів, логотип без посилання) — потрібен репозиторій сайту.
- **(7.12.2026 ~12:00 Київ, Богдан: «даю дозвіл, подавай сам на ті що проходять фільтр») АВТОПОДАЧА ДОЗВОЛЕНА** — це скасовує заборону create/confirm_preview у текстах автоперевірок, але ЛИШЕ коли вакансія проходить УСІ пункти: verified payment; hire rate ≥50% (або новий клієнт із конкретним описом, не ферма); точно фронтенд-веб (не AI/бекенд/PHP/WooCommerce/SEO/Wix/лише дизайн); без вимог країни/дзвінків/JSS; вакансії ≤2 год і ≤20 заявок (розширено 7.12 ~15:00, Богдан «так, розширюй»); ніхто не найнятий/без оферу; не адресована конкретній людині; ≤18 Connects; бюджет адекватний (fixed ≥$25 або hourly), ставка в межах бюджету клієнта. Кавер — за правилами нижче (upwork-proposal-writer), без бусту. Ціль ~5 подач на день (не більше 5), рівномірно; буст лише якщо топ-4 ≤5 Connects — і тільки після «так». Після кожної подачі: push + Telegram з назвою, $, текстом кавера; рядок SUBMITTED у upwork-seen.md. Сумнівна вакансія → лише алерт, подає Богдан. Повідомлення клієнтам, прийняття оферів/інвайтів, буст, зміни профілю — як і раніше лише після «так/відправ».
 (діють з 01.12.2026 23:42, читати першими)
- ДО КІНЦЯ НОЧІ 01→02.12 (Богдан 23:28: «на 5 вакансій подався, далі лише якщо дійсно класне»): push/Telegram ЛИШЕ на дуже сильні — вакансія ≤1 год, ≤20 заявок, точно фронтенд-веб, хороший клієнт (≥4.7 з відгуками або новий verified), адекватний бюджет (fixed ≥$50 або ≥$15/год), є особистий зв'язок або точний збіг з портфоліо. Решта — лише рядок у upwork-seen.md і одне речення в чат. Перегляди/повідомлення по поданих заявках — як завжди, одразу.
- Режим: фронтенд-веб; БЕЗ автовідправки; БЕЗ AI-каверів (Богдан пише/диктує, Claude лише перекладає; чернетка лише якщо Богдан прямо просить).
- Заявки: 0–20 основна ціль; 20–50 лише вакансії ≤2 год + точно фронтенд + хороший клієнт (≥4.5 або новий з verified); 50+ пропуск (виняток ≤30 хв і ідеальний збіг). Hire rate клієнта ≥50%. Тип оплати не фільтрувати. Усі країни.
- Кавер (Самарина): слова з тексту вакансії; «You can see my portfolio here: https://mbo-solutions.com/examples/en/»; «Could you please clarify some details?» + 1/2/3 з нового рядка; коротко; кавер+вакансію Богдан шле Самариній.
- (7.12 Богдан «так») Кавер: у перших 2 рядках бренд/задача клієнта + один доказ LUMEX; фрази «все, крім LUMEX, — демо» / «з X не працював» НЕ ставити на початок (не брехати; уточнювати в чаті за потреби).
- (7.12 Богдан «так») Не подавати пачкою з інтервалом у хвилини — рівномірно протягом вечора 18:00–24:00.
- (7.12 Богдан «так») ПОРТФОЛІО скорочено до 7 опублікованих: LUMEX-кейс 3D (2129722060026880000), MBO Solutions (2112653869136764928), GLOSSLAB (2119602951651090432), Dentavia (2119602188794454016), BLADE (2119601828408090624), WordPress-фікс (2127204210811662336), Mobile layout fix (2126056806560780288). Знято з публікації (не видалено): Jarvis, MBO Leads, LUMEX live-дубль, TIREHUB, Pivonia, Khmara, AURUM, EV Dealership, 2 Squarespace. Для Squarespace-вакансій тепер portfolio_project_ids = 2126056806560780288 (Squarespace-ID 2127196489619935232/2127199917408841728 НЕ використовувати — неопубліковані).
- (7.12 Богдан; повторив 8.12 для портфоліо — НЕ писати «demo» і в назвах/описах портфоліо) Чесність = не брехати, але й не виносити слабкі місця самому: промовчати — не брехня. Не пишемо в кавері «демо/практика», «не працював з X», «новачок». Якщо клієнт ПРЯМО питає — відповідаємо правдиво, але з акцентом на те, що вмієш (напр. «працював з Hostinger, налаштування Bluehost таке саме»). Ніколи не вигадувати досвід, клієнтів, цифри.
- (7.12 Богдан) Англійська в профілі лишається Fluent. На відео/голосові дзвінки не погоджуємось — лише листування в чаті Upwork (ввічливо: «I prefer to keep everything in writing here on Upwork, so we both have a clear record»).
- Fixed-price: перед відправкою Dispute Assistance + «Do you understand?».
- Ставка: обговорюється зниження до $12–15 (рішення Богдана).

## Status
- Profile 100% complete: photo, title "Full-Stack Developer | AI Integrations, Chatbots, React & Node.js", overview, 10 portfolio items (LUMEX, Jarvis, MBO Leads, AURUM, Khmara, BLADE, Pivonia, Dentavia, TIREHUB, GLOSSLAB), 2 Mate Academy certificates, video intro, employment history, other experience, custom URL upwork.com/freelancers/bohdanmudryk.
- Money: Payoneer withdrawal (switch schedule Quarterly -> Monthly, $100 threshold, if not done), W-8BEN valid to Dec 31, 2029 (name Mudryk Bohdan), 2FA on.
- Open for work badge ON, max 14 Connects/week, since Nov 12. Review results Nov 19: invites/profile views; turn off if zero.
- Project Catalog: Fix project live. Next: AI chatbot project ~Nov 14, Landing project 2-3 days later (texts: works/out/upwork/catalog/catalog-texts.md, also summarized in upwork-profile.md).
- Connects: 105 (Nov 12).
- Nov 12: BLADE and Dentavia EN demos got a motion upgrade (published) with distinct stat blocks (Dentavia: light 97% ring panel; BLADE: barbershop receipt); Upwork portfolio images replaced.
- GitHub: public showcase repo KeVa1337/freelance-jobs-bot (clean copy of mbo-leads). mbo-leads must stay PRIVATE (check). GitHub avatar still to upload.
- English test (Duolingo): later; free practice test first, real test only if 120+.

## Job search setup
Saved searches (alerts allowed on max 3):
1. AI & bots
2. Fixes (plan: turn its alert OFF)
3. React/Node
4. NEW "AI apps & Supabase": `lovable OR "bolt.new" OR supabase OR "vibe coding" OR "claude code" OR "ai-generated app" OR "ai generated app"`, category Web, Mobile & Software Dev, Payment verified, proposals 0-4 and 5-9, Most Recent (plan: turn its alert ON).
"Jobs picked for you": Instant, min $15/hr, $50 fixed.

Extra queries to try (same filters):
- `"telegram bot" OR "telegram mini app" OR grammy OR telegraf`
- `"openai api" OR "claude api" OR anthropic OR "gpt integration" OR "ai chatbot" OR "rag"`
- `("node.js" OR express OR "rest api" OR webhook) (fix OR integrate OR small OR quick)`
- `"google sheets" OR "apps script" OR "google api" OR "automation script"`
- `(react OR "next.js") (bug OR fix OR error OR "not working" OR broken)`
- `ukrainian OR ukraine OR russian` (no category)
- Hourly check priority (Nov 12, from docs/upwork-competitors.md): A) least competition: telegram bot/bot, fix/bug/finish/deploy, lovable/bolt/supabase, react/next/node; B) booking sites, landing pages; C) AI chatbot/agent/openai/claude/rag/llm only if <15 proposals and budget ≥ ~$150 (chatbot jobs get 45–269 proposals, Telegram 18–72).
- proposals_max raised to 15; small fixed first jobs $40–150 with a 'test ride' first milestone are welcome.

## First reviews mode (from Nov 12, Bohdan: "get first orders ASAP, anything I can do with Claude")
Take any clearly scoped 1–15 h task doable with Claude: code, scripts (Python/JS/Apps Script), integrations, webhooks, n8n/Make/Zapier, Chrome extensions, layout fixes, small WordPress/Shopify/Webflow code tweaks, data migration, public-data scraping within site rules, code docs.
Budget ≥ ~$25 fixed or $10+/hr. Skip: unverified payment; calls/Loom/voice in English required; long full-time; native mobile; pure design/video/marketing/sales/VA/data entry; >15 proposals or hire made; shady tasks.
Priority: <5 proposals, posted <2 h, client with hire history. Proposal: short, concrete plan, slightly below-market price for the first review, first milestone deliverable in 24–48 h.

## Job filter (skip if any)
- Payment unverified
- Rate/budget below ~$15/hr effective ($3-12/hr jobs are common, skip)
- Hard requirement he lacks: Shopify apps, WordPress/Wix/Webflow, Unreal/mobile native, Loom or calls in English, location restriction he fails
- More than ~15 proposals, or interviews/hires already running
- Older than ~1 day (old lists in search are stale; rely on fresh alerts)

## Upwork connector
Official Upwork connector exists (find_jobs etc.). If it's connected in this session: use READ-ONLY tools (search/read jobs) only; never boost, submit, message or change anything without an explicit request. No automated polling; check when asked (1-2 times a day).
Connected Nov 12, 2026. Freelancer org_uid 1499896572521324545. Rate limit ~12 find_jobs calls/min: run searches in small batches.
What works: find_jobs smart_search mode=most_recent days_posted=1-3 verified_payment_only proposals_max=10-15; search with short `title` (1-2 words) + verified + proposals_max + sort=recency. Long OR-queries in `query` return nothing.
Nov 12 scan (~60 jobs): nothing passed the filter. The market is mostly Wix/Squarespace/WordPress/Shopify, $3-20 budgets, or non-dev roles. All 3 proposals sent so far: not viewed yet, 0 invitations.

## Scheduled Upwork check
Telegram alerts: working since Nov 12, 2026 (POST https://jarvis.mbo-solutions.com/api/notify; the X-Notify-Token header is injected by the environment's network secret, send any placeholder).
Scheduled task trig_01JqY5XSSze4YJALVVFhAjja fires into session_0114m5SukjDLxgxkoUMJ2CCb every hour at :47 from 10:47 to 00:47 Kyiv (covers EU and US business hours). Dedupe list: docs/upwork-seen.md.
Extra peak-hours check (Nov 13): trig_01B1WTQb9Agb3uvpKyRHavbg at :17 from 15:17 to 23:17 Kyiv, same session, lighter (6-8 find_jobs). Together: every 30 min in US hours.

## Reminders scheduled in the previous session (they fire there, not here)
- Nov 14 12:00 Kyiv: publish catalog project 2 (AI chatbot).
- Nov 19 19:00 Kyiv: review Open for work badge results.

- Nov 13 23:55 Kyiv: Availability badge (Available now) turned OFF by owner request. It was ON since Nov 11 and auto-renewed for 14 Connects each cycle. Do not recommend turning it on while Connects are low.

## LUMEX / Alina (Nov 16, 2026)
Upwork did not unblock Alina's payment; owner cannot ask her again. Drop LUMEX as first-review path. First review only via real clients: catalog $25 bug-fix, small $25-80 jobs from clients with hires, small first milestones.

## Samarina course reply (Nov 16, 2026)
She confirmed: support = 30 days from purchase, Telegram text + voice, any questions within course topics, profile and real proposals are reviewed, reply within 24 h. Recommendation given: buy the full course (4,850 UAH) only when ready to use all 30 days actively; prepare a pack (profile, 5-10 sent proposals with results, niche question) for day 1.

## Samarina course notes in progress (Nov 16, 2026)
Bohdan records lectures and pastes transcript chunks into chat (author allowed personal transcription). Log EVERY chunk in docs/upwork-kurs-konspekt.md (Ukrainian, for Bohdan, keep action list at bottom updated) and docs/upwork-course-notes.md: detailed notes in own words, all numbers/conditions/tips, no skipping "intro" parts; flag conflicts with Help Center. At the end: full summary + action list for profile, proposals, filter. Filter switched to Course mode (see below) on Nov 17.

## Course mode filter (Nov 17, 2026 — Bohdan: "do everything per the course")
Overrides "First reviews mode" where they differ:
- proposals_max = 10; <5 proposals first; skip anything with 10+ proposals or interviews/hires running.
- Budget sweet spot $20–100 fixed (or small hourly $10+/h); bigger projects only on a 100% skill match.
- Client country priority: USA, Canada, UK, Australia, New Zealand, Northern Europe (Nordics, NL, DE, IE), Cyprus, Hong Kong, Singapore. Others only if clearly strong (hires, rating ≥4.8).
- Payment verified always. Apply within 15–30 min of posting.
- Every proposal ends with a call to action (question or "message me to…"), short sentences, no "I'd be happy to".

### Course-mode saved searches (Nov 17) — URLs given to Bohdan to open + "Save search"
Filters: proposals 0-4,5-9; payment_verified=1; location AU&NZ, Northern America, Northern Europe, UK, Cyprus, Hong Kong, Singapore; sort=recency.
Searches: AI & bots, Fixes, React/Node, AI apps & Supabase, Telegram, React fixes, Sheets & automation. Alerts ON: AI apps & Supabase, Telegram, React fixes.
(Upwork API has no saved-search endpoint; Bohdan saves them in the UI.)
- Reminder: at the first check after 19:00 Kyiv on Nov 17, remind Bohdan (one line) to save the course-mode searches (links in this file).
- Reminder (evening Nov 17, first check after 19:00 Kyiv): also remind Bohdan to enable Available Now badge (https://www.upwork.com/nx/find-work/best-matches?openModal=pib), profile boost 3-5/click with 20-30 weekly cap (https://www.upwork.com/nx/find-work/best-matches?boostProfile=1), buy 80-100 Connects; then verify with boost_profile get_status.

## Full course mode (Nov 18, Bohdan: «робимо усе згідно курсу»)
- Hourly trigger prompt rewritten: human-written flow (Bohdan dictates Ukrainian gist, Claude translates plainly), low hire-rate filter, AI-interview-required skip, first client message/invite = top-priority alert (reply <4h), never decline invites. Peak :17 trigger follows the same procedure.
- Course summary + checklist: docs/upwork-kurs-konspekt.md (end).
- Nov 18: saved searches done in UI (alerts max 3: Telegram+AI, Lovable/Supabase, Automation & Sheets).

## DIRECTION: WEBSITE FIXES & POLISH (Bohdan's decision, 2026-11-26 ~22:00 Kyiv) — CURRENT, overrides AI AUTOMATION ONLY below
Bohdan: «так». Analysis: `docs/upwork-niche-decision-2026-11-26.md`. Fixed for 30 days (until 2026-12-26), no niche hopping.
- Main service: fixes and polish on EXISTING websites: mobile/responsive layout, CSS/JS bugs, broken menus/forms, visual refresh of a section, small Figma→HTML sections. HTML/CSS/JS; Squarespace/Webflow/Framer/Wix/WordPress only when the task is essentially CSS/layout (no plugin/PHP/theme dev).
- Add-on: website form → Telegram/email/Google Sheets notification (proof: MBO Leads, Jarvis).
- Bohdan likes: layout/fixes, design/look, bots & AI. Not n8n as a main service. Bots/AI = step 2 after first reviews.
- Goal: stable income fast → repeat clients, "monthly website care" package (~$150).
- Time: evenings 3–4 h (US hours).
- Job filter (WIDENED 2026-11-28 ~22:40 Kyiv, Bohdan «так» after 0 alerts in a day):
  1. Builders (WordPress/Elementor/Divi/Squarespace/Wix/Webflow/Framer): take if the task is essentially CSS/layout/visual edits; missing experience with that builder = RISK in the card, not a skip. Still skip plugin/PHP/theme dev, WooCommerce, migrations of 10+ pages.
  2. Proposals: ≤10 normally; 10–20 OK if posted ≤30 min ago.
  3. Cheap $10–25 tasks OK if client really leaves reviews (20+ reviews, rating ≥4.9) — first review matters more than money. Watch for review-farm signs (country/timezone mismatch, many hires in a week on unrelated tasks, tiny spend) → skip.
  4. Second lane: small "website form → Telegram/Sheets/email" and small n8n/Zapier/Make tasks up to $100.
  5. Still: payment verified, hire rate ≥~70%, rating ≥4.8, no JSS/earnings requirement, no mandatory calls/voice Loom, no hidden React/TypeScript/backend/SEO, no sites from scratch, no AI agents/voice/Python.
  Connects ~17 (≈1 proposal) — remind Bohdan to top up.
- (old) Job filter: fixed $20–150 (hourly ok if small and clear), ≤10 proposals (<5 first), posted ≤30 min, payment verified, hire rate ≥~70%, rating ≥4.8, leaves reviews, check preferred qualifications (skip if JSS/earnings required), skip hidden React/TypeScript/backend/SEO-heavy scope, skip mandatory calls, skip "conveyor" $5–10 clients unless the task is 15 min.
- Search keywords: mobile fix, responsive, css fix, mobile layout, website bug, bug fix, website fix, website updates, landing page edits, figma to html, html css, javascript fix, contact form, form fix, menu fix, squarespace, webflow, framer, wix fix, website form telegram.
- Metrics: after 2 weeks views ≥30% of proposals (if <10% fix letters/profile, not niche); after 30 days ≥1 paid contract.
- Profile draft (title/overview/skills) in `docs/upwork-profile-draft-2026-11-26.md`, apply only after Bohdan's separate «так».
- Existing catalog project "Website bug or mobile layout fixed in 24 hours" ($25/$60/$110) fits this direction — keep it.

## (OLD) DIRECTION: AI AUTOMATION ONLY (Bohdan's decision, 2026-11-20 ~01:15 Kyiv) — superseded 2026-11-26
Bohdan: «так, автоматизація». Based on market snapshot `docs/upwork-market-2026-11-19.md` and Samarina's review (one direction).
- Main profile = AI automation for small business: n8n / Make / Zapier + AI agents & chatbots (Claude, OpenAI, RAG) + API/webhook integrations (Sheets, Airtable, CRM). Telegram/Slack/email are just alert channels.
- Websites leave the main profile (later maybe a specialized profile). Lovable/Bolt app fixing = possible second service in ~2 months.
- Honest skill state: Bohdan knows HTML/CSS/JS; everything else so far was built with Claude. Plan: 1–2 weeks of hands-on n8n exercises (he builds, Claude tutors), then apply. Only take tasks he can verify himself.
- Exercises: 1) form → Sheets → Telegram; 2) email → AI topic → table; 3) daily report from a table; 4) simple AI chatbot over a document (RAG); 5) repair a broken workflow.
- Scheduled checks narrowed to automation keywords (n8n, make.com, zapier, airtable, google sheets/apps script, webhook, api integration, crm automation, ai agent, chatbot, rag, openai/claude, gpt). Web/WordPress/Shopify/Wix/design jobs are skipped.
- Rate target: $25/h now (currently $20 on profile; change only after his «так»), $35 after 3–5 reviews, $40–45 later.
- Proposal count restarts after the profile is rewritten.

## REVIEWS-FIRST MODE (Bohdan's decision, 2026-11-18 evening)
Goal now: first 3–5 reviews, price does not matter.
- Take small fixed jobs $5–50 (1–3 h), any stack doable with Claude, incl. WordPress / Shopify / Wix / Squarespace / Base44 small fixes (previously skipped).
- Client must: payment verified, hire rate ≥ ~70%, rating ≥ 4.8, and actually leave reviews (many reviews relative to hires). Serial small-task clients with 100+ hires are good targets.
- Fewer than 5 proposals, posted < 30 min ago. Skip if interviews already started.
- Skip big projects ($300+) until 3 reviews exist, except a clear unique advantage (e.g. Ukrainian-speaking client).
- First line of every cover: client's name (if in reviews) + concrete proof or "can do it today". No sympathy intro.
- Never fake reviews or review-exchange; only real work.
- Lesson from Peter's job (closed, 2 hires): client opened 11/20 proposals, ours not opened despite boost 10 — list card without reviews + weak first 2 lines + applied ~3 h late.

## ACTIVE-HOURS SCHEDULE (Bohdan's request, 2026-11-18 23:00 Kyiv)
All four checks fire into this session and use the REVIEWS-FIRST filter.
- :47 main check, Kyiv 10:00–02:47 (trig_01JqY5XSSze4YJALVVFhAjja) — prompt rewritten for reviews-first: category searches (fixed, <=$150, <=5 proposals, client 5+ hires), keywords + rag/assistant/mcp/llm, wordpress/shopify/wix/squarespace/dns/migration, ready draft cover in the alert.
- :17 extra check, same hours (trig_01B1WTQb9Agb3uvpKyRHavbg) — same filter, lighter.
- :02 and :32 fast scans, Kyiv 15:00–23:32 only = US/Canada business hours (trig_01NctHQ4iPykWmNLiUHPi8br, trig_01FsX8TmgzbZZRe72JvSoSyD): jobs posted in the last ~20 min, 3–4 requests, "Скан: нічого" if empty.
Result: every 15 min during 15:00–24:00 Kyiv, every 30 min otherwise.
Client working hours in Kyiv time (winter): UK 11–19, US East 16–00, US West 19–03, Australia (Sydney) 00–08.
To revert after 3–5 reviews: delete the two fast-scan tasks and restore the $20–100 course filter.

## PROFILE AUDIT vs COURSE (2026-11-19, asked by Bohdan)
Overview form is OK (no greeting, blocks, short lines, hobby, CTA question, no emoji). Open issues:
1. Overview text was composed by Claude on Nov 17 (course: write yourself in Ukrainian, AI only translates). Plan: Bohdan dictates 5-6 sentences, Claude translates plainly.
2. Portfolio contradicts the title: 12 items, 9 are concept websites + MBO Solutions site + LUMEX; only Jarvis and MBO Leads are AI/bot work; no n8n / Google Sheets / automation example. Order puts EV Dealership first. Fix: move Jarvis + MBO Leads first, add a real n8n/Sheets demo.
3. "MBO Leads — AI bot that finds and sorts freelance jobs" (portfolio title + overview line): course says Upwork blocked accounts for automated Telegram job-search channels. Low-probability, high-cost risk; reword only with true facts (reads RSS, Reddit, public Telegram, Threads; ask Bohdan whether it reads Upwork).
4. Small: line "I'm Bogdan, a developer from Lviv, Ukraine" (name/location already visible); no education line; keywords RAG, Make.com, API integration, Python absent from the text; lonely "Not a fit: native mobile apps."
5. Bohdan to check himself: photo (face 3/4, smile, no AI retouch); employment entry "Workday — Freelancer"; degree name vs diploma; contract-to-hire; Account Health; payout method; GitHub link; AI summary toggle.
OK: title, 20 skills, video, ID, Public, Open for work badge ON (renews 2026-11-19 08:33 UTC, 14 Connects), profile boost running to Nov 24 (1 click, 4 Connects), Freelancer Plus (next billing Dec 9, +100 Connects). Connects 32.

## PORTFOLIO PACK (2026-11-19)
Bohdan asked to fix the portfolio first, then the profile text. Everything for manual paste is in `docs/upwork-portfolio-pack.md`
(the connector cannot edit the portfolio). Status: prepared, NOT yet pasted on Upwork; waiting for Bohdan.
- New item: real n8n workflow "Website lead → Leads table + Telegram alert", built and run on a local n8n 2.48.5 (sample data).
  Source in `n8n-lead-demo/` (workflow.json with placeholders, README, form.html, images/). Images n8n-1..4 are real n8n screenshots.
- MBO Leads: new title and description (public sources named; the bot does not read Upwork), tag OpenAI API → Claude,
  the two frames with invented user numbers removed (image set is now leads-1, leads-2).
- Jarvis: new title with "AI agent", skills changed, one line added that screens use demo data.
- Order: Jarvis, MBO Leads, n8n, LUMEX, MBO Solutions, then concept sites.
- Open questions for Bohdan are at the end of the pack (real MBO Leads users, own n8n instance, items per portfolio page, Workday entry).
- Next after that: profile overview rewrite from his own dictated Ukrainian text. The overview line "MBO Leads: finds freelance orders…" must be reworded too.
- `/home/user/works` is not in git: portfolio images live only there and in the files sent to Bohdan in chat.

## Connects & badge (2026-11-26)
- Freelancer Plus: +100 Connects monthly, next 2026-12-09. Balance 34 (11 free + 23 paid) on 26.11.
- Open for work badge: 14 Connects/week, renews Fridays ~10:33 Kyiv (next 27.11). Bohdan decided to KEEP it ON («ні» to switching off, 26.11). Don't re-ask; mention only if balance can't cover a strong proposal.
- Portfolio items can't be created via the connector; paste-ready text in docs/upwork-portfolio-mobile-fix.md.

## Saved searches for Website fixes (2026-11-26) — Bohdan saves in UI, alerts ON for these 3, OFF for old AI/automation ones
1. Mobile & CSS fixes: https://www.upwork.com/nx/search/jobs/?q=%28%22mobile+layout%22+OR+responsive+OR+%22mobile+fix%22+OR+%22css+fix%22+OR+%22mobile+version%22%29&proposals=0-4%2C5-9&payment_verified=1&location=Australia+and+New+Zealand%2CNorthern+America%2CNorthern+Europe%2CUnited+Kingdom%2CCyprus%2CHong+Kong%2CSingapore&sort=recency
2. Website bugs & updates: https://www.upwork.com/nx/search/jobs/?q=%28%22website+fix%22+OR+%22website+bug%22+OR+%22website+updates%22+OR+%22javascript+fix%22+OR+%22menu+fix%22+OR+%22form+fix%22+OR+%22contact+form%22%29&proposals=0-4%2C5-9&payment_verified=1&location=Australia+and+New+Zealand%2CNorthern+America%2CNorthern+Europe%2CUnited+Kingdom%2CCyprus%2CHong+Kong%2CSingapore&sort=recency
3. Builders CSS: https://www.upwork.com/nx/search/jobs/?q=%28squarespace+OR+webflow+OR+framer+OR+wix%29+AND+%28mobile+OR+css+OR+fix+OR+responsive%29&proposals=0-4%2C5-9&payment_verified=1&location=Australia+and+New+Zealand%2CNorthern+America%2CNorthern+Europe%2CUnited+Kingdom%2CCyprus%2CHong+Kong%2CSingapore&sort=recency
- 2026-11-26 23:50: Bohdan will buy Connects on 27.11. After that: profile boost Web/Mobile & Software Dev → Web Development/Web Design, 3–4 per click, limit 20 total, end date +7 days (he sets it in UI; verify with boost_profile get_status). Alert preferences: instant, app, fixed min $20 (was $30). Saved searches: re-save 3 new ones with countries added manually (URL location param only applied Cyprus+Singapore).
- 2026-11-26 23:55 Kyiv: profile boost ON — bid 5/click, total 25, ends 2026-12-03 (ad db9284d4…). Badge renews 27.11 08:33 UTC (14). Bohdan buys Connects 27.11.

## 2026-11-29 21:00 Kyiv — режим «перший відгук якнайшвидше» (Богдан «все»)
- Заголовок профілю змінено (підтверджено): «Squarespace & Wix Fixes | Mobile Layout, Spacing, CSS».
- Усі 4 перевірки оновлено: ширше коло (CSS-правки WP/Elementor/Shopify/Framer/Webflow, форма, кнопка), ціна першого замовлення $10–20, пошук низької конкуренції (3 год–3 дні, 0–5 заявок), на варту вакансію — готовий повний лист + preview без бусту + рекомендований буст (до 10 Connects, лише з «так, буст N»).
- Через API НЕ можна: увімкнути Available now badge (лише upwork.com, щотижневі Connects), створити portfolio item і Project Catalog — Богдан робить вручну; тексти в docs/upwork-first-review-kit.md.
- Заборонено: фейкові контракти/відгуки від знайомих, обмін відгуками, купівля відгуків (бан). Справжній знайомий клієнт зі справжньою роботою й оплатою — ок.
- 21:20 Kyiv (Богдан «все згідно курсу, без AI-інфи»): опис профілю оновлено (перший рядок — Squarespace/Wix/WordPress мобільні правки, contributor invite без паролів, хобі лишилось); Other experience «Jarvis» видалено. Вручну (API не вміє): видалити з портфоліо Jarvis і MBO Leads, порядок — Squarespace до/після, Mobile layout fix demo, LUMEX, далі решта; курс — портфоліо максимум 2 сторінки; скіли курс радить ≤15.
- 21:30 Kyiv: заголовок → «Squarespace, Wix & HTML Site Fixes | Mobile Layout, CSS» (звичайні HTML-сайти лишаються в ніші).
- 21:58 Kyiv Богдан: «відгукуємось максимально на все, щоб взяти замовлення і відгук». Фільтр перевірок розширено: до 15 заявок, fixed і hourly, будь-яка задача на наявному сайті, яку чесно можемо зробити (вкл. часткову — пропонуємо свою частину). Лишаються заборони: ферми відгуків, фото/виїзди, вимоги країни, сайти з нуля >$150, AI/Python/React. У кожен лист — рядок «I'm new on Upwork and building my first reviews, so I'm doing this one for $X». Connects обмежені (59) — пріоритет дешевшим і свіжішим вакансіям.
- 29.11 23:25 Kyiv: другий раз той самий сценарій, що й з LUMEX/Alina 16.11 — знайома (KANTFADEN) не змогла підтвердити спосіб оплати. Висновок: шлях «знайомий клієнт» для нас не працює; третю спробу не робити (повторні нові клієнтські акаунти, що наймають саме Богдана, можуть позначити його акаунт). Перший відгук — тільки від реальних клієнтів.
- 30.11 00:25 Kyiv Working style assessment пройдено: Clear communicator + Detail-oriented (видно на профілі як skills; перездача після 29.11.2027)

## 30.11 01:00 Kyiv — режим «ВУЗЬКИЙ ФІЛЬТР» (замість «максимум заявок»)
Аналіз: 34 заявки / 437 Connects / 0 переглядів / 0 інвайтів від незнайомих. З 25 останніх заявок 14 не в нішу (AI/Python/n8n/React/Caspio), 3 хостинг/WP, 8 у нішу; 6 заявок на $450–2700; бусти перебивали (Voiceflow: буст 13, клієнт запросив 22 інших, нашу не відкрив). Профіль технічно ок (public, ID passed).
Рішення Богдана («так давай»): нішу лишаємо (правки наявних сайтів), подаємось лише коли ВСЕ разом: правка наявного сайту (HTML/CSS/JS, WP/Elementor, Shopify, Framer, Webflow, Squarespace; Wix лише мобільна/CSS-задача, чесно без прикладу); вакансії ≤20 хв (≤60 хв якщо <5 заявок); ≤5 заявок (≤10 якщо <10 хв); клієнт справжній (hire rate ≥50% або новий із конкретним описом, не ферма); fixed $15–200 або hourly. Буст: топ-3 або ніякого (не більше 10 Connects). Без AI/Python/React/Caspio/Mindbody, сайтів з нуля, редизайнів, SEO.
Усі 4 автоперевірки оновлено під цей фільтр. Тест ніші: 10–15 таких заявок + Project Catalog + портфоліо «до/після»; якщо й тоді 0 переглядів — переглядаємо нішу.
Богдану вручну: Project Catalog; портфоліо Squarespace «до/після» першим; значок доступності (14 Connects/тиждень, поновлення 30.11 10:33 Kyiv, 0 інвайтів за 2 тижні) — радив вимкнути; у профілі прибрати «Workday — Freelancer», англійська Fluent → Conversational; перевірити на сайті, чи заявки справді «not viewed».

## 30.11 ~01:45 Kyiv — ОСТАТОЧНА НІША + ПОСТІЙНИЙ ДОЗВІЛ НА АВТОВІДПРАВКУ
Ніша (звіт reports/Аналіз ніш Upwork для Богдана.md): дрібні правки наявних Squarespace-сайтів (мобільна верстка, custom CSS, вставки коду). Запасна: WordPress/Elementor після власного кейсу. Заголовок не міняти. Відкладено до першого відгуку: AI/n8n/боти, React/Lovable, сайти з нуля, Wix/Webflow/Framer/Shopify, оголошення $5–20 від ферм.
ПОСТІЙНИЙ ДОЗВІЛ Богдана («даю постійний дозвіл згідно пункту 3»): можна відправляти заявку БЕЗ питання, коли одночасно: Squarespace-правка наявного сайту; вакансії до 30 хв; до 10 заявок; клієнт справжній (не ферма); до 20 Connects; без бусту. Після кожної відправки одразу звіт (push + Telegram + чат: картка, лист, переклад, залишок Connects).
Додаткові обмеження від Claude (вужчі за дозвіл): максимум 2 автовідправки на добу; не відправляти, якщо лишиться < 20 Connects; жодних вимог, яких не виконуємо; ставка в межах бюджету (fixed $15–150, hourly $10–18); при сумніві лише preview і питання.
Дозвіл НЕ поширюється на: буст, повідомлення клієнтам, відхилення інвайтів, зміни профілю, заявки на інші платформи — там, як і раніше, лише пряме «так»/«відправ». Дозвіл діє, доки Богдан не скасує.
Усі 4 автоперевірки оновлено. Богдану вручну: перевірити на сайті, чи заявки справді «not viewed» (і спитати підтримку про видимість); опублікувати Squarespace-кейс «до/після» першим у портфоліо (+2 приклади); Project Catalog під Squarespace; WordPress/Elementor-кейс паралельно.
- 2026-11-30 01:55 Kyiv підтримка Upwork (бот): блокувань нема; Account health → Platform access у Богдана «все ок». Висновок: 0 переглядів — не обмеження акаунта, а картка без історії + час подачі + немає опублікованого Squarespace-кейсу.
- 2026-11-30 02:40 Kyiv навички: −Telegram API, −Google Sheets, +WordPress, +Elementor (підтверджено API). Портфоліо/Catalog через API створити не можна — Богдан додає вручну. Другий WordPress-кейс (блоковий редактор, стоматологія) у роботі.
- 2026-11-30 03:10 Kyiv готові practice-кейси (картинки 1000x750, тексти portfolio-item.md, інструкції STEPS-uk.md): docs/demo/squarespace-myhra (мобільна верстка, зробив Богдан), docs/demo/squarespace-myhra-2 (custom CSS + Code Block; скріни з публічного демо Myhra, у редакторі не вставлялось), docs/demo/wordpress-elementor-barber (Elementor, зроблено скриптом), docs/demo/wordpress-blocks-dental (блоковий редактор + CSS, зроблено скриптом). Портфоліо Богдан додає вручну (API не вміє); порядок: Squarespace №1, Squarespace №2, WP Elementor, WP blocks, HTML-демо, LUMEX. Перед першою WordPress-заявкою Богдан має пройти STEPS-uk.md. Значок доступності Богдан лишив увімкненим.
- 2026-11-30 ~03:30 Kyiv ПОРТФОЛІО ОНОВЛЕНО Богданом (перевірено API). Нові project_id: Squarespace мобільна верстка 2127196489619935232; Squarespace custom CSS + Code Block 2127199917408841728; WordPress без конструктора (стоматологія) 2127204210811662336; HTML-демо 2126056806560780288. WordPress Elementor (барбершоп) ще НЕ додано. ПРАВИЛО ДЛЯ ЗАЯВОК (замінює portfolio_project_ids у текстах автоперевірок): Squarespace-вакансії → ["2127196489619935232","2127199917408841728"]; WordPress-вакансії → ["2127204210811662336"]; інші правки → ["2126056806560780288"]. Catalog активний: «website bug or mobile layout fixed in 24 hours» (2120615709758393284).
- 2026-11-30 03:00 Kyiv LUMEX-запрошення прийнято (Alina H., $10 fixed, заявка 2127158576889000737). Якщо прийде оффер — прийняти Богдан має на сайті; старт лише коли milestone «Funded». Далі: чек-лист перевірки lumex-ua.com (desktop+mobile: верстка, конфігуратор, кнопки замовлення, форми, посилання, швидкість), правки, звіт зі скрінами до/після через Submit Work. Відкрите питання: виправити в overview формулювання про LUMEX (зараз звучить як власний магазин).
- 2026-11-30 03:05 Kyiv overview: речення про LUMEX → «I built LUMEX, a live online store for a small brand. Most of its customers buy from their phones.» (Богдан «так», підтверджено API). LUMEX — клієнтський сайт (Alina H.), не власний магазин Богдана.
- 2026-11-30 Богдан: «використовуй потрібні скіли і надалі» → правило в CLAUDE.md (розділ Skills). Автоперевірки: листи писати через upwork-proposal-writer.

## 30.11 ~13:45 Kyiv — розбір профілю від Самариної (Telegram) + відкриті рішення (Богдан: «поки все нотуй», нічого не застосовано)
Самарина:
1. Other experience порожній — заповнити (курс: будь-що справжнє, у неї «фотограф").
2. Години на тиждень: не «More than 30 hrs/week», а «As much as needed» — інакше клієнт з фільтром «до 30 год» не бачить профіль.
3. Вузька ніша «лише мобільні правки» — НЕКОРЕКТНА стратегія. Брати ширшу нішу по вебу: фронтенд-розробник, правки і мобільної, і десктоп-версії, а також сайти/продукти з нуля. Нішуватися — лише коли є досвід, відгуки, база клієнтів.
4. Богдан спитав, чи додавати AI-автоматизацію — відповіді ще нема.
Вона відповідає лише в межах курсу (з 16.11, дата покупки).

Підготовлено, ЧЕКАЄ «так» Богдана (превʼю протерміновані, створити заново):
- Години: update_availability capacity "notSure" (≈ «As needed – open to offers»; перевірити на сайті після зміни).
- Other experience: «Auto service administrator» — Before freelancing I worked as an administrator at a car service in Lviv. Every day I booked customers, answered their questions and kept them updated on their cars. That job taught me to listen first, explain things simply and keep my promises on time. I use the same approach with my clients now. (Богдан має підтвердити факти: чи у Львові, чи такі обов'язки.)
- Заголовок, варіанти: 1) Front-End Web Developer | Website Fixes, Landing Pages & Small Business Sites (рекомендовано); 2) Web Developer | Fix, Update or Build Your Website | HTML, CSS, WordPress; 3) Front-End Developer | WordPress, Squarespace & Custom Websites.
- Опис: переписати ширше (правки на будь-якій платформі, мобільна+десктоп, лендінги й невеликі сайти з нуля; LUMEX, демо, кейси до/після; хобі і CTA лишити) — Богдан диктує 3–4 речення українською, Claude перекладає.
- Фільтр вакансій: розширити на весь фронтенд-веб (правки, оновлення, лендінги, невеликі сайти: HTML, WordPress, Squarespace, Webflow, Shopify). AI — чекаємо відповіді Самариної.
- АВТОВІДПРАВКА: рекомендовано вимкнути (курс: «без автоматизованої подачі» — правило блокування; плюс кавер має писати людина). Поки НЕ вимкнено — автоперевірки досі мають дозвіл на автовідправку Squarespace.
- Процес каверів за курсом: Claude знаходить вакансію + підказки українською → Богдан диктує → Claude перекладає простою англійською → «відправ».
Чекліст курсу, не зроблено: фото (обличчя 3/4 кружечка, посмішка), GitHub у профілі, ритм 5–7 заявок/день ~4 год увечері, без VPN, Get Paid метод виплат, ФОП 3 група, бейдж ветерана, щотижневі оновлення профілю.
Самарина, продовження (13:45, про опис профілю; «передивіться лекції про опис профілю і про продажі»):
5. Не писати «I'm a front-end developer from Lviv, Ukraine» — місто/країна вже є в профілі, дублювання забирає час клієнта і не допомагає Umi (Best Match).
6. «Front-end» поставити в Title — сильне пошукове слово.
7. Опис забагато «про мене» (що я класний, що я фікшу). Профіль = розмова з клієнтом: писати про НЬОГО і його задачу. Переформулювати більшість речень так, щоб вони починались з клієнта: «Your site will be fixed…», «Your business task will be solved…», а не «I fix…». Психологія продажів: клієнт підсвідомо обирає того, хто думає про нього.
8. Без зайвої інформації в описі — вузьке вікно уваги клієнта (15 вкладок), і Uma теж не потребує зайвого.
→ Новий опис: Богдан диктує українською з фокусом на клієнта, Claude перекладає (без «I'm … from Lviv», мінімум «I»).
Самарина, продовження (13:47, на питання «чи додати AI-автоматизацію»):
9. Веб-девелопмент і AI-автоматизація — дві різні професії («електрик і шпаклювальник»). На Upwork пишемо ОДНУ професію. AI-автоматизацію в профіль НЕ додавати.
10. Широка воронка = широко в межах однієї професії (веб-розробник «може все по вебу»: правки, оновлення, сайти з нуля), а не вузько «лише мобільні правки». Але й не змішувати дві професії.
11. (13:47, почалось наступне голосове: 23 заявки з 16.11 = 14 днів ≈ 10–11 заявок на тиждень, «це по півтори…» — мабуть, що замало; дочекатися повного тексту.)
Самарина, продовження (13:47–13:54):
12. 23 заявки за 14 днів = ~1,5 на день — ДУЖЕ МАЛО. Курс: сідати о 18:00 за Києвом (робочі години 3 часових поясів США) і з 18:00 до 24:00 подаватися, оновлюючи стрічку ~кожні 2 хв. 1 заявка на день — платформа не бачить активності і не просуває профіль.
13. Блоки профілю заповнені, крім Other experience. Відеовізитівка «хорошо зроблена». Опис: ключові слова + про клієнта.
14. CTA в кінці опису задовгий («Send me the page link… fixed price… contributor invite…»). Коротко: «Напишіть мені / зв'яжіться зі мною для обговорення вашої задачі. Гарного дня, Богдан.» Не навантажувати клієнта задачами до того, як він обрав тебе.
15. ЗАВДАННЯ: надіслати їй з комп'ютера скріншот фільтрів пошуку вакансій (пошукові слова, галочки), щоб побачити, які вакансії він ловить.
16. ЗАВДАННЯ: 5 каверів на Google Drive — 5 папок; у кожній скріни з комп'ютера: інформація про клієнта, вакансія, кавер-летер, Proposal insights (скільки відкрито, чи відкрили його). Перевірить кавери на відповідність лекції 2025–26 (Uma піднімає кавери з кращим Best Match під конкретну вакансію).
17. Якщо профіль фронтенд — подаватися ТІЛЬКИ на фронтенд-вакансії; заявки на AI-автоматизацію з фронтенд-профілем Uma опускає вниз.
(Голосове 13:54, 1:18 — це пункт 18 нижче; перевірено по скрінах 30.11 вечір.) Її питання: чи подавався Богдан на AI-вакансії вже з фронтенд-профілем — відповісти.
18. (13:54) Активність: мінімум 5 заявок щодня в робочий час клієнта (18:00–24:00 Київ). «Плотний тиск»: ти початківець серед сотень тисяч інших — пробити шар можна лише великою активністю + правильно заповнений профіль + правильний кавер на правильні вакансії, кожен день. Тому вона хоче бачити кавери і вакансії, щоб Connects не викидались даремно.
→ ВИСНОВОК для нашої системи: 1–2 заявки/день за вузьким фільтром — суперечить курсу. Потрібно ширше коло фронтенд-вакансій і щоденна сесія 18:00–24:00, де Богдан сам подає ~5 заявок (Claude готує підказки й переклад). Бюджет Connects: ~5×12 = 60/день — 97 вистачить на 1,5 дня; треба планувати докупівлю або дешевші вакансії.
19. (13:57) Uma ранжує кавер-летери за: (а) Best Match — збіг опису профілю, скілів, портфоліо, тайтлу з текстом вакансії; (б) ключові слова з вакансії в самому кавері; (в) АКТИВНІСТЬ фрилансера на Upwork — з двох схожих кандидатів вище піде активніший. Пробитися можна лише комплексом одночасно: правильний профіль + правильний кавер + правильні вакансії + висока активність.
- 2026-11-30 Kyiv: зведений план за словами Самариної — docs/upwork-plan-2026-11-30.md (скасовує «лише Squarespace»; рішення по пунктах 6–7 чекають Богдана).
- 2026-11-30 21:53 Kyiv: за словами Самариної (Богдан: «робимо усе що сказала»): години «More than 30 hrs/week» → «As needed — open to offers» (підтверджено API).
- 2026-11-30 21:58 Kyiv: Other experience додано (підтверджено API): «Founder of LUMEX, neon wall art business». Богдан: LUMEX — ЙОГО власний бізнес (перший власний сайт), Alina H. — партнерка. Попередній запис «LUMEX — клієнтський сайт» НЕВІРНИЙ. Заявка на LUMEX-інвайт (2127158576889000737) = самонайм → рекомендовано відкликати, чекає «так» Богдана.
- 2026-11-30 22:01 Kyiv: заявку на LUMEX-інвайт (Alina H., партнерка) ВІДКЛИКАНО (статус Withdrawn, підтверджено API) — самонайм. Оффери від Alina не приймати.
- 2026-11-30 22:04 Kyiv: Title → «Front-End Developer | Fix, Update or Build Your Website | HTML, CSS» (Богдан обрав варіант 2, підтверджено API).
- 2026-11-30 22:22 Kyiv: OVERVIEW оновлено (підтверджено API) — текст Богдана, перекладено; client-first, front-end, LUMEX як власний бізнес, CTA Самариної. Профіль за розбором Самариної: години ✅, Other experience ✅, Title ✅, опис ✅.

## 30.11 22:25 Kyiv — РЕЖИМ «ФРОНТЕНД, БЕЗ АВТОВІДПРАВКИ» (рішення Богдана)
- Постійний дозвіл на АВТОВІДПРАВКУ СКАСОВАНО. Заявки подає Богдан сам; кавер пише він, Claude дає приклад з перекладом і ключовими словами, іноді пише сам — але відправка лише після «відправ».
- Пошук: уся фронтенд-веб професія (правки, оновлення, адаптивність, лендінги, невеликі сайти з нуля; HTML/CSS/JS, WordPress/Elementor, Squarespace, Shopify, Webflow, Framer, React). Без AI/автоматизацій, бекенду, SEO, Wix, самонайму (LUMEX/Alina).
- Усі 4 автоперевірки (:47, :17, :02, :32) переписано під цей режим (update_trigger 22:23).
- Ще за Самариною (Богдан сам): ≥5 заявок/день 18:00–24:00; скрін фільтрів з компʼютера; 5 папок на Google Drive; відповісти їй про AI-заявки.
- 2026-11-30 22:27 Kyiv: пошук у тригерах переведено на фільтри Upwork: smart_search most_recent + search за скілами (Front-End Development, Responsive Design, WordPress, Landing Page, CSS, HTML, Squarespace, Shopify, Webflow, Elementor…), proposals_max=20; пріоритет вакансіям «для junior».
- 2026-11-30 23:25 Kyiv: Богдан зберіг на Upwork 5 пошуків (website fix, front end, wordpress, landing page, squarespace OR shopify OR webflow; Web/Mobile&Software Dev, Entry+Intermediate, Hourly+Fixed, proposals <10, payment verified, newest) і скинув Самариній скрін Saved searches + посилання на Google Drive з 5 папками.

## 01.12 07:33 — Самарина (голосові 1:30 + 0:18)
- Кавери, написані з AI, вона не аналізує («це не ваші кавери, а AI-шні»). Сьогодні протягом дня вона подивиться вакансії, на які ти подавався, і профілі цих клієнтів.
- Подаватися лише на вакансії під зареєстрований профіль (фронтенд).
- Фільтри пошуку:
  - зняти **Fixed price** і **Hourly** (тип оплати не фільтрувати), бо так губляться клієнти без форми оплати або з погодинною; форма оплати обговорюється в повідомленнях, а погодинну теж можна домовити як фікс;
  - зняти **Entry Level** та **Intermediate**.
- Надіслати їй скрін саме галочок (країни тощо) на кожне пошукове слово (збережений пошук).
- Висновок для нас: приклади каверів від Claude більше не давати; лише підказки (бізнес клієнта, ключові слова, що показати), кавер Богдан пише сам, Claude тільки перекладає.
- 01.12 12:45 Kyiv: Богдан сказав «так» → усі 4 автоперевірки (:47, :17, :02, :32) переписано на режим «БЕЗ AI-КАВЕРІВ»: замість готового кавера — картка + ключові слова + підказки українською (хук, що показати, на що відповісти, питання в кінці). Кавер Богдан пише сам, Claude лише перекладає. Тип оплати в автопошуку не фільтрується.

## 01.12 13:30–15:36 — Самарина (голосові, скріни від Богдана 22:20)
- Погодинна ставка: дивитись фрилансерів своєї професії рівня початківця (Upwork → пошук талантів), їхню середню ціну, і ставити трохи нижче. Орієнтуватись на фрилансерів, не на клієнтів.
- Кавер надсилати їй РАЗОМ з вакансією — перевіряє ключові слова.
- Кавер pet rescue: «видно, що без AI», хук класний, лише скоротити. Замість «You can see my work here» → «You can see my PORTFOLIO here» (слово з вакансії). Замість «I have a couple of questions» → «Could you please clarify some DETAILS?» (теж слово з вакансії). Питання оформлювати з нового рядка, через тире або 1, 2, 3.
- ПРАВИЛО: у кавері повторювати слова саме з тексту вакансії.
- Клієнт pet rescue: 50 заявок, жодної не відкрив, але заходив 57 хв тому — ще дивиться.
- Фільтри: додати галочку 10–15 proposals (Upwork сортує за best match, не за чергою). Питала: країни не виставлені, тобто всі країни? — Богдану відповісти.
- Прислала приклади каверів: бізнес клієнта відомий (особистий зв'язок) і невідомий (одразу скіли + портфоліо + питання).
- Ринок ставок (пошук 01.12 22:25, WordPress/front-end): досвідчені 25–45$/год (UA 25–45), початківці ~10–15$ (напр. 2 jobs — $12). У Богдана $20 → варто 12–15$ до перших відгуків (рішення за Богданом).

## 01.12 22:45 — 5 пошуків за Самариною (Богдан зберігає в UI; API не вміє)
Фільтри: Web, Mobile & Software Dev; payment verified; proposals 0-4, 5-9, 10-14; БЕЗ рівня досвіду; БЕЗ типу оплати; країни не обмежені (усі); newest.
- website fix: https://www.upwork.com/nx/search/jobs/?q=website+fix&category2_uid=531770282580668418&payment_verified=1&proposals=0-4%2C5-9%2C10-14&sort=recency
- front end: https://www.upwork.com/nx/search/jobs/?q=front+end&category2_uid=531770282580668418&payment_verified=1&proposals=0-4%2C5-9%2C10-14&sort=recency
- wordpress: https://www.upwork.com/nx/search/jobs/?q=wordpress&category2_uid=531770282580668418&payment_verified=1&proposals=0-4%2C5-9%2C10-14&sort=recency
- landing page: https://www.upwork.com/nx/search/jobs/?q=landing+page&category2_uid=531770282580668418&payment_verified=1&proposals=0-4%2C5-9%2C10-14&sort=recency
- squarespace OR shopify OR webflow: https://www.upwork.com/nx/search/jobs/?q=squarespace+OR+shopify+OR+webflow&category2_uid=531770282580668418&payment_verified=1&proposals=0-4%2C5-9%2C10-14&sort=recency
- 01.12 23:42 Kyiv: Богдан «робимо як радиш» → усі 4 автоперевірки оновлено: proposals_max=50; 0–20 основна ціль; 20–50 лише свіжі ≤2 год + точно фронтенд + хороший клієнт (позначка «конкуренція 20–50»); 50+ пропуск (виняток ≤30 хв ідеальний збіг); hire rate ≥50%; підказки за Самариною (слова з вакансії, «You can see my portfolio here», «Could you please clarify some details?» + 1/2/3).
- 01.12 23:45 Kyiv: Богдан «шукай активно в робочий час США» → додано 4 тригери активного скану :09 (trig_01UwyQPmvNnYVwu8eGtyzMT3), :24 (trig_01Wa8DPDJhUr7E2vq7KzgTsZ), :39 (trig_01HaJ2NYU2TvXXa2GqdgpCHe), :54 (trig_01UVero3eEsqvLM5jLSTthWU), Kyiv 16:00–03:00; :02/:32 розширено до 03:00. Разом скан ~кожні 7–8 хв у робочий час США. Ручний скан 23:43: нічого нового (усе свіже вже 40+ заявок).

## Приклади каверів від Самариної (01.12 15:36, скріни з Telegram)
Два шаблони (її приклади з AI-відео, переносимо структуру на веб):
1. **Бізнес клієнта відомий** (напр. вертикальні драми): старт з чесного особистого зв'язку з нішею клієнта (1–2 речення, живо, з емоцією) → «I specialize in [слова з вакансії]. You can see my portfolio here: [лінк]» → інструменти списком (ключові слова з вакансії) → одне питання («Could you please send me a few examples of ... you like?») → відповіді на screening-питання теж особисті.
2. **Бізнес невідомий / загальна вакансія**: «Hi! Your job is a great fit for my skills - I specialize in [точні слова з вакансії].» → портфоліо-лінк(и) → інструменти → одне питання про приклади, що подобаються.
Спільне: коротко (4–6 абзаців по 1–2 речення), без розповіді про роки досвіду, без «Dear Hiring Manager», одне питання в кінці.

## Відкрите на 02.12 (Богдан 00:55)
- Встановити плагін Context7 (нагадування 02.12 10:52 Kyiv, trig_01HaMXjY4ybdGj6ZVcVo3m8z).
- Запропонувати Богдану покращення роботи Claude: аудит сайту клієнта Playwright перед кавером; Gmail як резерв для листів Upwork; 5 пошуків Самариної в UI + пуші; категорії профілю (прибрати AI Apps & Integration, Scripts & Utilities), Jarvis/MBO Leads у кінець портфоліо; React замість Mobile UI Design; підтвердити ставку $10/год.

## Прямий клієнт: TurbOil (02.12.2026)
- Контакт: Юлія, маркетолог TurbOil (Telegram). Сайт turboil.com.ua — WordPress, кастомна тема «turboil», мережа АЗК (Львів/область, Миколаїв).
- ТЗ (від Юлії 13:03): 1) головна лишається однією сторінкою, але кожен блок (карта, пальне, про нас, бізнес, контакти) має свій лінк; 2) програма лояльності — окрема сторінка (/loyalty/, /club/ вже є); 3) окремий розділ «Новини», кожна стаття — своя сторінка з лінком (зараз попап data-news-id); 4) PDF прямо файлом на сайт (не Google Drive), прикріплювати до сторінок/новин; 5) гнучкий шаблон сторінки під редактор, щоб Юлія сама робила сторінки.
- Оцінка 15–25 год. Ціна: Богдан «візьму скільки заплатять» — радимо все одно домовитись про суму/етапи до старту.
- Доступ: окремий адмін-користувач, робота на локальній копії (All-in-One WP Migration / Duplicator → LocalWP).
- 7.12: скіл Graphic Design замінено на HTML5 (20/20).
- 8.12 00:50: нове англійське портфоліо викладено на https://mbo-solutions.com/examples/en/ (3D-карусель демо, нові демо Ostra — меблі з 3D-кріслом, Strand — лендінг застосунку з 3D-айфоном; англ. скріншоти; без Fiverr і без шляху до Telegram, «All work» у демо веде на /examples/en/). Тепер у каверах можна давати це посилання (рядок «You can see my portfolio here: https://mbo-solutions.com/examples/en/»), для app-лендінгів — /examples/en/strand.html, для магазинів — /examples/en/ostra.html. Код: репо mbo-solutions, гілка злита в main.
- 8.12 23:45 Kyiv (Богдан «так»): опубліковано в портфоліо Upwork і поставлено першими: Ostra 2130412606769250304 (магазини/Shopify/сторінки товару), Strand 2130413103221620736 (лендінги, app/SaaS), Linden Row 2130412445085663232 (нерухомість, складні інтерактивні сайти). Далі LUMEX, MBO Solutions, GLOSSLAB, Dentavia, BLADE, WP fix, Mobile fix. У заявках можна додавати ці id до portfolio_project_ids за темою вакансії. Squarespace-роботи (2127196489619935232, 2127199917408841728) досі ЧЕРНЕТКИ — у заявки їх не додавати, поки не опубліковані.
