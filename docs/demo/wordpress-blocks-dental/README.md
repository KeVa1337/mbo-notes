# WordPress block editor mobile layout fix, no page builder: practice case (Dentavia dental clinic)

**Practice site, not a paid client.** A fictional dental clinic page built on a local WordPress install on 2026-11-30 to show a
"mobile layout fix, before / after" on a site **without a page builder**: core Gutenberg blocks on the default block theme, fixed with
block settings plus one Additional CSS block. Texts come from the owner's own Dentavia demo; names, prices and the address are placeholders;
the two illustrations are self-made SVGs (`images/`). The mobile problems were staged on purpose with settings a non-developer
typically leaves behind (switched-off "Stack on mobile", menu overlay off, paddings typed in px, fixed-width HTML snippets).

Versions: WordPress 7.1.5 · theme Twenty Twenty-Five 1.5 · no plugins that affect the front end · PHP 8.3.6.
Page: 72 core blocks (Row, Navigation, Cover, Columns, Table, Media & Text, Custom HTML, Buttons, List), custom template with only a Content block.

## What was broken on a 390 px phone (BEFORE)
| # | Problem on the phone | Cause |
|---|---|---|
| 1 | Header is 298 px tall: the four menu links stand in a column, "Book a visit" is squeezed to one letter per line. | Navigation block: Overlay visibility = Off, so the links never collapse into a menu button; the header Row cannot wrap. |
| 2 | Only 250 px of the 390 px screen is used for content; sections are very tall. | Section paddings typed as custom px values (90 px top/bottom, 70 px left/right) that do not shrink on phones. |
| 3 | Hero is 788 px tall, the tooth illustration runs behind the text, "Book a checkup" breaks into two lines. | Cover block with a fixed 720 px minimum height, centred focal point, plus problem 2. |
| 4 | Four service cards stay in one row, about 47 px each: one letter per line, the section is 2249 px tall. | Columns block: "Stack on mobile" switched off. |
| 5 | Price table: four columns in 250 px, the Price column is hidden behind a sideways scroll inside the table. | A 4-column Table block has no mobile layout of its own. |
| 6 | Dentists: the picture is 125 px wide, the text is a narrow strip with words broken mid-word. | Media & Text block: "Stack on mobile" switched off. |
| 7 | **Sideways scroll of the whole page** (642 px wide on a 390 px screen): opening hours and map stick out; the form's dropdown and message field run off screen; fields are 38 px tall. | Custom HTML snippets with fixed widths: 560 px hours list and map box, 560 px select and textarea. |
| 8 | Footer: three text columns squeezed side by side. | Footer Row cannot wrap. |

## What was changed (AFTER)
Mobile only. Nothing was added, removed or reordered on the page.

### Block settings (old → new)
| Block | Sidebar path | Old | New |
|---|---|---|---|
| Navigation (header) | Settings → Overlay → Overlay visibility | Off | Mobile |
| Columns (service cards) | Settings → Stack on mobile | off | on |
| Media & Text (dentists) | Settings → Stack on mobile | off | on |
| Row (footer) | Styles → Layout → ⋮ → Wrapping | no wrap | wrap to multiple lines |
| Cover (hero) | Settings → Focal point | 50 % / 50 % | Left 20 % / Top 50 % |
| Cover + the 4 section Groups | Styles → Dimensions → Padding | 90 px vertical, 70 px horizontal (custom) | presets X-Large (vertical) and Large (horizontal) |
| Row (header) | Styles → Dimensions → Padding, horizontal | 70 px (custom) | preset Large |
| Row (footer) | Styles → Dimensions → Padding | 50 px vertical, 70 px horizontal (custom) | presets Regular and Large |
| Row (header), Cover, Table, Columns (contact) | Advanced → Additional CSS class(es) | empty | `dv-header`, `dv-hero`, `dv-prices`, `dv-contact` |

The theme's spacing presets are fluid: X-Large = `clamp(50px, 7vw, 90px)`, Large = `clamp(30px, 7vw, 70px)`, Regular = `clamp(30px, 5vw, 50px)`.
At 1440 px they give exactly 90 / 70 / 50 px, on a phone 50 / 30 / 30 px. The desktop px values of this practice page were chosen to
match the presets, which is why the swap is pixel-neutral; on a real site the nearest preset may move desktop by a few px.

### Additional CSS (`fix.css`, Appearance → Editor → Styles → ⋮ → Additional CSS)
Everything is inside media queries.
- `@media (max-width: 781px)` (the width where core Columns stack): hours list and map box become `width: 100%` with `aspect-ratio: 560 / 340`;
  form fields one per row, `width: 100%`, 48 px high, 16 px font (no zoom on focus in iOS Safari), full-width 52 px submit button;
  header button stays on one line, menu links sit closer.
- `@media (max-width: 599px)` (where the Navigation block shows the menu button): menu button moved next to "Book a visit" with a 44 px tap area;
  the Cover's fixed 720 px min-height is dropped (`!important`, because the editor writes it inline); the price table reflows so each row is a small card:
  name and price on the first line, details and time below, header row visually hidden but still read by screen readers.

