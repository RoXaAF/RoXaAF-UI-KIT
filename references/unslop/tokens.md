# Tokens

Exact starting values for each pass. When the project already has a good system, keep its values and only fix how they are used.

## Team rules

- Brand colors in [../brand.md](../brand.md) win when they are recorded. The primary is the accent. Do not invent an accent from the product's world while that file is empty. Ask for the brand colors instead.
- Recorded display and body fonts win. The team pairs a display face for headings with a body face for UI text, plus at most a mono for figures. The playful type row from unslop is dropped. The team never uses a playful, colorful style.
- Soft corners and light shadows stay. Use the radius and shadow values below to do them with craft: radius by size, nested radius, no glows, no colored shadows.
- These ramps are for quiet surfaces. If the brand file records background and surface colors, use those. If it records only a primary, use the graphite ramp for surfaces and the primary as the accent. Landing pages may tint a ramp toward the world only after a person has confirmed the colors.
- Apps and dashboards keep surfaces neutral. A background that reads as orange, brown, blue, or green has gone too far. The world shows in the accent, the charts, and the moments.

## Spacing scale

4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128

- Inside a control: 4 to 12
- Between related items, like rows in a list: 2 to 8
- Between groups, like a label and its list or two cards: 12 to 24
- Between sections: 32 to 64, landing sections 80 to 128
- Row heights: 32 compact, 36 default, 40 to 44 touch
- Hero: 96 to 128 from the navigation to the headline on desktop, 48 to 64 on mobile

Everything sits on a 4px grid. Margins, paddings, gaps and fixed heights are multiples of 4, so 28 or 104 are fine even though they are not in the list. A 2px step is fine for nudges inside small controls, and an odd value that exactly centers something stays.

## App layout

- Sidebar 240 to 280 wide, content fluid with page padding 24 to 32, capped around 1440 to 1600.
- Top bar or page header 56 to 64 tall.
- Navigation rows 32 to 36, gap 2 to 4, section labels 24 above and 8 below.
- Card padding 20 to 24. Page edges 24 to 32. Compact panels and sidebars around 16.
- Stat cards in a row share one height, usually 3 or 4 compact cards per row on desktop, numbers only. They do not each repeat the same chart.
- The main chart spans at least two thirds of the content width and is 280 to 360 tall. A second data block next to it is a list or table, narrower, not another chart.

## Neutral ramps

For apps and dashboards use graphite, or a ramp just as grey, for every surface, unless the brand file records surface colors. For a landing page whose colors a person has confirmed, pick the ramp whose tint matches the world in the direction. Warm suits paper, wood, food, craft and anything human. Ink suits night, sky, water and anything technical. Keep saturation very low, so a surface never reads as a color on its own.

### Dark

| Role | Graphite | Warm | Ink |
| --- | --- | --- | --- |
| Deepest surface, like a sidebar | #0f0f10 | #12110f | #07080d |
| Page background | #141415 | #161513 | #0b0d14 |
| Card | #19191b | #1c1a18 | #11141c |
| Raised, like an active row or input | #232325 | #262421 | #1a1e28 |
| Hairline | primary text at 8% | primary text at 8% | primary text at 8% |
| Primary text | #ededed | #efe9de | #eef0f5 |
| Secondary text | #a1a1a6 | #aaa398 | #a3a9b8 |
| Muted text and icons | #85858b | #8a847a | #7a8296 |

### Light

| Role | Graphite | Warm | Ink |
| --- | --- | --- | --- |
| Page background | #fafafa | #f7f4ee | #f5f7fa |
| Card | #ffffff | #fdfbf7 | #ffffff |
| Raised, like an active row or input | #f4f4f5 | #efe9df | #eceff4 |
| Hairline | primary text at 8% | primary text at 8% | primary text at 8% |
| Primary text | #171717 | #1f1b16 | #111827 |
| Secondary text | #525252 | #5e554a | #4b5565 |
| Muted text and icons | #737373 | #7b7266 | #6b7487 |

Muted text is for meta and captions only and stays near 4.5 to 1 on its surface. Body text uses primary or secondary.

Semantic colors, toned to sit inside any ramp: positive #4cc38a on dark and #16a34a on light, negative #e5484d on dark and #dc2626 on light. They only carry meaning.

## Accent

- Keep a real brand color from [../brand.md](../brand.md). A violet to blue or any other hue-to-hue glow gradient is slop, not a brand color, unless the user says otherwise.
- Do not take an accent from the world while the brand file is empty. Ask.
- Text on the accent reaches 4.5 to 1 contrast. Darken the accent or use dark text when it does not. Accent used as text or ink on a light surface needs the same contrast, so use a darker shade of it there.
- The accent covers a few percent of the screen, like the primary action, the selection and one key figure.
- The team primary action uses the brand color when contrast allows. An off-white button is not the default.

## Buttons

