---
name: team-ui-taste
description: Use this when designing or building any UI for the team (screens, components, landing pages, app flows) so it follows the team's shared design taste and starts from the team's curated component libraries and inspiration sites.
---

# Team UI Taste

The team's shared UI library. Use it whenever you design, build, or review an interface, so every screen looks like it came from the same team.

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
| Adult products | Clean and minimal, or dark and polished |

- Never use a playful, colorful style.
- If the audience isn't clear, follow section 0.

## 2. Core style rules (all audiences)

- **Layout:** build pages from card-based sections.
- **Color:** brand-led. Use the brand colors in [references/brand.md](references/brand.md). If none are recorded yet, ask for them instead of inventing a palette.
- **Typography:** pair a display font for headings with a readable body font.
- **Shape and depth:** soft rounded corners and light, subtle shadows.
- **Overall feel:** calm, precise, and content-first, in the spirit of Apple, Notion, and Vercel.
- **Motion:** small, purposeful micro-interactions (checks that draw in, gentle hover and press feedback). Motion should support the interaction, not distract from it.

## 3. Start from real components, not generic layouts

The team prefers to use ready-made UI components and take inspiration from other sites instead of generating average-looking UI.

1. Identify the pieces you need (hero, card, checkbox, background, icon, and so on).
2. Look through the component libraries in [references/libraries.md](references/libraries.md) for a matching component and adapt it.
3. Look through the inspiration galleries in [references/libraries.md](references/libraries.md) for visual references that fit the audience and vibe.
4. Restyle what you borrow to the team's rules above: brand colors, display + body fonts, rounded corners, light shadows.
5. Keep the source link for anything you borrow, and check that library's license before shipping it.

## 4. Before you finish, check

- [ ] The vibe matches the audience, and nothing is playful and colorful.
- [ ] Content is organized in card-based sections.
- [ ] Colors come from the brand.
- [ ] Headings use a display font and body text a body font.
- [ ] Corners are soft and rounded, shadows are light.
- [ ] Borrowed components are adapted to the team style, not copied as-is.
- [ ] Motion is subtle and useful.

## Contributing

Anyone on the team can add a new library, reference, component, or brand token. Edit the files in `references/` and open a pull request so the change is reviewed before it becomes part of the team library.
