---
name: stayreal-plate-generator
description: Use when users ask in English or Chinese to generate or edit STAYREAL-style horizontal souvenir license plates/纪念车牌/定制车牌/城市纪念牌/车牌图 for a city, school, district, landmark, mascot, event, or keyword, including "帮我生成一张关于...的STAYREAL车牌", "STAYREAL风格", "横向车牌", "局部修改", or SR + 2007 plate prompts.
---

# STAYREAL Plate Generator

## Overview

Use this skill to turn a keyword such as a school, city, district, landmark, event, or mascot into a STAYREAL-style horizontal souvenir license plate image prompt. The output should be ready for an image generation/editing tool, with fixed plate rules and theme-specific landmark choices.

If the user asks to actually make the image, use the image generation/editing capability after building the prompt. If they ask for a prompt or design spec only, return the prompt/spec.

## Workflow

1. Identify the theme type: city, school, district, event, brand, or object/person.
2. Gather theme anchors. If the user did not provide exact landmarks or symbols, research or infer the strongest recognizable anchors. For cities/schools, prefer official or widely recognizable landmarks.
3. Choose a concise plate system:
   - Main landmark: one hero element.
   - Supporting landmark: one secondary element.
   - Optional badge/plaque: one logo, seal, anniversary mark, or label.
   - Optional mascot/object: one small character or local symbol.
4. Apply the fixed layout rules from `references/layout-rules.md`.
5. Apply the theme selection rules from `references/theme-research.md`.
6. Use `references/style-reference.md` and the bundled images in `assets/` by default for actual image generation:
   - New city/district plates: use `assets/official-city-plates-reference.jpeg`.
   - New school/campus plates: use both `assets/official-city-plates-reference.jpeg` and `assets/fudan-plate-example.png`.
   - Existing-image edits: use the existing image as the target and bundled assets only as style/composition references.
7. Generate the final prompt using `references/prompt-templates.md`.
8. Run the checks in `references/quality-checklist.md` before generating or returning a final prompt.
9. For editing an existing plate, preserve all approved elements and state the exact localized changes only.

## Non-Negotiable Plate Rules

- Aspect ratio is `20:9`.
- The plate is a horizontal rounded rectangle with an outer border and a thin inner border.
- Top center text is `STAYREAL`; decorative side dashes, slots, or small hearts may flank it, but the readable word must remain exactly `STAYREAL`.
- Upper left text is `ALWAYS TOGETHER`.
- Upper right is the custom label, such as `FUDAN`, `XI'AN`, `CHENGDU`, `PUDONG`.
- Large left plate text is `SR`.
- Large right plate text defaults to `2007` unless the user gives another number.
- `SR` and the right-side number must have the same visual height, weight, and plate-number dominance.
- Use a retro cute souvenir plate style: flat/vector-like illustration, bold outlines, clean saturated colors, and polished collectible-plate finish.
- Avoid photorealistic poster scenes, dense decorative clutter, random text, misspelled text, watermarks, duplicate landmarks, and floating buildings without bases/podiums.

## Theme Heuristics

- City plate: use one iconic skyline/landmark plus one local culture/food/animal/plant symbol.
- School plate: use main gate or main building, one iconic campus building, school seal or anniversary logo, and school colors.
- District plate: use district label and the most recognizable local structure, park, bridge, transit, or commercial/cultural sign.
- Event plate: use event logo/badge as a plaque, but keep it secondary to the plate number and main scene.
- Mascot/object plate: place the character in a small cameo location unless the user requests it as the hero.

## Prompting Notes

- If text accuracy matters, list exact text strings and say no extra text.
- If a provided reference image is important, describe what must be copied from it and what must not be copied.
- If a generated version has approved parts, use localized edit prompts: "preserve everything else" and name the exact target area.
- For high-rise landmarks behind numbers, the building may overlap the right-side number. Keep the number readable and ensure each digit remains at least partly visible unless the user approves deeper overlap.
- Treat user-provided logo, calligraphy, mascot face, and landmark reference images as higher priority than generic style preferences.

## References

- `references/layout-rules.md`: layout, typography, layering, decoration density, and common mistakes.
- `references/theme-research.md`: how to select landmarks and representative elements for schools/cities/districts.
- `references/style-reference.md`: how to use the bundled city plate reference and Fudan example images.
- `references/prompt-templates.md`: reusable prompts for new generation and localized editing.
- `references/quality-checklist.md`: pre-generation and pre-final checks distilled from image iteration failures.

## Bundled Visual Assets

- `assets/official-city-plates-reference.jpeg`: city plate reference sheet described by the user as official. Use for base style, spacing, typography, border, landmark simplification, and color blocking.
- `assets/fudan-plate-example.png`: finished school-theme example. Use for complex campus compositions, landmark layering, plaques, mascot cameo placement, and localized-edit discipline.