- Hero buttons 44 to 48 tall, navigation buttons 32 to 36, padding 16 to 20 on the sides.
- Primary: the brand accent with text that reaches 4.5 to 1. If the brand file has no accent yet, ask. Do not substitute an off-white or invented fill.
- Secondary: the raised surface with a hairline, primary text.
- A soft top highlight like `inset 0 1px 0 rgba(255,255,255,0.12)` on dark buttons gives depth without a glow.
- Radius is the control radius, 8 to 10. Not a pill, and not a square corner against rounded neighbors.

## Type families

Pick by the audience vibe and the character in the direction. Keep fonts recorded in the brand file. All of these are free. One body family, one display partner for headings, and at most a mono for figures and meta.

| Audience and character | Body | Display for headings | Optional mono |
| --- | --- | --- | --- |
| Adults: calm, exact, content-first | Geist, Inter, IBM Plex Sans | Newsreader, Instrument Serif or Fraunces for large headlines only | Geist Mono, IBM Plex Mono, JetBrains Mono |
| Family or kids: soft, friendly, a little warm | Instrument Sans, DM Sans, Figtree | Instrument Serif or Newsreader for the hero headline only | a mono for figures |
| Teens: bold, direct, expressive | Geist or IBM Plex Sans | Fraunces or Newsreader for large headlines only | a mono for figures |

A display face belongs to large headings only, never to labels or buttons. There is no playful row. Space Grotesk and Bricolage Grotesque are not team defaults.

For Arabic, Persian, Urdu and Hebrew, the families and sizes are in [rtl.md](rtl.md). The letter spacing values below are for Latin only.

For Korean, Japanese and Chinese, the families, weights and line heights are in [cjk.md](cjk.md). The weights and line heights below are for Latin.

## Type scale

| Use | Size | Line height | Weight |
| --- | --- | --- | --- |
| Small labels, meta, counts | 12 | 16 | 400, mono welcome |
| Secondary text, captions | 13 to 14 | 20 | 400 |
| Body, nav items | 14 to 15 | 20 to 22 | 400 to 500 |
| Logo wordmark | 16 to 18 | 1 | 500 to 600 |
| Hero subhead | 18 to 20 | 28 to 30 | 400, secondary color, at most 36rem wide |
| Card figures | 28 to 32 | 1 | 500, tabular |
| Page title | 28 to 36 | 1.15 | 400 to 500 |
| Hero headline | 56 to 72 desktop, 36 to 44 mobile | 1.02 to 1.08 | 400 to 500 |

Letter spacing is 0 for anything under 16px, slightly positive like 0.01em is fine for small muted text. Display text from 40px can go to -0.02em, and from 56px to -0.03em.

Latin weights stay 400, 500, and at most 600 for rare emphasis. No 700 to 900 headings. Hierarchy comes from size and color, not from weight. No italic for emphasis. Sentence case. No negative letter spacing on small text. Numbers use `tabular-nums` and one format across the screen.

## Radius

| Element | Radius |
| --- | --- |
| Keycap, tag, small button | 4 to 6 |
| Row, input, button | 8 to 10 |
| Card | 12 to 16 |
| Panel or window | 14 to 20 |

Nested radius: inner = outer − padding, never below 4. A 16px card with 8px padding holds items with an 8px radius. Corners stay soft. Not everything is a pill.

## Icons

lucide, or the set the project already has. 16 or 18px, stroke 1.5, color of the muted or secondary text role, 8 to 10px gap to the label. One size and one stroke on the screen.

## Depth

- Dark: surface steps plus a hairline. An active row can carry `inset 0 1px 0 rgba(255,255,255,0.12)` as a top highlight. No drop shadow, except a soft neutral shadow on a window or object floating over an image.
- Light: `0 1px 2px rgba(0,0,0,0.05)` for small things, `0 8px 24px rgba(0,0,0,0.06)` for floating ones. Neutral only. No colored shadow and no glow.
- Borders are quiet hairlines, the text color of the ramp at 6 to 10% opacity.
- A gradient is allowed only as a small tone shift inside one neutral, like an active row going from #2b2b2b to #1f1f1f. Never from one hue to another.

## Motion

One easing curve for everything, `cubic-bezier(0.22, 1, 0.36, 1)`.

| Use | Duration |
| --- | --- |
| Hover, press, toggles | 120 to 180ms |
| Menus, popovers, tooltips | 160 to 220ms |
| Entrances, sheets, layout changes | 300 to 500ms |
| Stagger between items | 40 to 60ms, at most six items |

- Rise distance on enter: 6 to 12px. Press scale: 0.97 to 0.98.
- Transition color, background, border, opacity and transform only. Name them. Never `transition-all`.
- A check that draws in, a gentle hover, and a small press are the team's micro-interactions. Keep those. Do not add a hover scale on cards.

---

Adapted for the RoXaAF team-ui-taste skill. This is a modification of unslop. Changes are listed under **Team rules** in this file.

unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), https://github.com/heydamir/unslop.
Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/.
The licensed material is provided as-is, without warranties: https://creativecommons.org/licenses/by/4.0/legalcode.
Keep this credit in any further copy or adaptation.
