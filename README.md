# image-prompt-skill

An agent skill for deciding what image a piece of content needs before
touching an image model: a real-asset gate, a four-question brief,
model-agnostic prompt craft, and routing by dominant requirement.

## What it does

1. **Gate** — checks whether a real photo, screenshot, customer content,
   chart, or stock image beats AI generation, and says so when it does.
2. **Brief** — job, one message, aspect ratio, and look, compressed
   into a single line.
3. **Describe** — specific natural-language prompts (subject,
   composition, lighting, colour, medium, mood, constraints) instead of
   quality-token spam.
4. **Route** — picks a tool category by the hardest part of the job:
   legible text, photorealism, editing, consistency across a set,
   vector output, open weights, or motion.
5. **Verify** — in-image text, details, legibility, IP, and AI
   disclosure before publishing.

## Structure

```
SKILL.md                        the skill itself (frontmatter + workflow)
references/
  the-image-brief.md            the gate and the four-question brief
  prompt-anatomy.md             describing an image any model can use
  choosing-the-tool.md          routing by dominant requirement
  examples.md                   worked examples, weak to strong
evals/
  evals.json                    behaviour checks for the skill
```

## Use

Drop the folder into your agent's skills directory, or paste `SKILL.md`
into a system prompt and keep `references/` alongside for detail. The
skill is deliberately tool-agnostic: it names requirement categories,
not products, so it does not go stale when models change. Pair it with
your own notes for whichever image tools you actually use.

## Principles

- Never fabricate real people or places; never borrow copyrighted
  characters or logos.
- Specific description beats keyword piles.
- Honest routing: when two tools fit, name the deciding factor.
- Verify text and data in generated images before they ship.

## License

MIT.
