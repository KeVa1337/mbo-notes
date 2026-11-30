# WordPress + Elementor mobile layout fix — practice case (Blade barbershop)

**Practice site, not a client.** A fictional barbershop landing page built on a local WordPress install on 2026-11-30 to show a
"mobile layout fix, before / after" on Elementor (free). Texts come from the owner's own BLADE demo; the two illustrations are
self-made SVGs (`images/`). The mobile problems were staged on purpose with settings a non-developer typically leaves behind
(desktop-only font sizes, paddings, "No Wrap" rows, a negative margin, fixed image heights).

Versions: WordPress 7.1.5 · Elementor 4.4.2 (free, no Pro) · Hello Elementor 3.5.2 · PHP 8.3.6.
Page: Elementor containers, page layout "Elementor Canvas", fonts Oswald + Inter (Google Fonts via Elementor).

## What was broken on a 390 px phone (BEFORE)
1. **Header** – logo, menu and button forced into one row ("No Wrap"): the menu wraps into four lines and overlaps the logo, "Book now" is squashed into two lines.
2. **Hero** – 112 px desktop heading fills the whole screen (four lines), 110 px / 64 px desktop paddings and a 780 px min-height leave empty gaps; the three stats stack into a tall column.
3. **Sideways scroll** – the page is 400 px wide on a 390 px screen, because the titles and prices of the squeezed service cards stick out past the right edge of the last card.
4. **Services** – four cards stay in one row ("No Wrap"), ~70 px wide each: titles and prices are cut off, descriptions break one word per line.
5. **About** – the 600 px fixed image height crops the picture to a tall strip; the text card keeps its desktop −120 px left margin, so it slides off the left edge and leaves a dead column on the right.
6. **Club CTA** – 160 px paddings + 640 px min-height (a full empty screen), 88 px heading in four lines, button squeezed by 90 px side padding.
7. **Footer** – three columns squeezed in one row, text breaking every two words.

## What was changed (AFTER)
Mobile only. 78 Elementor **Mobile** values on 49 elements (set in Responsive Mode; desktop values untouched) + 3 CSS rules in `fix.css`.
Nothing was added, removed or reordered in the page structure. Result: no sideways scroll, page height on the phone 6518 px → 3890 px.

