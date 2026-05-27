# Prompt Templates

## New Plate Prompt

```text
Create a 20:9 horizontal STAYREAL-style souvenir license plate for [THEME].

Fixed layout:
- Wide rounded rectangle plate with dark outer border and thin light inner border.
- Top center text exactly: "STAYREAL".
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
Retro cute STAYREAL Shanghai district plate style, flat vector-like illustration, bold cartoon outlines, clean saturated colors, polished collectible license-plate finish.

Avoid:
Photorealism, glossy 3D, dense flower/grass/tree decoration, random text, misspelled text, watermark, diagonal marks, duplicate landmarks, floating buildings without bases, and clutter.
```

## School Plate Prompt

```text
Create a 20:9 horizontal STAYREAL-style souvenir license plate for [SCHOOL].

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
Use a retro cute collectible plate composition, not a formal university poster. Simplify buildings into flat icons with bold outlines. Keep text exact and avoid unnecessary small words.
```

## City Plate Prompt

```text
Create a 20:9 horizontal STAYREAL-style souvenir license plate for [CITY].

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