Typography needed no fix: Twenty Twenty-Five has fluid typography switched on, so the custom px font sizes were already output as `clamp()`.

## Results
| Width | 320 | 360 | 390 | 430 | 600 | 768 |
|---|---|---|---|---|---|---|
| `scrollWidth` before | 642 | 642 | 642 | 642 | 642 | 768 |
| `scrollWidth` after | 320 | 360 | 390 | 430 | 600 | 768 |

- Page height on the 390 px phone: 7481 px → 5062 px. Header 298 → 85 px, hero 788 → 543 px, services 2249 → 1188 px.
- The mobile menu was opened and a link tapped in the emulated phone: the overlay opens, shows the four links, closes and scrolls to the section.
- **Desktop: 0 differing pixels.** Full-page screenshots at 1440 px before and after (headless Chromium 157, Playwright), same size 1440 × 3981,
  compared pixel by pixel (NumPy on the PNGs). `before/desktop-1440.jpg` and `after/desktop-1440.jpg` are JPEG copies of those two shots.

## Files
- `page-before.html`, `page-after.html`: block markup for the Code editor (Options ⋮ → Code editor). Image fields are empty; pick the files from `images/`
  in the Cover (`dentavia-hero.jpg`) and Media & Text (`dentavia-team.jpg`) blocks.
- `template-blank.html`: content of the custom page template (one Content block), so the theme's own header, page title and footer are not shown.
- `fix.css`: the Additional CSS. `STEPS-uk.md`: how to repeat the case by hand. `portfolio-item.md`: Upwork texts.
- `before/`, `after/`: desktop 1440 px, full mobile page (390 × 844 viewport, DPR 2), four mobile section crops each.
  The BEFORE mobile shots are cut to the 390 px a phone shows; the real page is 642 px wide and scrolls sideways.
- `before-after-1.png` (services), `-2.png` (price table), `-3.png` (map + form): 1000 × 750 portfolio images.
- `images/`: the two illustrations (JPG used on the page, SVG sources).

## How pasting was tested
The markup was generated by the block editor's own serializer (`wp.blocks.createBlock` + `wp.blocks.serialize` in wp-admin), not typed by hand.
Then an automated browser (Playwright) did what a person does: Pages → Add New → Code editor → paste the file → back to the Visual editor → Publish.
- `page-before.html`: 72 blocks, 0 invalid blocks, no "unexpected or invalid content" warnings, saved content identical to the file.
  Rendered on the clean theme it matches the BEFORE mobile page everywhere except the two not-yet-picked pictures (same 7481 px height, same 642 px scrollWidth).
- The same markup with the two image URLs filled in, pasted the same way: 0 differing pixels against the BEFORE screenshots, desktop and mobile.
- `page-after.html`: 72 blocks, 0 invalid, saved content identical to the file.

## Honest limits
- The BEFORE → AFTER block settings were applied by regenerating the markup with changed attributes, **not by clicking in the sidebar**. The option names
  in the table and in `STEPS-uk.md` were read from the real WordPress 7.1.5 editor by the automated browser (Overlay visibility, Stack on mobile, Use preset,
  Layout ⋮ → Wrapping, Additional CSS class(es), Styles ⋮ → Additional CSS, Template → Create new template). Not checked on screen: the exact label of the
  wrapping toggle, the Focal point fields, the preset names shown on the padding slider, and picking the images. A label may differ slightly.
- The custom template and the Additional CSS were written to the database by script (a `wp_template` post and the `css` field of the global styles),
  the same places the editor uses; creating them through the UI was not clicked through.
- Picking an image in an empty Cover block may change its overlay settings; `STEPS-uk.md` says what to check.
- The markup was produced by WordPress 7.1.5. Older versions may show "Attempt recovery" on some blocks (text alignment is stored differently there). Not tested.
- Custom HTML blocks with `<style>` and `<form>` need an administrator account on a single site (WordPress strips them for lower roles and on multisite).
- An earlier build with a default browser-styled `<select>` gave 935 differing desktop pixels (the dropdown's label drawn 1 px lower in Chromium as soon as
  any CSS font rule targeted the select, even inside a non-matching media query). The form snippet now styles its select itself (own arrow, explicit line-height) and the diff is 0.
- The opened mobile menu is the block's default white overlay; it was not restyled.
- Tablet: at 600–781 px the header fits in one row and nothing overflows, but that range was only measured, not designed; 782–1024 px is unchanged from BEFORE.
- Local stack was PHP's built-in server + SQLite (official "SQLite Database Integration" plugin), not MySQL. This does not affect the layout.
- Screenshots are Chromium phone emulation (390 × 844, DPR 2), not a physical phone. Safari on iOS was not tested.
- The contact form is plain HTML and sends nothing. The local site was a scratch build and is not kept; only the files in this folder are.
