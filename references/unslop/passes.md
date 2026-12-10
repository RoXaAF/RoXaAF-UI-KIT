# Direction and fix passes

Run these after the taste steps in the skill. Section 0 of the skill is unchanged and comes first. Exact values are in [tokens.md](tokens.md). Signs are in [signs.md](signs.md).

## Team rules

- The team's taste wins. Card-based sections, brand-led color, a display font plus a body font, soft corners, light neutral shadows on light themes, and the Apple, Notion, and Vercel feel all stay.
- Apply the craft in these passes to that taste: no row of equal identical cards, radius by size, no glows, no colored shadows, no hue gradients, no gradient text.
- Never a playful, colorful style. Do not use playful, clean, minimal, modern, sleek, or premium as direction words.
- Do not invent brand colors. If [../brand.md](../brand.md) is empty, ask.
- This skill does not include unslop's live-page snapshot script or story-video renderer. Do not look for those scripts. Audit and edit the UI you are building.
- When the request gave no UI context, the skill's section 0 is the only required question. Do not add a second stop if the user did not answer it. Write the direction from the session, then from the team defaults, and continue.
- When you are redesigning an existing screen and the user is present and has not said to proceed, show the audit and the five lines before a large change.

## How much to change

Read the audit before you plan.

- **Heavy slop.** Many signs across color, type, icons and copy. Run every pass below.
- **Light slop.** A screen that is mostly designed, with a few signs left. Fix only what the audit found. Take the direction from the existing brand. Keep the palette, type, layout and visual. Put bigger ideas in the report as suggestions.
- **No slop.** Say so, and suggest two or three small refinements at most, with exact values. Apply them only if the user agrees. Never change a good screen just to make it different.
- **New UI.** Follow the passes while you build, in this order. Do not rough in a sloppy screen and repair it afterwards.

Finish a pass across the whole screen before the next. Spacing comes first because everything else reads differently once the rhythm is right. Copy comes before type and layout because the length of the headline decides its size and where it sits. Visuals and motion come last because they should fit a screen that already works without them.

When you design something new, or nearly every line would change, plan the passes in order and write the screen once, with every pass applied.

## Direction

Before the passes, write five short lines. Derive them from what the product does, who it is for, and the audience vibe in the skill. Never from what is trending.

- **Product.** What it does and for whom, in one plain sentence.
- **Character.** Two or three concrete words. Family or kids: `soft, friendly, a little warm`. Teens: `bold, direct, expressive`. Adults: `calm, exact, content-first` or `dark, quiet, precise`. Playful, colorful, clean, minimal, modern, sleek and premium are not allowed. The adult vibe used to be worded "clean and minimal". Those words are banned here because they describe every template. The concrete words above are the same team feel.
- **World.** The place or material the product naturally belongs to. A note app lives near paper and ink, a monitoring tool near instruments and night shifts, a travel app near maps and window light. The world sets the moment and the signature. It does not invent colors while the brand file is empty.
- **Moments.** One or two places where the screen gets the brand accent, material and detail, chosen from what the product shows. A rendered card or device inside the preview, a chart whose accent marks the series that matters, an object from the world placed next to the content. Write what they are. This is the one bright element, not a colorful second palette.
- **Signature.** One small detail only this product would have, used consistently. A live status dot for a monitoring tool, keycaps for a developer tool, a route line for a delivery app. One detail, not five.

The examples only show the shape of an answer. Derive yours from the product in front of you.

If the product already has a real brand, a logo, a color or a typeface that is not slop, keep it and build the direction around it. A violet to blue gradient, sparkles and glow are slop even when they sit in the logo, so they do not count as brand unless the user says they do.

## 1. Spacing

- Everything sits on a 4px grid, as in [tokens.md](tokens.md).
- Same kind of thing, same size. All rows in a list share one height and one gap. Cards in one row share one padding. They do not have to share one width.
- Space shows grouping. Space inside a group is smaller than space between groups, so a list reads as one block and sections read as separate ones.
- Things line up. Icons sit in one column, labels start on one line, numbers align right in one column. Nothing is nudged off the line with a stray translate or odd margin.
- Padding follows density. Compact panels and sidebars around 16, cards 20 to 24, page edges 24 to 32.
- Navigation is the densest part of an app. Rows are 32 to 36 tall with 2 to 4 between them, icons in one column, labels on one line. A section label sits closer to its own items than to the section above it, like 24 above and 8 below. Measure the sidebar after the pass.
- Remove one-off values that break the rhythm, like `mt-[13px]` or `py-[11px]`, and replace them with steps from the scale.

## 2. Color

