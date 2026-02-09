# shaping-presentations

A [Claude Code](https://claude.ai/code) skill that shapes presentation narratives through structured interrogation and framework selection.

## What it does

Builds a presentation narrative from scratch through a 5-phase workflow:

1. **Interrogate** — Gathers core takeaway, audience, type, duration, and stakes
2. **Select framework** — Auto-recommends a narrative framework based on presentation type
3. **Build arc** — Generates a slide-by-slide outline with assertion headings, evidence, visuals, and speaker notes
4. **Review & iterate** — Presents the arc for feedback and refines
5. **Save** — Writes the structured outline to a markdown file

## Install

```
/install-skill https://github.com/aaronc1546/shaping-presentations
```

## Usage

Say any of:
- "shape a presentation"
- "build a deck"
- "presentation outline"
- "help me present"
- "narrative arc"
- "prep a talk"

## Frameworks

| Presentation type | Framework | Structure |
|---|---|---|
| Inform | Topical | Overview → 3 topics with evidence → Synthesis |
| Persuade | Pyramid Principle | Lead with conclusion → 3 supporting arguments → Restate |
| Decide | SCR/SCQA | Situation → Complication → Resolution |
| Sell | Problem → Proof | Pain → Solution → Evidence → CTA |

## Key principles

- **Assertions, not labels.** Every slide title is a testable claim ("Q3 revenue grew 40%" not "Q3 Results")
- **Rule of Three.** Max 3 arguments per level — audiences retain 3 things
- **One idea per slide.** If the heading needs "and", it's two slides
- **Speaker notes are the real talk.** Slides support the speaker, not the other way around

## Pairs with

[rendering-marp-slides](https://github.com/aaronc1546/rendering-marp-slides) — renders the outline this skill produces into Marp slides (HTML/PDF).
