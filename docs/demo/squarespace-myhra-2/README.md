# Squarespace 7.1 practice examples 2: Custom CSS polish + responsive Code Block

Practice project, not a client. Done 2026-11-30. Follows `../squarespace-myhra/` (mobile layout fixes) and shows two different skills.

**How the screenshots were made.** Everything here was produced on the public Myhra template demo (myhra-demo.squarespace.com) in headless Chromium (Playwright). The CSS was injected in the browser with `addStyleTag`, and the Code Block HTML was inserted into the page DOM inside a `div.sqs-block.sqs-block-code > div.sqs-block-content` wrapper. Nothing was done inside a logged-in Squarespace editor. To make it a real case, paste the same files into your own trial site (see `STEPS-uk.md`) and retake the screenshots there.

## Example A: Custom CSS polish (`example-a-custom-css.css`)

One Custom CSS block, 8 commented groups. What was weak on the demo at 390 px and what the CSS does:

| Area | Before | After |
|---|---|---|
| Content buttons (mobile) | mixed sizes: heights 56 to 64 px, widths 121 to 244 px (145x56, 244x61, 172x61, 121x63, 122x64); square; bold fallback serif | one pill style, all 48 px high, 240 px wide (271 for the longest label), body font, uppercase with tracking |
| Burger tap target | 47x37 | 48x48 |
| Header (mobile) | scrolls away (position absolute, 84 px) | fixed, translucent with blur, 69 px |
| Mobile menu links | 33 px tall, only as wide as the word (84 to 130 px) | full-row targets 320x51 with hairline dividers; CTA button full width |
| Text links in paragraphs (mobile) | tap area 20 px high | 44 px high (inline padding, layout unchanged); thinner offset underline |
| Headings (mobile) | h2 34.2/44.5, h3 26.1/35.1, h4 18.0/25.0, h1 58.5/82.0 | fluid `clamp()` sizes: h2 31.2/35.9, h3 25.0/30.0, h1 42.9/47.2; h4 becomes a 13 px tracked eyebrow; `text-wrap: balance` |
| List section rhythm (mobile) | 20 px grid row gap, so a button is almost glued to the next item title | 56 px row gap |
| Content images | square corners | 14 px radius |

Horizontal scroll check with the CSS applied: `scrollWidth` = 390 at 390 px on home, about, services, coaching, contact, seasonal-recipes, and with the menu open; `scrollWidth` = 1440 at 1440 px on home, about, services, contact.

**Desktop changes (intended):** button shape/typography (height 56 to 48 px), link underline style, image corner radius, focus ring. Header, menu, heading scale, spacing and tap-area rules are inside `@media (max-width: 767px)` and do not touch desktop. Compare `before/a-desktop.jpg` and `after/a-desktop.jpg`.

**Selectors.** All generic 7.1 classes, no section ids, block ids or yui ids: `.sqs-block-button-element`, `.sqs-button-element--primary/secondary/tertiary`, `.sqs-system-button`, `.header`, `.header-announcement-bar-wrapper`, `.header-title-text`, `.header-burger-btn`, `.header-menu-nav-item`, `.header-menu-cta`, `.header-actions .btn`, `body.header--menu-open`, `.sqs-block-html`, `.sqs-block-image`, `.user-items-list-simple`, `h1`-`h4`, and the theme variable `--siteBackgroundColor`.

**Adapt on your own site:**
- Pill buttons, the 14 px radius and the uppercase eyebrow `h4` are style choices; change `999px`, `14px`, or delete group 3 / the `h4` line if the site should stay square.
- `min-width: 240px` for mobile buttons: lower it if a button sits in a narrow column.
- The `clamp()` numbers are tuned to this template's fonts (h2 was 34 px); re-tune for other fonts.
- If the site already uses the built-in "Fixed header" setting, delete the `.header { position: fixed }` line.
- `.user-items-list-simple` only exists if the page has a "Simple list" section; harmless otherwise.

**Honest notes / not verified:**
- The demo pages use classic (non Fluid Engine) sections: there is no `.fluid-engine` element anywhere on it. The CSS does not depend on either editor, but it was not tested on Fluid Engine sections.
- On the demo the button font (`anziano`) is not loaded, so "before" buttons show a bold fallback serif. On a site where the button font loads, the "before" buttons look better than here and the difference is smaller (shape, size and consistency still change).
- The Custom CSS panel compiles LESS. The file compiled cleanly with LESS 2.7.3 locally (no `min()`/`saturate()` or other LESS built-ins are used), but it was not pasted into the real panel.
- `color-mix()` and `text-wrap: balance` need a 2023+ browser; older ones just skip those lines.
- With the fixed header the first section keeps the top padding Squarespace calculated for the original 84 px header, so about 15 px more air above the first heading.
- Contact-form inputs and checkbox chips have hashed class names on the demo and were left alone (chips stay 30 px high).

## Example B: Code Block that overflows on phones, then fixed

- `example-b-code-block-before.html`: naive snippet: `<table width="640">` with fixed column widths, Arial, plus a 600x400 fixed-size embed placeholder.
- `example-b-code-block-after.html`: same content, CSS only (one `<style>` + markup, all classes prefixed `cb-`): fluid table that reflows into two-line rows under 640 px, `aspect-ratio` 3:2 wrapper for the embed (`max-width: 600px`), `font: inherit; color: inherit` and a real `h3` so it picks up the site typography, borders derived from `currentColor`.

Measured on the demo contact page (text column is 346 px wide at 390):

| | Before | After |
|---|---|---|
| `scrollWidth` at 390 px viewport | **679** | **390** |
| Sideways scroll distance (plain 390 px window) | 289 px | 0 |
| Table width / right edge | 640 / 679 | 312 / 351 |
| Embed box | 602x402, right edge 641 | 312x208 |
| Cell font | Arial | freight-text-pro (site body font) |
| `scrollWidth` at 1440 | 1440 | 1440 (table fills the 1089 px column, embed 600x400) |

With mobile emulation Chromium widens the layout viewport to 679 px (a phone lets you pan or zoom out); in a plain 390 px window the page scrolls 289 px sideways. Either way the last two table columns and the right part of the embed are off-screen.

**Adapt:** replace the table rows and the placeholder `div.cb-placeholder` with the real `<iframe src="...">` (remove its `width`/`height` attributes; change `aspect-ratio` if the embed is taller). The 640 px breakpoint is a viewport media query: if the Code Block sits in a narrow desktop column, raise it. The mobile row layout assumes exactly 4 columns (service, days, hours, price).

**Not verified:** the embed is a placeholder `div`, not a live third-party iframe. In a Fluid Engine section the block's grid cell has a set height; on the real site check the mobile layout and stretch the block if the stacked table is cut.

## Files
- `before-after-a1.png`: A, services list at 390: buttons, heading rhythm, sticky header.
- `before-after-a2.png`: A, mobile menu overlay.
- `before-after-b1.png`: B, Code Block at 390: cut-off table and embed vs fitted version.
- `before/`, `after/`: source screenshots. `a-mobile-*` and `b-mobile` are 390x670 crops at 2x; `a-mobile-menu` is a 390x670 viewport at 2x; `*-desktop` are 1440x900.
