# Layout Rules

## Canvas

- Aspect ratio: `20:9`.
- Recommended pixel sizes: `2000x900`, `2400x1080`, or `3000x1350`.
- Shape: wide rounded rectangle license plate.
- Border: dark outer border, thin light inner border, optional inner color band.

## Fixed Text Layout

- Top center: `STAYREAL`. Decorative side dashes, small slots, or hearts may flank it; the readable word stays exact.
- Upper left: `ALWAYS TOGETHER`.
- Upper right: custom label in a rounded capsule, such as `FUDAN`, `XI'AN`, `CHENGDU`.
- Left number block: `SR`.
- Right number block: default `2007`, or user-provided year/code.

Keep `SR` and the right number visually equal:

- Same approximate height.
- Same stroke weight.
- Same foreground/background importance.
- Same navy/cream or high-contrast plate-number treatment.
- If one side overlaps a landmark, rebalance the other side visually.
- If `2007` sits behind a tall landmark, each digit should remain partly visible unless the user explicitly wants deeper occlusion.

## Layering

Use one of these modes:

- Number-forward mode: `SR` and `2007` sit in front of landmarks.
- Landmark-forward mode: tall landmark sits in front of the right number, with the number as a readable background layer.

When using landmark-forward mode:

- Keep each digit at least partly visible unless the user asks otherwise.
- Do not hide the entire middle digit.
- Use outlines and contrast so the number still reads as plate typography.

## Landmark Composition

- One main landmark, usually centered or slightly offset.
- One supporting landmark, usually on a side.
- One badge/plaque/seal at most.
- One small mascot or local symbol if useful.

Avoid:

- Full panoramic city poster composition.
- Duplicating the same landmark in multiple places.
- Generic tower shapes when the real building has a specific base, roofline, or silhouette.
- Floating towers/buildings without visible base, podium, or ground connection.
- Misrepresenting a real landmark as a generic building when a distinctive base, roofline, facade color, or silhouette is known.

## Decoration Density

Decorations should support the theme, not fill the plate.

Use sparingly:

- Small clouds.
- Simple rays.
- A corner flower cluster.
- A few petals or leaves.
- One mascot/object cameo.

Avoid:

- Full-screen flower fields.
- Continuous bottom flower strips.
- Dense tree walls.
- Too many petals.
- Tiny unreadable details.
- Large decorative branches that compete with `SR` unless the user explicitly wants that look.

## Style

Target:

- Retro cute souvenir plate.
- Flat/vector-like illustration.
- Bold cartoon outlines.
- Saturated but controlled palette.
- Clean, collectible finish.

Avoid:

- Photorealistic rendering.
- Glossy 3D.
- Overly formal event-poster layout.
- Random small English text.
- Watermarks or diagonal stock marks.
