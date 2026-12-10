<!--
  ============================================================
  CUSTOMIZE ME
  This README is a template for the team. Sections you are
  expected to edit are marked with "CUSTOMIZE" comments.
  Swap the images in assets/ with your own screenshots any time.
  ============================================================
-->

# RoXaAF UI Kit

Our team's shared UI library. It holds one agent skill, **team-ui-taste**, that tells AI coding agents how we like interfaces to look, which component libraries we build from, and which sites we take inspiration from.

<!-- CUSTOMIZE: replace the banner with a team hero image if you have one -->

## What the skill does

When an agent designs, builds, or reviews a UI, `team-ui-taste` makes sure it:

1. **Picks the vibe from the audience.**
   - Family or kids products: soft and friendly
   - Teen products: bold and expressive
   - Adult products: calm, exact, and content-first, or dark with quiet surfaces
   - Never playful and colorful
2. **Follows our core style.** Card-based sections (not a row of identical cards), brand-led colors, a display font paired with a body font, soft corners sized to the element, and light neutral shadows.
3. **Starts from real components.** It looks through our source libraries for a matching component or reference, then adapts it to our brand instead of generating generic UI.
4. **Refuses AI-looking slop.** It audits the usual tells, writes a direction from the product, and fixes the screen in order: spacing, color, icons, copy, type, layout, details, visuals, and motion.
5. **Checks its work** against one checklist before finishing.

### When the user gives no context

