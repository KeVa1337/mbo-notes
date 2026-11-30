# Third-party skills (MIT), copied 2026-11-30
- grill-me + grilling: https://github.com/mattpocock/skills (skills/productivity/), Matt Pocock
- ponytail: https://github.com/DietrichGebert/ponytail (skills/ponytail/SKILL.md only; hooks not installed), DietrichGebert
- planning-with-files: https://github.com/OthmanAdi/planning-with-files (skills/planning-with-files/, v3.29.3, without evals), Ahmad Adi. Its SKILL.md declares lifecycle hooks that run scripts/skill-hook.sh while the skill is active; scripts are local-only (no network).
To use in another session: copy these folders to ~/.claude/skills/ or open the session in this repo.
- upwork-proposal-writer: https://github.com/Adithya-13/upwork-proposal-skill (skills/upwork-proposal-writer), MIT, Adithya Firmansyah Putra. Patched: reads ~/.claude/upwork-profile.md (fallback docs/upwork-profile.md) instead of upwork-profile.json; owner's proposal-style rules in that file override. The companion upwork-profile-builder skill was not installed (the profile already exists).
