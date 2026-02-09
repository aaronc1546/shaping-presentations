---
name: shaping-presentations
description: Shape presentation narratives through structured interrogation and framework selection. Use when user says "shape a presentation", "build a deck", "presentation outline", "help me present", "narrative arc", "prep a talk", or any request to plan presentation content and structure.
---

# Shaping Presentations

Build a presentation narrative from scratch through interrogation, framework selection, and iterative arc building. Output is a structured markdown outline that can be rendered to slides separately.

## Workflow

### Phase 1: Interrogate

Use AskUserQuestion to gather all 5 inputs at once (batch into 1-2 calls):

**Call 1** (3 questions):
1. **Core takeaway:** "What's the ONE thing the audience should believe or do after this presentation?"
2. **Audience:** Who — exec, peers, external, team, mixed
3. **Type:** What are you trying to do — inform, persuade, decide, sell

**Call 2** (2 questions):
4. **Duration:** How long — 5 min (~5 slides), 15 min (~10 slides), 30 min (~20 slides), 60 min (~30 slides)
5. **Stakes:** "What's at stake if nothing changes?" — this becomes the narrative tension

### Phase 2: Select Framework

Auto-recommend based on type, but let user override:

| Type | Framework | Why |
|------|-----------|-----|
| inform | Topical | Audience needs to understand multiple facets |
| persuade | Pyramid Principle | Lead with conclusion, prove with arguments |
| decide | SCR/SCQA | Situation → Complication → Resolution |
| sell | Problem → Proof | Pain → Solution → Evidence → CTA |

Read [docs/narrative-frameworks.md](docs/narrative-frameworks.md) for detailed framework reference.

Present recommendation: "Based on [type], I recommend [framework] because [reason]. Want to go with this or override?"

### Phase 3: Build Arc

Generate a slide-by-slide outline following the selected framework. Rules:

- **Every heading is a complete sentence** (assertion-evidence model). Not "Q3 Results" but "Q3 revenue grew 40% driven by enterprise expansion."
- **Rule of Three** — max 3 arguments per level. If more, group into 3 buckets.
- **Opening** hooks with the narrative tension from Phase 1 (the stakes).
- **Closing** restates the ONE thing from Phase 1.
- **Each slide** includes:
  - `## [Assertion as complete sentence]`
  - `Evidence:` what supports this
  - `Visual:` chart type, diagram, image description, or formatting suggestion
  - `Notes:` speaker notes (what to say, not what's on the slide)
  - `Transition:` bridge sentence to the next slide

Use the template at [templates/presentation-outline.md](templates/presentation-outline.md) as the output format.

### Phase 4: Review & Iterate

Present a numbered list of just the slide assertions for quick scanning:

```
1. [Opening assertion]
2. [Assertion 2]
3. [Assertion 3]
...
N. [Closing CTA]
```

Ask: "Which slides need changes? Give me numbers and feedback."

Refine based on feedback. Increment version in frontmatter (draft-v1 → draft-v2 → draft-v3).

### Phase 5: Save

Ask where to save. Default path:
```
Drafts/Presentation - YYYY-MM-DD - <Title>.md
```

Write the file using the structured template format. Then open in Obsidian:
```bash
open "obsidian://open?vault=personal-os-redux&file=Drafts/Presentation%20-%20YYYY-MM-DD%20-%20Title"
```

Tell the user: "Outline saved. To render slides, say 'render slides' or invoke the rendering-marp-slides skill."

## Key Principles

- **Assertions, not labels.** Every slide title is a claim the evidence proves.
- **Narrative tension drives attention.** The stakes question isn't optional filler — it's the engine.
- **Three is the magic number.** Audiences retain 3 things. Force every level to 3 or fewer.
- **Scalable architecture.** 5-slide and 30-slide decks use the same framework — depth changes, structure doesn't.
- **Speaker notes are the real talk.** Slides support the speaker, not the other way around.
