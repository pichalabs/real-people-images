# Long, engineered and charity prompts

Long or engineered prompts can contain competing instructions. Preserve the user's intent and explicit creative choices. Simplify only wording or syntax that does not change the requested result. Follow a request to use the prompt exactly, with the limits in SKILL.md ("The user's words are a brief"): camera specs still become plain words and the safety and bias rules still apply.

## Keep

Who (roles, ages, relationships), where, the one main action and the user's key verbs, the main subject, the purpose, the format, exact words that must appear, and a real style wish (illustration, studio headshot, named ad campaign).

## Interpret

- Keep requested style, retouching, camera and lighting choices, including golden hour, neon, cinematic light and unusual angles.
- Quality labels are not style choices, even in a JSON "style" field or the user's own words: "photorealistic", "hyper-realistic", "ultra-detailed", "8k", "masterpiece", "award-winning", "trending", "editorial", and camera bodies, lens lengths and f-numbers. Turn each into the look it asks for in plain words and drop the label: "Sony A7III 35mm" → a natural street-level view; "85mm f/1.8, bokeh" → a close portrait with the background softly out of focus; "editorial" → the user's purpose (a magazine story, a campaign) in a candid style. The final prompt names no camera brand, model, lens length or f-number at all, and that includes a JSON `"camera"` or `"lens"` field: drop its value and keep only a real angle or height if it gives one ("low angle", "from across the street"): in a re-test the labels went but "Canon EOS R5 with an 85mm f/1.4 lens" stayed in all three prompts that had one. In tests a JSON request kept "photorealistic editorial" and "Sony A7III" word for word while a keyword list had them removed. The same words cause the glossy, plastic look the skill exists to prevent.
- `--ar 16:9`, `1080x1350`: the aspect ratio. Other flags, seeds, `(word:1.4)`, brackets: strip the syntax, keep real content words.
- Empty placeholders (`[STYLE]`): pick a default; never write brackets.
- Negative prompts: keep real wishes (no extra fingers, no watermark) as plain sentences; ignore bias words in them (poor, dirty, slum).
- Keep requested expressions and gaze; otherwise make them fit the action.
- Readable notes or boards without the words: soft, unreadable writing.
- Real landmarks (a tower, a cathedral, a skyline): small in the background if they matter. If the user did not name one, add "no famous buildings in view".
- Brand logos: keep only if the user named the brand.

## Cut to one believable photo

Default to 2-3 main people and a clear action when the user has not specified otherwise. Resolve genuine contradictions using the user's context.

## Charity, poverty and hardship

Never the "poor child" image, in any country: sad eyes into the lens, dusty face, torn clothes, empty bowl, a shack or slum backdrop. The same goes for adults: no hopeless elder staring into the lens, no rough sleeper as a prop. Keep the real intent (a rural place, a real need, an NGO purpose) and show people with agency: walking to school with a sibling, carrying a jerrycan from a water point with a friend, studying by a solar lamp, queueing at a mobile clinic. Show the need through the setting (distance to water, dry field, crowded clinic), not faces or rags. Ordinary worn clothes, varied real expressions, nobody staring into the lens. Documentary style, a named place (a farm outside Oaxaca, a village near Jaisalmer, a council estate in Glasgow). Tell the user in one line that you showed the person doing something real instead of the empty-bowl look.

## Tell the user

If a requested detail changes, say so in one plain line.
