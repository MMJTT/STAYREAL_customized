# Quality Checklist

Use this checklist before sending a generation prompt, edit prompt, or final design spec.

## Text And Layout

- `STAYREAL`, `ALWAYS TOGETHER`, `SR`, right-side number, and upper-right label are explicitly named.
- `SR` and the right-side number are visually equal in height, weight, and importance.
- Decorative side dashes or hearts do not alter the required text.
- No invented slogans, random microtext, or unreadable extra English/Chinese.
- If exact Chinese calligraphy matters, use the user's reference and request the same stroke style, spacing, and order.

## Reference Images

- New city/district prompt uses `assets/official-city-plates-reference.jpeg` as the primary style guide.
- New school/campus prompt uses both bundled assets: city plate reference sheet plus Fudan example.
- Existing-image edit prompt names the target image and limits reference images to the specific style/detail they should influence.
- If the user provides a logo, mascot, character, or building reference, it overrides generic style guesses for that element.

## Landmarks

- One hero landmark and one supporting landmark are enough.
- Do not duplicate the same landmark in multiple places.
- Tall buildings include the traits that make them recognizable: tower count, roofline, window rhythm, podium/base, side wings, and ground connection.
- No floating buildings. Towers need visible base/podium/grounding unless intentionally hidden by a foreground plate element.
- If a landmark sits in front of `2007`, keep each digit at least partly visible unless the user approves heavier overlap.

## Decoration Density

- Decorations are corner/edge accents, not a full-screen fill.
- Avoid continuous flower strips, tree walls, dense shrubs, and excessive petals.
- Plants must match the requested place when specified, such as white magnolia for Shanghai/Fudan.

## Mascots And Characters

- Copy the reference character's silhouette, eye proportions, mouth shape, line weight, and texture before adding accessories.
- Accessories such as graduation caps are secondary and should not hide defining features.
- If the user repeatedly corrects a mouth, logo, or face, isolate that part in the edit prompt and say not to alter the body, eyes, leaves, pose, or scene.

## Plaques, Logos, And Seals

- Keep user-provided logo marks recognizable; do not replace logo shapes with generic text.
- For formal plaques, preserve the user's preferred information hierarchy.
- If the plaque is not the focus, integrate it as a badge without letting it overpower the plate number or hero landmark.

## Localized Editing Discipline

After a good base image exists, prefer precise edits:

- Name the exact target area.
- State what to preserve.
- State what reference controls the target change.
- Say "do not redesign the whole plate."

Do not ask the image model to regenerate the whole design when only a mouth, flower type, label, number size, or building trait needs correction.
