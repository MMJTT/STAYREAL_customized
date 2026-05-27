# Style Reference Images

This skill includes two bundled visual references in `assets/`. Use them when the user asks for image generation or when prompt fidelity matters.

## Assets

- `assets/official-city-plates-reference.jpeg`: official city plate reference sheet.
- `assets/fudan-plate-example.png`: completed Fudan University custom plate example.

## How To Use The Official City Plate Reference

Use `official-city-plates-reference.jpeg` as the primary style source for:

- Overall STAYREAL city-plate language.
- `20:9` rounded plate proportions.
- Thick outer border and inner border rhythm.
- Top band with `ALWAYS TOGETHER`, `STAYREAL`, and a right-side city label.
- Huge `SR` and `2007` number blocks.
- Flat landmark silhouettes and simplified buildings.
- Limited palette per plate.
- Small heart mascot placement.
- Controlled skyline/landmark density.

Do not copy one city plate literally unless the user asks. Use it as a style guide for composition and simplification.

## How To Use The Fudan Example

Use `fudan-plate-example.png` as the school-theme reference for:

- Complex campus plate composition.
- Main gate centered as hero.
- Supporting building layered behind a large number.
- `SR` and `2007` kept visually equal.
- Anniversary plaque integration.
- School seal/badge placement.
- Small character cameo near a secondary landmark.
- Controlled use of flowers and campus greenery.

Do not force other schools to use Fudan-specific elements. Replace them with that school's real landmarks, colors, seal/logo, and symbols.

## Prompt Pattern With Bundled References

When generating with references, include this structure:

```text
Use the bundled official city plate reference image as the primary style guide for STAYREAL plate layout, typography, borders, flat landmark simplification, and color blocking.
Use the bundled Fudan plate example only as a reference for complex school/campus composition and localized detail discipline.

Create a new custom plate for [THEME]. Do not copy Fudan-specific buildings, text, logos, or mascots unless the theme is Fudan.
```

## Reference Discipline

- Copy style, not content, unless content is explicitly requested.
- For city themes, prioritize the official city reference.
- For school themes, combine the official style reference with the Fudan example's school-composition logic.
- For local edits, preserve approved parts and reference only the target element.
