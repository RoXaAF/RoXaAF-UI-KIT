---
name: team-ui-taste
description: Use this when designing or building any UI for the team (screens, components, landing pages, app flows) so it follows the team's shared design taste, starts from the team's curated component libraries and inspiration sites, and does not ship sloppy, AI-looking UI.
---

# Team UI Taste

The team's shared UI library. Use it whenever you design, build, or review an interface, so every screen looks like it came from the same team and does not look like generic AI output.

Anti-slop criteria in [references/unslop/README.md](references/unslop/README.md) are adapted from unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit, the license, and the warranty notice are in [references/unslop/NOTICE.md](references/unslop/NOTICE.md). Where those notes differ from this skill, follow this skill.

## 0. Work out the user's taste first

Before designing, figure out what kind of UI the user wants and what taste to follow. Use this order:

1. **The request itself.** If the user says what type of UI it is or describes a style (audience, vibe, colors, references), use that.
2. **Ask.** If the request gives no context about the type of UI, ask the user a short taste question before designing. Cover:
   - Who it's for: family or kids, teens, or adults.
   - The vibe they want (see the audience table below).
   - Any colors, references, or sites they like.
   Then pick the closest match from the team's sources in [references/libraries.md](references/libraries.md) and design toward that.
3. **Fall back to the session.** If the user doesn't answer the taste question, use any preferences mentioned earlier in the session where this skill was called.
4. **Fall back to the team defaults.** If neither the request nor the session gives any taste, use the team's rules in this skill.

Whatever the source, never use a playful, colorful style.

## 1. Set the vibe from the audience

| Audience | Vibe |
| --- | --- |
| Family or kids products | Soft and friendly |
| Teen products | Bold and expressive |
| Adult products | Calm, exact, and content-first, or dark with quiet surfaces |

- Never use a playful, colorful style. Soft and friendly means warm neutrals and a gentle radius. Bold and expressive means direct type and a strong accent. Neither means a colorful palette.
- If the audience isn't clear, follow section 0.
- The adult row used to say "clean and minimal, or dark and polished." unslop bans *clean*, *minimal*, *modern*, *sleek*, and *premium* as direction words, because they fit every template, and it allows *playful*, which this team does not. The adult row now uses concrete words for the same Apple, Notion, and Vercel feel. Do not put the banned words, or playful, in a direction.

## 2. Core style rules (all audiences)

- **Layout:** build pages from card-based sections. Do not use a row of equal, identical cards. Vary width and content so the section has a rhythm.
- **Color:** brand-led. Use the brand colors in [references/brand.md](references/brand.md). The brand primary is the accent and stays rare. Surfaces stay on the recorded brand surfaces, or on a quiet neutral ramp when only a primary is recorded. If none are recorded yet, ask for them instead of inventing a palette.
- **Typography:** pair a display font for headings with a readable body font. For Latin, weights stay 400 to 600. Hierarchy comes from size and color.
- **Shape and depth:** soft rounded corners, with the radius chosen by size, and light, subtle, neutral shadows on light themes. No glows and no colored shadows. Dark themes use surface steps and hairlines. Exact values are in [references/unslop/tokens.md](references/unslop/tokens.md).
- **Overall feel:** calm, precise, and content-first, in the spirit of Apple, Notion, and Vercel.
- **One bright element:** each screen has one crafted moment that carries the brand accent. Chrome around it stays quiet. That moment is not a second, colorful palette.
- **Motion:** small, purposeful micro-interactions (checks that draw in, gentle hover and press feedback). No looping pulses, bouncy springs, or hover-scale on cards.

## 3. Start from real components, not generic layouts

The team prefers to use ready-made UI components and take inspiration from other sites instead of generating average-looking UI.

1. Identify the pieces you need (hero, card, checkbox, background, icon, and so on).
2. Look through the component libraries in [references/libraries.md](references/libraries.md) for a matching component and adapt it.
3. Look through the inspiration galleries in [references/libraries.md](references/libraries.md) for visual references that fit the audience and vibe.
4. Restyle what you borrow to the rules above and to the passes in [references/unslop/passes.md](references/unslop/passes.md): brand colors, display and body fonts, radius by size, light neutral shadows, and no identical card grid.
5. Keep the source link for anything you borrow, and check that library's license before shipping it.

## 4. Before you finish, check

