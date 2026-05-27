# Prompt Templates

## New Plate Prompt

```text
Create a 20:9 horizontal STAYREAL-style souvenir license plate for [THEME].

Reference images:
- Use bundled `assets/official-city-plates-reference.jpeg` as the primary visual style guide for plate layout, typography, border rhythm, flat landmark simplification, and color blocking.
- If [THEME] is a school/campus/university or a complex landmark composition, also use bundled `assets/fudan-plate-example.png` as the composition reference. Do not copy Fudan-specific content unless the theme is Fudan.
- Before calling an image tool, resolve bundled references to actual files inside the installed skill directory and attach them when supported. If references cannot be attached, say so and return the prompt as a best-effort text-only guide.

Fixed layout:
- Wide rounded rectangle plate with dark outer border and thin light inner border.
- Top center readable text exactly: "STAYREAL". Decorative side dashes, slots, or hearts may flank it.
- Upper left text exactly: "ALWAYS TOGETHER".
- Upper right rounded label exactly: "[LABEL]".
- Large left plate text exactly: "SR".
- Large right plate text exactly: "[NUMBER]".
- "SR" and "[NUMBER]" must be the same visual height, same stroke weight, and equally dominant like matching plate numbers.

Theme:
- Main landmark: [MAIN LANDMARK].
- Supporting landmark: [SUPPORTING LANDMARK].
- Representative elements: [PLANT/ANIMAL/FOOD/CULTURE].
- Optional badge/plaque/seal: [BADGE OR LOGO].
- Optional mascot cameo: [MASCOT].

Composition:
- Use one clear hero landmark and one supporting landmark.
- Keep open sky around the large plate numbers.
- Decorations should be controlled corner accents, not dense full-screen flowers or trees.
- If a tall landmark overlaps the right-side number, keep the number behind the landmark but still readable.

Style:
STAYREAL city-plate reference style, retro cute, flat vector-like illustration, bold cartoon outlines, clean saturated colors, polished collectible license-plate finish.

Avoid:
Photorealism, glossy 3D, dense flower/grass/tree decoration, random text, misspelled text, watermark, diagonal marks, duplicate landmarks, floating buildings without bases, and clutter.
```

## School Plate Prompt

```text
Create a 20:9 horizontal STAYREAL-style souvenir license plate for [SCHOOL].

Reference images:
- Use bundled `assets/official-city-plates-reference.jpeg` for STAYREAL city-plate reference styling.
- Use bundled `assets/fudan-plate-example.png` for school/campus composition logic: main gate, supporting landmark, badge/plaque, number layering, and controlled decoration.
- Replace Fudan-specific elements with [SCHOOL]'s real landmarks, colors, seals, and symbols.
- Resolve and attach these bundled reference files when the image tool supports visual references. If not possible, disclose that the prompt is text-only.

Fixed layout:
- Top center: "STAYREAL".
- Upper left: "ALWAYS TOGETHER".
- Upper right label: "[SCHOOL LABEL]".
- Large left: "SR".
- Large right: "[YEAR/NUMBER]".
- "SR" and "[YEAR/NUMBER]" must be visually equal in height and weight.

School identity:
- Main campus landmark: [MAIN GATE OR MAIN BUILDING].
- Supporting campus landmark: [SECONDARY BUILDING], with accurate structural traits: [TRAITS].
- School colors: [COLORS].
- Seal/logo/plaque: [SEAL OR LOGO], preserve recognizable shape.
- Campus plant/flower/object: [ELEMENT].

Composition and style:
Use a retro cute collectible plate composition, not a formal university poster. Simplify buildings into flat icons with bold outlines. Include bases/podiums/steps/grounding for recognizable architecture. Keep text exact and avoid unnecessary small words.
```

## City Plate Prompt

```text
Create a 20:9 horizontal STAYREAL-style souvenir license plate for [CITY].

Reference image:
- Use bundled `assets/official-city-plates-reference.jpeg` as the primary visual style guide. Copy the graphic system, not a specific city plate.
- Resolve and attach this bundled reference file when the image tool supports visual references. If not possible, disclose that the prompt is text-only.

Fixed layout:
- Top center: "STAYREAL".
- Upper left: "ALWAYS TOGETHER".
- Upper right label: "[CITY LABEL]".
- Large left: "SR".
- Large right: "[YEAR/NUMBER]".
- Keep "SR" and "[YEAR/NUMBER]" equal in visual size and weight.

City identity:
- Hero landmark: [LANDMARK].
- Secondary landmark: [LANDMARK].
- Local elements: [FOOD/ANIMAL/PLANT/CULTURE].
- Palette: [COLORS].

Make the plate read as [CITY], not as a generic skyline. Use controlled decoration and strong landmark silhouettes.
```

## Localized Edit Prompt

```text
Edit the latest image with only the following localized change:
[CHANGE]

Reference handling:
- Use the current image as the target.
- Use bundled style assets only for style/composition guidance, unless the edit targets a detail from a user-provided reference image.

Preserve everything else as much as possible:
- Plate layout, border, top "STAYREAL", "ALWAYS TOGETHER", upper-right label, "SR", right-side number.
- Approved landmarks and their positions.
- Approved mascot/character unless the change targets it.
- Approved plaque/logo/seal and all readable text.
- Existing palette, decoration density, and style.

Do not redesign the plate. Do not add new text, new buildings, extra decorations, watermarks, diagonal marks, or random words.
```

## Reference Image Prompt Pattern

```text
Use Image A as the target image to edit.
Use Image B only as the reference for [specific element].

Copy from Image B:
- [shape / typography / face / logo / architectural trait].

Do not copy from Image B:
- [background / unrelated text / extra objects / photo style].

Apply the change only to [target area]. Preserve all other parts of Image A.
```