- Use recorded brand colors. The primary is the accent and it is rare. Background, raised surfaces, borders and text come from the recorded surfaces, or from one neutral ramp in [tokens.md](tokens.md) when surfaces are not recorded.
- In apps and dashboards the surfaces stay neutral. People look at them for hours and the content has to carry the color. The world shows in the accent, the charts and the moments, not in the surfaces.
- Three text roles: primary, secondary and muted. Not ten slightly different lavenders.
- In the chrome, one accent. It marks the primary action, the selection or the one number that matters.
- The moments from the direction are the exception. Color there is the brand accent, a rendered object with real materials, or a chart. Several hues only when a chart must tell series apart, and even then one leads and the rest are quiet. No playful, colorful palette.
- Accent with text on it reaches 4.5 to 1 contrast. If it does not, darken it or put dark text on it.
- Semantic colors only carry meaning, like green for a good change and red for an error, and they are toned down to sit inside the palette.
- Remove hue gradients on surfaces, gradient text, colored glows and colored shadows, radial color washes and blobs behind content, and neon borders.
- Borders are quiet hairlines, the text color at 6 to 10% opacity.
- On dark themes depth comes from surface steps and hairlines, not from shadows. A window or object floating over an image may keep a soft neutral shadow. On light themes shadows are the light neutral values in the tokens.
- A gradient is allowed only as a small tone shift inside one neutral. Never from one hue to another.

## 3. Icons

- Every emoji used as an icon or as decoration in a label becomes a line icon from one set. Use the set the project already has, otherwise lucide.
- One size and one stroke everywhere, 16 or 18px with a 1.5 stroke.
- Icons take the color of their text role, usually secondary or muted. They never get their own colors.
- The icon box has the same width in every row and the gap to the label is fixed, 8 or 10, so labels align.
- Drop icons that add nothing, like an emoji in every card title or before every section label. Categories that need color get a small status dot.

## 4. Copy

- Headlines say what the product does for whom, in plain words, so they could not fit another product. Use the facts already on the page and do not invent new ones.
- No exclamation marks in interface text, and never `!!`.
- No greeting headlines like `Welcome back, Damir! 👋`. The title names the context, like the page name or the period, for example `October 2026`.
- Short labels. `Search`, not `Search anything...`.
- A change says what it compares to, like `+12% vs last month` or `3 fewer vs last month`.
- Headlines, subheads, labels, buttons and captions end without a period. Only paragraphs of several sentences keep their periods.
- No hype words like supercharge, seamless, unlock, magic, revolutionize or game-changing, and no `AI-powered` on everything.
- Claims that cannot be checked, like `Loved by 10,000+ teams` or `10x faster`, become quiet and specific if the user confirms they are real, and are removed otherwise. Ask, and list them in the report.
- Mock data looks real, with plausible numbers and names, never `[X]` or `123,456`.
- Badges like `PRO`, `New ✨` or `Beta 🚀` go away unless the product really needs them, and then they are quiet text.

## 5. Type

- Use the team's pair: a display font for headings and a body font for UI text. Keep fonts recorded in the brand file. If none are recorded, pick one body and one display from the table in [tokens.md](tokens.md) that fits the audience, and ask to record them. At most one mono for figures and meta. No third decorative family, and no playful family.
- A few sizes from the scale and Latin weights 400 and 500, with 600 at most for rare emphasis. No 700 to 900 Latin headings, no gradient text. Korean, Japanese and Chinese follow [cjk.md](cjk.md).
- Hierarchy comes from size and color, not from weight.
- Sentence case everywhere. Labels like `NAVIGATION` or `PAID THIS MONTH` with wide tracking become `Navigation` and `Paid this month`.
- Small text never gets negative letter spacing. Tight tracking is only for large display text.
- Numbers use `tabular-nums` and one format across the screen. If one figure is `$48,210`, the next is not `$124,860.40`.
- No italic for emphasis.

## 6. Layout

- Keep the sections and their order. Inside a section, alignment and proportions may change when that makes the screen clearer.
- Build the page from card-based sections. Cards in a row share padding, not an identical width and an identical layout. Give the grid a rhythm.
- Apps and dashboards keep real app proportions. The shell fills the viewport, a sidebar of 240 to 280 and fluid content, usually capped around 1440 to 1600 wide, and the page is as long as its content. Never shrink an app into a narrow centered column. If the original was drawn as a small window on a backdrop, keep it visibly a window, with its frame and backdrop, and still give it desktop proportions inside.
- Prefer a hero from the team's components: an asymmetric split, text on one side and the visual at least half the width, or text over a large product view. Everything stacked and centered is the template default. Keep it only for a short hero with no visual.
- A generated scene that fills the hero is optional, and only as [visuals.md](visuals.md) allows. In that case the subject sits on one side and the headline sits on the calm empty part of the same image.
- In a split, center the text block vertically against the visual, so neither side leaves a big empty corner. If the visual is much taller, shorten it instead of pushing the text down. Prefer one solid visual over floating cards and devices next to the text. The spacing from the navigation to the headline applies to stacked heroes. A split hero is centered instead.
- Long headlines align left. Centered text works for one or two short lines.
- One primary action and at most one secondary action next to it. Anything else moves out of the hero.
- Navigation stays quiet. Logo, the existing links, one button. Log in is a quiet text link next to it, not a second button. On small screens the links collapse into one menu button.
- Compose the first screen as a whole. The hero fills the viewport height without a dead empty band. If the content is shorter, center it or let the product view start low and run past the bottom edge.
- On small screens everything stacks in reading order, the headline drops to the mobile size from the tokens and the visual comes after the actions. A dense preview gets simpler on mobile, with fewer rows and columns, instead of being zoomed down. No text in it goes below 11px.

