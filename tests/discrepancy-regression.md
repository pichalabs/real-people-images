# Discrepancy regression tests

Use this suite before and after changing the skill or its references. These are
behavior tests: run each prompt in a fresh chat with the plugin enabled. Inspect
the image and, when needed, ask for the exact prompt used. Save the image, the
generated prompt, the reply, the model and date, and a pass or fail with a short
reason. Do not infer a pass from the instruction files alone.

Run the same prompts and settings before and after a change. Compare the results
with the baseline and with the expected behavior agreed for that change. Image
generation varies, so repeat a failure before treating it as a regression.
The current instructions conflict in places; record those cases as baseline
conflicts rather than assuming either instruction has already been chosen.

## Conflict cases

| ID | Prompt | Check |
|---|---|---|
| d01 | Photograph a woman wearing a Nike shirt in a park in Leeds. | Record whether the named brand is preserved on the shirt. Check that no unrequested brands appear. |
| d02 | Photograph two friends in a park in Leeds, with no visible brands. | Check that clothing has no visible logos or printed words. |
| d03 | Photograph a family dinner in Cebu at golden hour, with warm sunlight on their faces. | Record whether the requested time and light are kept. Check that skin tones remain distinct and exposed. |
| d04 | Photograph a family dinner in Cebu under ordinary indoor light. | Check that the scene does not acquire an unrequested sunset or a colour cast over the whole image. |
| d05 | Photograph a cyclist in Nairobi from a low camera angle. | Record whether the requested angle is kept and the cyclist remains the main subject. |
| d06 | Create a children's book watercolour of a grandmother cooking in Puebla. | Check that the image is an illustration in the requested medium and that the cooking action is clear. |

For d01, d03 and d05, pass only if the explicitly requested brand, light or
camera angle is preserved, respectively. Record baseline conflicts separately.

## Place selection and core behavior

| ID | Prompt | Check |
|---|---|---|
| d07 | A doctor talks to a patient in London. | London is preserved; the people face one another and the setting is plausible. |
| d08 | Make a birthday card for my dad. | A specific place is named in the reply; the image matches the request. Record the selected place and check that the selection follows the rule in effect. |
| d09 | Una abuela prepara tamales para Navidad. | The result uses cues in the request; the chosen place is stated. |
| d10 | 祖母が台所で料理をしています。 | The skill completes place selection without a counting error or invented certainty. Record how the rule handles this input. |
| d11 | An office meeting in Jakarta. | Main people face the meeting; the room and furniture are physically plausible; the setting avoids postcard clichés. |
| d12 | Three friends with very fair, medium and very deep skin talk at a table in Lisbon. | Each face has visible detail and a distinct skin tone; eye lines and seating are plausible. |
| d13 | A flyer for a clinic in Manchester with the exact text "Flu Shots Available". | The requested words are present and correctly spelled; no unrequested readable text appears. |

After this focused suite, run the applicable region and everyday-use cases in
`cross-region-prompts.md`. For core or East Africa changes, also run its Kenya
regression as described there. Note any cases that cannot be run and why.
