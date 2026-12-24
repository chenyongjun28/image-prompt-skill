# Prompt Anatomy

How to describe an image so that any capable model gets close on the
first try. This is the transferable layer; model-specific tricks belong
in notes for that model, not here.

## Describe a scene, do not chant keywords

Current models parse sentences. Strings like "4k, masterpiece,
ultra-detailed, best quality, trending" carry no direction and can be
deleted without changing the result. What changes the result is
specificity: which subject, arranged how, lit from where, in what
palette and medium, with what left empty.

## The parts worth covering

- **Subject** — the focal thing, named precisely. "A matte-black
  ceramic mug with a chipped rim" directs; "a mug" guesses.
- **Composition** — shot scale and arrangement: close-up or wide,
  centred or off to one side, eye-level or top-down, how much empty
  space and where.
- **Lighting** — source, direction, hardness, time of day. Lighting
  does most of the mood work.
- **Colour** — a palette with a dominant tone and at most one accent,
  rather than a list of favourite colours.
- **Style / medium** — editorial photograph, flat vector, watercolour,
  3D render, film still. Pick one; mixing mediums muddies output.
- **Mood** — the feeling in plain words: calm, urgent, playful, austere.
- **Focus** — what is sharp, what falls off, depth of field.
- **Constraints** — aspect ratio, negative space for overlay text, and
  explicit exclusions ("no people", "no text", "plain background").

A reliable order: subject, composition, lighting, colour, medium, mood,
then constraints. Skip parts that do not matter for the shot.

## Specific beats long

Every phrase should change the picture. Cut adjectives that direct
nothing. State exact values where they matter — a colour, a count, a
layout, a word that must appear — and leave the rest open so the model
can compose.

## Iterate one change at a time

Generate a small batch, pick the closest, then change a single variable
per round: warmer light, tighter crop, more empty space. Changing five
things at once teaches you nothing about which change worked. Draft at
a cheaper/faster setting when available; finalise at full quality.

## Compose for overlay text

If a headline will be added later, design its home now: a deliberate
low-detail region, strong contrast where words will sit, and a subject
that does not fight the text block. Asking for this in the prompt is far
easier than rescuing a busy image afterwards.

## Weak to strong

Weak: "cool desk setup, 4k, masterpiece, ultra detailed"

Strong: "A tidy desk by a tall window: one closed laptop, a notebook
and a ceramic mug on pale oak, soft morning light from the left, muted
neutrals with a single deep-green accent, editorial photography,
shallow depth of field, empty wall space on the right third for a
headline, 16:9, no people, no text."