| Section | Element (Navigator name) | Type | Panel path | Desktop value (was used on mobile) | New Mobile value |
|---|---|---|---|---|---|
| Header | Header | container | Layout → Items → Wrap | No Wrap | Wrap |
| Header | Header | container | Advanced → Layout → Padding | 22 / 64 / 22 / 64 px (top / right / bottom / left) | 16 / 20 / 16 / 20 px (top / right / bottom / left) |
| Header | Header | container | Layout → Items → Gaps | 20 px (default) | 14 px |
| Header | Logo | heading | Style → Typography → Size | 30 px | 26 px |
| Header | Menu | icon-list | Advanced → Layout → Width | Default | Full Width (100%) |
| Header | Menu | icon-list | Advanced → Layout → Order | Default | End |
| Header | Menu | icon-list | Style → List → Alignment | Default | Center |
| Header | Menu | icon-list | Style → List → Space Between | 40 px | 22 px |
| Header | Menu | icon-list | Style → Text → Typography → Size | 15 px | 13 px |
| Header | Menu | icon-list | Style → Text → Typography → Letter Spacing | 2 px | 1.5 px |
| Header | Header button | button | Style → Button → Padding | 14 / 28 / 14 / 28 px (top / right / bottom / left) | 12 / 20 / 12 / 20 px (top / right / bottom / left) |
| Header | Header button | button | Style → Typography → Size | 16 px | 14 px |
| Hero | Hero | container | Layout → Container → Min Height | 780 px | 0 px |
| Hero | Hero | container | Advanced → Layout → Padding | 110 / 64 / 110 / 64 px (top / right / bottom / left) | 40 / 20 / 56 / 20 px (top / right / bottom / left) |
| Hero | Hero | container | Layout → Items → Gaps | 64 px | 36 px |
| Hero | Hero text column | container | Layout → Items → Gaps | 28 px | 20 px |
| Hero | Hero eyebrow | heading | Style → Typography → Size | 14 px | 12 px |
| Hero | Hero eyebrow | heading | Style → Typography → Letter Spacing | 4 px | 2.5 px |
| Hero | Hero heading | heading | Style → Typography → Size | 112 px | 56 px |
| Hero | Hero text | text-editor | Style → Typography → Size | 19 px | 17 px |
| Hero | Hero text | text-editor | Advanced → Layout → Width | Custom, 560 px | Full Width (100%) |
| Hero | Hero stats row | container | Layout → Items → Wrap | default (Wrap on mobile) | No Wrap |
| Hero | Hero stats row | container | Layout → Items → Gaps | 32 px | 16 px |
| Hero | Hero stats row | container | Advanced → Layout → Margin | 20 / 0 / 0 / 0 px (top / right / bottom / left) | 8 / 0 / 0 / 0 px (top / right / bottom / left) |
| Hero | Hero stats row | container | Advanced → Layout → Padding | 28 / 0 / 0 / 0 px (top / right / bottom / left) | 20 / 0 / 0 / 0 px (top / right / bottom / left) |
| Hero | Stat 1 | container | Layout → Container → Width | 100% on mobile (Elementor ignores the desktop 33.33 % on phones) | 24 % |
| Hero | Stat 1 number | heading | Style → Typography → Size | 40 px | 30 px |
| Hero | Stat 1 label | text-editor | Style → Typography → Size | 14 px | 13 px |
| Hero | Stat 2 | container | Layout → Container → Width | 100% on mobile (Elementor ignores the desktop 33.33 % on phones) | 32 % |
| Hero | Stat 2 number | heading | Style → Typography → Size | 40 px | 30 px |
| Hero | Stat 2 label | text-editor | Style → Typography → Size | 14 px | 13 px |
| Hero | Stat 3 | container | Layout → Container → Width | 100% on mobile (Elementor ignores the desktop 33.33 % on phones) | 44 % |
| Hero | Stat 3 number | heading | Style → Typography → Size | 40 px | 30 px |
| Hero | Stat 3 label | text-editor | Style → Typography → Size | 14 px | 13 px |
| Hero | Hero image | image | Style → Image → Height | 620 px | 430 px |
| Services | Services | container | Advanced → Layout → Padding | 120 / 24 / 120 / 24 px (top / right / bottom / left) | 56 / 20 / 56 / 20 px (top / right / bottom / left) |
| Services | Services | container | Layout → Items → Gaps | 24 px | 16 px |
| Services | Services heading | heading | Style → Typography → Size | 68 px | 40 px |
| Services | Services text | text-editor | Style → Typography → Size | 18 px | 16 px |
| Services | Services text | text-editor | Advanced → Layout → Width | Custom, 620 px | Full Width (100%) |
| Services | Service cards row | container | Layout → Items → Direction | Row (horizontal) | Column (vertical) |
| Services | Service cards row | container | Layout → Items → Gaps | 24 px | 12 px |
| Services | Service cards row | container | Advanced → Layout → Margin | 32 / 0 / 0 / 0 px (top / right / bottom / left) | 12 / 0 / 0 / 0 px (top / right / bottom / left) |
| Services | Service card 1 | container | Advanced → Layout → Padding | 36 / 32 / 36 / 32 px (top / right / bottom / left) | 22 px |
| Services | Card 1 title | heading | Style → Typography → Size | 26 px | 22 px |
| Services | Card 1 price | heading | Style → Typography → Size | 44 px | 32 px |
| Services | Service card 2 | container | Advanced → Layout → Padding | 36 / 32 / 36 / 32 px (top / right / bottom / left) | 22 px |
| Services | Card 2 title | heading | Style → Typography → Size | 26 px | 22 px |
| Services | Card 2 price | heading | Style → Typography → Size | 44 px | 32 px |
| Services | Service card 3 | container | Advanced → Layout → Padding | 36 / 32 / 36 / 32 px (top / right / bottom / left) | 22 px |
| Services | Card 3 title | heading | Style → Typography → Size | 26 px | 22 px |
| Services | Card 3 price | heading | Style → Typography → Size | 44 px | 32 px |
| Services | Service card 4 | container | Advanced → Layout → Padding | 36 / 32 / 36 / 32 px (top / right / bottom / left) | 22 px |
| Services | Card 4 title | heading | Style → Typography → Size | 26 px | 22 px |
| Services | Card 4 price | heading | Style → Typography → Size | 44 px | 32 px |
| About | About | container | Advanced → Layout → Padding | 120 / 64 / 120 / 64 px (top / right / bottom / left) | 56 / 20 / 56 / 20 px (top / right / bottom / left) |
| About | About | container | Layout → Items → Gaps | 0 px | 0 px |
| About | About image | image | Style → Image → Height | 600 px | 250 px |
| About | About text card | container | Advanced → Layout → Margin | 0 / 0 / 0 / -120 px (top / right / bottom / left) | 0 px |
| About | About text card | container | Advanced → Layout → Padding | 64 px | 28 / 24 / 32 / 24 px (top / right / bottom / left) |
| About | About text card | container | Layout → Items → Gaps | 22 px | 16 px |
| About | About heading | heading | Style → Typography → Size | 56 px | 34 px |
| About | About text | text-editor | Style → Typography → Size | 17 px | 16 px |
| Club CTA | Club CTA | container | Layout → Container → Min Height | 640 px | 0 px |
| Club CTA | Club CTA | container | Advanced → Layout → Padding | 160 / 64 / 160 / 64 px (top / right / bottom / left) | 64 / 20 / 64 / 20 px (top / right / bottom / left) |
| Club CTA | Club CTA | container | Layout → Items → Gaps | 28 px | 20 px |
| Club CTA | CTA heading | heading | Style → Typography → Size | 88 px | 44 px |
| Club CTA | CTA text | text-editor | Style → Typography → Size | 19 px | 17 px |
| Club CTA | CTA text | text-editor | Advanced → Layout → Width | Custom, 640 px | Full Width (100%) |
| Club CTA | CTA button | button | Style → Button → Padding | 22 / 90 / 22 / 90 px (top / right / bottom / left) | 18 / 40 / 18 / 40 px (top / right / bottom / left) |
| Footer | Footer | container | Layout → Items → Direction | Row (horizontal) | Column (vertical) |
| Footer | Footer | container | Layout → Items → Gaps | 40 px | 18 px |
| Footer | Footer | container | Advanced → Layout → Padding | 48 / 64 / 48 / 64 px (top / right / bottom / left) | 36 / 20 / 36 / 20 px (top / right / bottom / left) |
| Footer | Footer logo | heading | Advanced → Layout → Width | Custom, 30 % | Full Width (100%) |
| Footer | Footer logo | heading | Style → Alignment | Default (left) | Center |
| Footer | Footer hours | text-editor | Advanced → Layout → Width | Custom, 40 % | Full Width (100%) |
| Footer | Footer note | text-editor | Advanced → Layout → Width | Custom, 30 % | Full Width (100%) |
| Footer | Footer note | text-editor | Style → Alignment | Right | Center |