## 7. Details

- Nested radius. An inner radius equals the outer radius minus the padding between them, never less than 4. Controls 8 to 10, cards 12 to 16, panels 14 to 20. Corners stay soft. Not everything is a pill.
- Buttons share the control radius. No square corners against rounded neighbors.
- Table row states read apart. Header, value in use, selection and keyboard focus are each recognizable.
- Counts and meta become quiet text, often mono and muted, instead of glowing pills.
- Keyboard shortcuts become small keycaps.
- Charts sit on a muted grid with muted mono labels. No rainbow bars inside one series, no glowing bars, no uppercase day labels. If the chart is placeholder noise, replace it with data that tells something real.
- Charts have a hierarchy, like text. One main chart is clearly the biggest thing on the screen. Anything else that shows data is smaller and different in kind, like a ranked list with thin bars or a short table, never a second chart of the same size.
- One accent per chart. The thing that matters gets the brand accent, and everything else sits in neutral steps. Several hues only when the chart really has to tell series apart, and even then one leads.
- Stat cards are numbers. A label, a big figure and a change with what it compares to. No sparklines, tallies, mini bars or icons added to fill them. A card can hold a real looking object when it is the very thing its number counts.
- Vary the sizes. Equal cards with the same kind of content read as a template. Keep the cards, and give the row a rhythm, like three or four compact stats above one wide chart, or a wide chart next to a narrow list.
- Pick the chart type for the data. A trend is a line, a comparison is bars, a share is one stacked bar or a list with bars, a single goal is a progress bar.
- The active state is a small surface step with a hairline highlight, not a gradient with a glow.
- Hover and focus states exist and stay inside the palette. A visible focus ring for keyboard users.
- The logo is the product name in the body or display family, plus a simple mark if there is one. No gradient wordmark and no sparkle tile.
- The signature detail from the direction appears where it belongs and nowhere else.

## 8. Visuals

- Decorative filler goes. Glossy blobs, orbs, nebulas, floating cubes, glowing grids, holographic brains and robots say nothing about the product.
- A landing hero shows something true, built first from the team's components.
- Dashboards and app screens almost never need generated images.
- Generate images only for empty states, onboarding and marketing moments, or when the user asks.
- The product view carries a moment, not just a plain card. These are kinds of objects, so using one that fits is fine.
- Before this pass, read [visuals.md](visuals.md) and look at [refs.md](refs.md).

## 9. Motion

- Remove motion that loops for no reason, like `animate-pulse` or `animate-ping` on things that are not live, shimmer on headings, breathing glows, floating elements and parallax.
- Remove `transition-all`, bouncy springs, `hover:scale` on cards and anything that moves more than a few pixels on hover.
- Keep motion that explains something. The team keeps small micro-interactions: a check that draws in, a hover that changes color or surface, a press that scales down to 0.97 or 0.98, a menu that fades and rises a few pixels, a changed number that tweens.
- Transition color, background, border, opacity and transform, and name them. Never animate width, height, top, left, margins or large blurs.
- One easing curve and a few durations across the screen, from the tokens. Short for feedback, a little longer for things that enter.
- At most one entrance on load, a short fade and rise for the main content with a small stagger. Not every card flying in from a different side.

## Do not

- Do not rename the product, even when the name has AI in it. Keep a real logo as it is. When the logo itself is slop, like an emoji or a sparkle in a gradient tile, redraw it flat: the wordmark alone in the type, or a simple glyph from the product's idea in one solid color. Never a glossy or gradient ball, a glow or a gradient tile.
- Do not change what the product is. Keep its features, content and the order of sections unless the user asks for more. Placeholder content that means nothing may be replaced with content that does.
- Do not replace removed decoration with new decoration, and do not swap one trend for another like glass, grain, noise, neon or a bento grid of identical cards.
- Do not invent features, claims, data or brand colors.
- Do not fall back to a generic template. The direction chooses the moment, the signature and the copy. The team taste chooses the cards, the brand color, the type pair and the feel.
- Do not use a playful, colorful style to avoid looking generic.

## Script rules

If the screen is Arabic, Persian, Urdu or Hebrew, or should be, read [rtl.md](rtl.md) before these passes. If it is Korean, Japanese or Chinese, read [cjk.md](cjk.md) first. Those rules win where they differ from the Latin passes. The team taste in the skill still wins on cards, brand color, the display and body pair, and the ban on a playful, colorful style.

---

Adapted for the RoXaAF team-ui-taste skill. This is a modification of unslop. The direction, the nine passes, the do-not list, and the heavy, light, and no-slop decision come from unslop's skill. The story-video and snapshot steps are not included. Changes are listed under **Team rules** in this file.

unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), https://github.com/heydamir/unslop.
Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/.
The licensed material is provided as-is, without warranties: https://creativecommons.org/licenses/by/4.0/legalcode.
Keep this credit in any further copy or adaptation.
