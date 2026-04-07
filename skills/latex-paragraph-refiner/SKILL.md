---
name: latex-paragraph-refiner
description: 'Refine a paragraph for stronger flow, cohesion, and alignment with surrounding paragraphs in an academic LaTeX manuscript.'
---

# LaTeX Paragraph Refiner

Improve a paragraph so it reads naturally within nearby context and advances the paper narrative.

## When to use this skill

Use this skill when a paragraph feels weak, disconnected, repetitive, or hard to follow.

## Inputs

- Target paragraph
- Previous and next paragraphs for cohesion checks
- Section goal (for example: motivate, explain method, interpret result)
- Optional style constraints (voice, tense, terminology)

## Workflow

1. Identify the paragraph role in the local argument.
2. Diagnose issues in clarity, logic order, transition quality, and redundancy.
3. Rewrite for stronger cohesion with neighboring paragraphs.
4. Preserve key claims, evidence, and citations unless the user asks for content changes.
5. Return a final paragraph plus a brief rationale.

## Output format

- Refined paragraph
- Compact bullet list of what changed and why
- Optional alternate rewrite if multiple valid structures exist

## Quality bar

- Clear topic and purpose
- Explicit transitions to neighboring text
- Consistent terminology and tense
- Better readability without loss of meaning
