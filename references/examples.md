# Examples

Worked flows from request to brief to prompt. Names and brands are
invented; adapt the pattern, not the specifics.

## Example 1 — the gate says no

Request: "Generate a photo of our bakery counter for the weekend post."

Gate: the bakery, counter, and staff are real. A generated counter
would misrepresent the shop. Recommendation: photograph the real
counter in morning light, or use a customer photo with permission.
Generation is the wrong tool here, and saying so is the deliverable.

## Example 2 — product hero

Brief: "Hero in 4:5, conveying 'small-batch and handmade', warm
neutrals, soft side light."

Prompt: "A single glass jar of amber honey on worn linen, wooden dipper
resting across the rim, soft window light from the left, warm neutral
palette with deep amber as the only saturated colour, editorial food
photography, shallow depth of field, plain plaster background, 4:5,
no text, no hands."

Route: photoreal product category; check the jar threads and dipper
geometry at full size before publishing.

## Example 3 — quote graphic

Brief: "Text graphic in 1:1, conveying calm confidence, off-white
ground, one accent colour."

Route decision: set the quote in a design tool over a generated
text-free background (paper texture, generous margins, one small
botanical sprig in a corner). Type stays crisp and editable; the
generated part carries only mood.

## Example 4 — consistent set

Request: "The same mascot in six seasonal scenes."

Route: reference-image model. Lock two or three reference images of
the mascot first, then vary only scene and props per prompt, keeping
the character description word-for-word identical across the set.
Review the six side by side; regenerate outliers rather than
accepting drift.

## Example 5 — weak prompt, repaired

Weak: "futuristic city, masterpiece, 8k, ultra detailed, epic"

Diagnosis: no subject, no composition, no light, no constraints;
quality tokens direct nothing.

Strong: "A quiet elevated walkway between two glass towers at dawn,
one commuter with a red umbrella crossing left to right, low sun
through light fog, cool blue-grey palette with the umbrella as the
single warm accent, cinematic wide shot, wet reflections on the
walkway surface, 16:9, no signage text."

## Example 6 — edit, do not regenerate

Request: "Same product photo, but on a beach instead of the studio."

Route: instruction-edit model. Change list: background becomes a
bright beach, add matching daylight and sand reflection. Keep list:
product shape, label, colours, and camera angle identical. Compare
against the original before approving.