If someone calls the skill without saying what kind of UI they want, it asks them a short taste question (who it's for, the vibe, any colors or references) and then picks the closest match from the team's sources. If they don't answer, it uses any preferences mentioned earlier in that session, and if there are none, it uses the team's defaults.

The full instructions are in [`SKILL.md`](SKILL.md).

## Anti-slop criteria

The skill inherits its anti-slop criteria from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The adapted notes live in [`references/unslop/README.md`](references/unslop/README.md). They cover the signs to avoid, what good looks like, a direction taken from the product, ordered fix passes, exact token values, and a checklist merged into the skill.

The notes are modified for this team, and the license provides them as-is, without warranties. Credit and the license notice are in [`references/unslop/NOTICE.md`](references/unslop/NOTICE.md). Where unslop differs from our rules, ours win. In particular we never use a playful, colorful style, and we do not use "clean" or "minimal" as direction words. The adult vibe used to say "clean and minimal"; it is now concrete words for the same feel.

## Our taste at a glance

<!-- CUSTOMIZE: update this table as the team's taste evolves -->

| Area | Our choice |
| --- | --- |
| Vibe | Depends on audience (see above) |
| Layout | Card-based sections |
| Color | Brand-led |
| Typography | Display font + body font |
| Shape and depth | Soft corners sized to the element, light neutral shadows, no glows |
| Motion | Subtle, purposeful micro-interactions |
| Style references | Apple, Notion, Vercel |

## Component libraries we build from

These are libraries with real, usable components. Browse them, pick a component, and adapt it to our brand.

### [21st.dev](https://21st.dev/)
A community registry of React and Tailwind components, templates, and shadcn themes, from heroes to pricing tables and cards.

<img src="assets/21st.png" alt="21st.dev component library showing hero, shader, pricing, and card components" width="100%">

### [Bencho](https://bencho.dev/)
Interactive React components and micro-interactions that respond to touch and clicks, plus UI sounds.

<img src="assets/bencho.png" alt="Bencho interactive UI library for AI agents" width="100%">

### [Animate UI: Checkbox](https://animate-ui.com/docs/primitives/base-ui/checkbox)
Animated primitives built on Base UI. The checkbox is a good example of the motion we like: the check draws itself in when ticked.

<img src="assets/animate-ui-checkbox.png" alt="Animate UI checkbox documentation with animated checkbox examples" width="100%">

### [React Bits](https://reactbits.dev/)
Animated React components, text effects, and animated backgrounds, with live presets you can tune.

<img src="assets/react-bits.png" alt="React Bits animated components with a GradientWaves example and presets" width="100%">

## Inspiration galleries we learn from

These are galleries of finished designs. Use them for visual direction, layout ideas, and motion studies.

### [macOS Icon Gallery](https://www.macosicongallery.com/)
Polished macOS app icons, useful for icon style and detail.

<img src="assets/macos-icon-gallery.png" alt="Grid of macOS app icons from the macOS Icon Gallery" width="100%">

### [Viewport UI](https://viewportui.com/)
Curated UI designs, interactions, and motion studies from designers.

<img src="assets/viewport-ui.png" alt="Viewport UI gallery of curated interface designs" width="100%">

### [landing.love](https://www.landing.love/)
Landing page design and animation inspiration, with full-page video recordings.

<img src="assets/landing-love.png" alt="landing.love showcase of animated landing pages" width="100%">

### [Dark Mode Design](https://www.darkmodedesign.com/)
Handpicked dark mode websites, a good reference for adult products.

<img src="assets/dark-mode-design.png" alt="Collage of dark mode websites from Dark Mode Design" width="100%">

### [Taste](https://buildwithtaste.com/)
A library of real app and web designs you can save so AI tools design like you.

<img src="assets/taste.png" alt="Taste design inspiration library for AI tools" width="100%">

## Component examples to try

<!-- CUSTOMIZE: add or remove examples as the team finds good components -->

| Need | Where to look | Notes |
| --- | --- | --- |
| Hero section | [21st.dev](https://21st.dev/community/components) | Many takes on the same hero; pick one and restyle it with brand colors |
| Pricing or card section | [21st.dev](https://21st.dev/community/components) | Fits our card-based layout |
| Animated checkbox, toggle, or menu | [Animate UI](https://animate-ui.com/docs/primitives/base-ui/checkbox) | Small motion on state change |
| Interactive block or micro-interaction | [Bencho](https://bencho.dev/) | Components that respond to press and hover |
| Animated background or text effect | [React Bits](https://reactbits.dev/) | Use sparingly, and avoid playful colors |
| Icon style | [macOS Icon Gallery](https://www.macosicongallery.com/) | Reference only |
| Landing page motion | [landing.love](https://www.landing.love/) | Reference only |
| Dark mode look | [Dark Mode Design](https://www.darkmodedesign.com/) | Reference only, for adult products |

## Brand tokens

Our brand colors, fonts, corner radius, and shadows live in [`references/brand.md`](references/brand.md).

<!-- CUSTOMIZE: fill in references/brand.md with the team's brand colors and fonts -->

## Install

Copy this repo into your agent's skills directory, for example:

```text
~/.codex/skills/team-ui-taste/        # Codex
.cursor/skills/team-ui-taste/         # Cursor (inside a project)
```

The folder needs `SKILL.md` and `references/`.

## Use

Ask your agent to design or build a UI, and mention the skill:

```text
Use team-ui-taste to design a dashboard for our family app.
```

## Customizing this kit

- **README:** edit this file. Each "CUSTOMIZE" comment marks a spot meant to change.
- **Screenshots:** replace any image in `assets/` with your own capture. Keep the same file name so the links keep working.
- **Sources:** add or remove libraries in [`references/libraries.md`](references/libraries.md) and in the sections above.
- **Skill rules:** change the taste rules in [`SKILL.md`](SKILL.md).
- **Anti-slop notes:** edit the files listed in [`references/unslop/README.md`](references/unslop/README.md) and keep the unslop credit in [`references/unslop/NOTICE.md`](references/unslop/NOTICE.md).

## Contributing

Anyone on the team can add a new library, reference, component, or brand token. Make the change and open a pull request so it's reviewed before it becomes part of the team library.

## Credits

Screenshots are captures or preview images from the linked sites and belong to their owners. They're here as references for the team.
