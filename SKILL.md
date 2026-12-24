---
name: image-prompt
description: >-
  Decide what image a piece of content needs, write a clear brief, describe
  the image in model-agnostic natural language, and pick a generation tool
  by the dominant requirement. Use when someone asks for a visual, a graphic,
  help prompting an image model, or which image tool fits a job. Includes a
  gate for when a real photo, screenshot, or chart beats AI generation.
metadata:
  version: 1.0.0
license: MIT
---

# Writing Image Prompts: Brief First, Tool Second

A shared decision layer that sits before any specific image model: first
decide **whether** to generate, then **what** the image must do, then
**how** to describe it, and only then **which tool** to use.

## First, check whether generation is the right medium

Generation is one option, not the default. Prefer a real asset when one
exists and fits:

- A **real photo** of the actual product, place, or people — authenticity
  carries trust, and a generated image must never pretend to be them.
- A **screenshot** for results, interfaces, or numbers in context.
- **Customer content** (with permission) for social proof.
- A **chart or diagram** when the point is data; clarity beats decoration.
- **Stock** when generic is acceptable and speed matters.

Generate when the scene does not exist, a consistent series is needed,
legible in-image text is required, or no real asset can do the job. If a
real asset wins, say so plainly instead of generating anyway.
Details: `references/the-image-brief.md`.

## Step 1 — Write the brief

Answer four things before prompting:

1. **Job** — hero, explainer, quote graphic, product shot, lifestyle
   scene, thumbnail, background for overlay text, or ad creative.
2. **One message** — the single idea or feeling the image must land.
   Five messages means none lands.
3. **Format** — aspect ratio and destination decided up front
   (for example 1:1, 4:5, 9:16, 16:9).
4. **Look** — palette, style, and typographic feel, from whatever brand
   notes or reference images are available.

Compress it into one line: job, format, message, look.

## Step 2 — Describe it in natural language

Modern image models respond to specific description, not keyword piles.
Cover what matters for the shot: **subject · composition · lighting ·
colour · style/medium · mood · focus · constraints** (aspect ratio,
negative space for text, things to avoid). Drop quality-token spam such
as "4k, masterpiece, ultra detailed" — it directs nothing.
Details: `references/prompt-anatomy.md`.

## Step 3 — Route by dominant requirement

Pick the tool category by the hardest part of the job, then use a model
you actually have access to in that category:

- **Legible text / typography** → a text-strong image model or a design
  tool; verify every word afterwards.
- **Photoreal people or products** → a photorealism-strong model;
  check hands, faces, and product details closely.
- **Painterly / surreal** → an art-leaning model.
- **Editing an existing image** → an instruction-edit model; state what
  changes and what must stay identical.
- **Consistent character or product across a set** → a model with
  reference-image support; reuse the same references every time.
- **Vector / logo-like output** → a vector-native tool, or generate a
  raster and trace it deliberately.
- **Motion** → a video model; write camera movement and duration into
  the brief, not just the still scene.

When two categories fit, name the deciding factor (access, cost, license,
consistency, text accuracy) instead of inventing a universal winner.
Details: `references/choosing-the-tool.md`.

## Step 4 — Verify before publishing

- Read all in-image text and numbers character by character.
- Check anatomy, reflections, logos, and background details at full size.
- Confirm contrast and legibility at the size people will actually see.
- Disclose AI generation where the platform or region requires it.
- Never depict real identifiable people, copyrighted characters, or
  trademarked logos as if they were yours; work in original directions.

## Self-check

- Did I pass the gate (real asset vs. generation) before prompting?
- Is there a one-line brief with job, message, format, and look?
- Is the prompt specific natural language, free of token spam?
- Did routing follow the dominant requirement, with an honest reason?
- Did I verify text, details, accessibility, and disclosure?

## Common pushback

- "Just write a cool prompt" → brief first; purpose before wording.
- "Add 4k masterpiece ultra-detailed" → replace tokens with a directed
  scene: subject, light, composition, constraints.
- "Generate our real shop / team" → use a real photo; do not fabricate
  real people or places.
- "Make it look like [famous studio]'s characters" → refuse the IP
  shortcut and offer an original direction with a similar mood.
- "Which model is best?" → best at what, under which constraints?
  Answer with the deciding factor.

## References

- `references/the-image-brief.md` — the gate and the four-question brief.
- `references/prompt-anatomy.md` — describing an image any model can use.
- `references/choosing-the-tool.md` — routing by dominant requirement.
- `references/examples.md` — worked examples, weak to strong.
