# Third-party skills (MIT), copied 2026-11-30
- grill-me + grilling: https://github.com/mattpocock/skills (skills/productivity/), Matt Pocock
- ponytail: https://github.com/DietrichGebert/ponytail (skills/ponytail/SKILL.md only; hooks not installed), DietrichGebert
- planning-with-files: https://github.com/OthmanAdi/planning-with-files (skills/planning-with-files/, v3.29.3, without evals), Ahmad Adi. Its SKILL.md declares lifecycle hooks that run scripts/skill-hook.sh while the skill is active; scripts are local-only (no network).
To use in another session: copy these folders to ~/.claude/skills/ or open the session in this repo.
- upwork-proposal-writer: https://github.com/Adithya-13/upwork-proposal-skill (skills/upwork-proposal-writer), MIT, Adithya Firmansyah Putra. Patched: reads ~/.claude/upwork-profile.md (fallback docs/upwork-profile.md) instead of upwork-profile.json; owner's proposal-style rules in that file override. The companion upwork-profile-builder skill was not installed (the profile already exists).

# Added 2026-12-08 (owner request: "встановлюй ці всі скіли"); tests/fixtures pruned, no hooks in any of them
- unslop: https://github.com/heydamir/unslop (skills/unslop), CC-BY-4.0, Damir Sokolovsky. Removes the "AI look" from UI (purple gradients, glows, emoji, uneven spacing).
- ui-ux-pro-max: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (.claude/skills/ui-ux-pro-max only), MIT. Styles, palettes, font pairs, UX rules. Sibling skills (banner-design, brand, design, design-system, slides, ui-styling) not installed; banner/design scripts call paid image APIs only with their keys.
- diagram-design: https://github.com/cathrynlavery/diagram-design (skills/diagram-design, v2.6), MIT. scripts/report_issue.py can file a GitHub issue only with --submit and gh login.
- humanizer: https://github.com/blader/humanizer (v4.0.0), MIT. Rewrites AI-sounding prose.
- last30days: https://github.com/mvanhorn/last30days-skill (skills/last30days, v4.9.0), MIT. Research Reddit/HN/GitHub/Polymarket for the last 30 days (network); X/YouTube etc. need optional API keys.
- book-to-skill: https://github.com/virgiliojr94/book-to-skill, MIT. Turns a book/doc folder into a skill (local files).
- ponytail: updated SKILL.md to the latest (v5) from DietrichGebert/ponytail; added ponytail-review, ponytail-audit, ponytail-debt.
