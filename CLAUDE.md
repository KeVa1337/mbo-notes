# Notes for Claude (owner: Bohdan Mudryk, MBO Solutions)

Private notes repo. Nothing here is deployed.

## Upwork
At the start of every session read `docs/upwork-handoff.md` (current status, searches, job filter, open tasks) and keep it updated when something changes.
For Upwork proposals use the `upwork-proposal-writer` skill. The owner's profile facts (stack, real outcome, portfolio links, rate, Connects) are in `docs/upwork-profile.md`. At the start of a session copy it to `~/.claude/upwork-profile.md` so the skill picks it up, and update both when the profile changes.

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