Slop spreads color and effects over the chrome. Craft keeps the chrome quiet and puts richness into one moment of content.

1. Audit [references/unslop/signs.md](references/unslop/signs.md). List every sign you find, one line each, with where it lives.
2. If the screen is Arabic, Persian, Urdu, or Hebrew, read [references/unslop/rtl.md](references/unslop/rtl.md) first. If it is Korean, Japanese, or Chinese, read [references/unslop/cjk.md](references/unslop/cjk.md) first. Those script rules win over the Latin passes. The team rules in this skill still win on taste.
3. Write the direction, then follow the nine passes in order in [references/unslop/passes.md](references/unslop/passes.md). Values are in [references/unslop/tokens.md](references/unslop/tokens.md). The five lines are product, character, world, moments, and signature, derived from this product and from section 1. Character words are concrete. Never playful, colorful, clean, minimal, modern, sleek, or premium.
4. On something new, follow the passes while you build. On an existing screen, match the work to the audit: heavy slop gets every pass, light slop gets only the signs you found, and no slop gets at most two or three suggested refinements, applied only if the user agrees.
5. Run the checklist below. Fix anything still open.

What good looks like, once the passes are done:

- **One bright element.** One polished thing carries the brand accent and the craft. Everything around it is quiet.
- **Quiet chrome.** Navigation, buttons, and text use tinted neutrals and that one accent. Nothing glows, and nothing competes with the bright element.
- **A clear idea.** You can say in one sentence what the visual shows and why it belongs to this product.
- **Text on calm space.** The headline is short and specific, on space left empty for it, with one primary action and at most one secondary action.
- **Real product, real material.** Previews look like the real app with plausible data. Objects look like real things with weight, light, and shadow.

Which styles work is in [references/unslop/visuals.md](references/unslop/visuals.md). Examples to learn from, not to copy, are in [references/unslop/refs.md](references/unslop/refs.md). Optional code treatments are in [references/unslop/effects.md](references/unslop/effects.md).

### Checklist

- [ ] Section 0 was followed when the request gave no UI context. The vibe matches the audience, and nothing is playful or colorful.
- [ ] The direction is five concrete lines from this product, and every pass follows it.
- [ ] Content is organized in card-based sections, not a row of equal identical cards.
- [ ] Colors come from the brand file when they are recorded. The primary is a rare accent on quiet surfaces. An empty brand file was not filled with invented colors.
- [ ] Headings use a display font and body text a body font. Borrowed components are adapted to the team, not copied as-is.
- [ ] Every spacing value is on the 4px scale. Equal things share sizes. Icons, labels, and numbers each sit on one aligned column.
- [ ] One quiet surface ramp, three text roles, and one accent with 4.5 to 1 contrast where it carries text.
- [ ] No hue gradients, gradient text, glows, colored shadows, or color blobs. Light themes use a light neutral shadow. Dark themes use surface steps and hairlines.
- [ ] Corners are soft. Radius depends on size, nested radii add up, and buttons share the control radius.
- [ ] No emoji in the interface. One icon set, at one size and one stroke.
- [ ] Latin weights stay 400 to 600. No uppercase tracked labels, no italic, and no negative tracking on small text. Right-to-left screens follow [references/unslop/rtl.md](references/unslop/rtl.md). Korean, Japanese, and Chinese screens follow [references/unslop/cjk.md](references/unslop/cjk.md).
- [ ] No exclamation marks, no trailing periods on short strings, no greeting headline, and no unverified claims. Numbers share one format and use tabular figures.
- [ ] A hero is a real component or a product preview with one moment, on a first screen with no dead empty band.
- [ ] Motion is a small, useful micro-interaction. One easing curve. No looping, bouncy, or hover-scale motion, and no animated layout properties.
- [ ] Table row states read apart: header, value in use, selection, and keyboard focus.
- [ ] Template check: swapping the product name for another product's would not still fit, and the screen still looks like this team.

## Contributing

Anyone on the team can add a new library, reference, component, or brand token. Edit the files in `references/` and open a pull request so the change is reviewed before it becomes part of the team library.

The anti-slop notes are adapted from unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), https://github.com/heydamir/unslop, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They are provided as-is, without warranties. Keep that credit in any copy or adaptation. See [references/unslop/NOTICE.md](references/unslop/NOTICE.md).