"Element" is the name shown in Elementor's Navigator (stored in the JSON as `_title`). Container widths: Elementor does not inherit a desktop
container width on phones, so the stats had silently become 100% wide; the Mobile widths above put them back in one row.

### Additional CSS (`fix.css`, Appearance → Customize → Additional CSS)
Only what the free editor has no control for, all inside `@media (max-width: 767px)`:
- taller tap targets for the header menu links (Icon List has no link padding control);
- `white-space: nowrap` on the header button (needed on 320 px phones);
- `text-wrap: balance` on headings (no lonely last word).

## How desktop was verified
Full-page screenshots at 1440 px (headless Chromium, Playwright) before and after, compared pixel by pixel with Pillow
(`ImageChops.difference`): **0 differing pixels**, same size 1440 × 3369. `before/desktop-1440.jpg` and `after/desktop-1440.jpg` are those two shots.
After the fix `scrollWidth` equals the viewport at 320, 360, 390, 430 and 767 px.

## Files
- `before/`, `after/` – 1440 px desktop, full 390 × 844 @2x mobile page, four mobile section crops each.
- `before-after-1.png` (header + hero), `-2.png` (services), `-3.png` (about) – 1000 × 750 portfolio images.
- `elementor-page-before.json` – the BEFORE page in Elementor's template format (Templates → Saved Templates → Import Templates).
- `images/` – the two illustrations; the JSON has empty image fields, pick these files in the "Hero image" and "About image" widgets after import.
- `fix.css`, `STEPS-uk.md` (how to repeat it by hand), `portfolio-item.md` (Upwork texts).

## Honest limits
- The page and the fix were produced by writing `_elementor_data` (the JSON Elementor stores) with a script, and rendered by Elementor on the front end.
  **The Elementor editor UI was never opened.** The setting keys are the ones the editor's Responsive Mode writes, and the panel paths in the table and in
  `STEPS-uk.md` were taken from the control labels in the Elementor 4.4.2 source, but they were not clicked through by hand. A label or position may differ slightly.
- Import was tested through Elementor's own code (`Source_Local::import_template()`, the function behind the Import Templates form) from the command line,
  not by uploading in wp-admin. The exported template re-imported and rendered pixel-identical to the BEFORE page (desktop and mobile). The shipped file
  (same export with the two local image URLs blanked) also imported: 64 elements, renders without the two pictures until they are chosen.
- Local stack was PHP's built-in server + SQLite (official "SQLite Database Integration" plugin), not MySQL. This does not affect the layout.
- Screenshots are Chromium phone emulation (390 × 844, DPR 2), not a physical phone. Safari on iOS was not tested.
- Tablet (768–1024 px) was out of scope and is unchanged; at 768 px the header is still tight (the button label wraps).
- The local site was a scratch build and is not kept; only the files in this folder are.
