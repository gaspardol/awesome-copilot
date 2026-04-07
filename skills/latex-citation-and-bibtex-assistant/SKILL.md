---
name: latex-citation-and-bibtex-assistant
description: 'Find suitable academic sources, insert citation calls in LaTeX text, and add consistent BibTeX entries to the bibliography file.'
---

# LaTeX Citation And BibTeX Assistant

Add trustworthy citations to manuscript text and maintain a clean BibTeX file.

## When to use this skill

Use this skill when claims need references or when a bibliography must be expanded consistently.

## Inputs

- Target text section requiring citations
- Bibliography file path (for example: refs.bib)
- Citation style hints if known (keys, venue preference, year range)

## Workflow

1. Classify each citation-needed claim by evidence type (method, benchmark, survey, definition).
2. Find candidate sources and prefer high-quality primary references.
3. Verify bibliographic metadata before adding entries.
4. Insert citation commands at the correct claim locations in LaTeX text.
5. Add normalized BibTeX entries with consistent key naming.
6. Avoid duplicate entries by matching DOI, title, and author/year.

## Guardrails

- Do not invent papers, authors, DOIs, or venues.
- If evidence is uncertain, present candidates and ask the user to confirm.
- Preserve existing citation key conventions in the project.

## Output format

- Updated text with inserted citation commands
- BibTeX entries to append or merge
- Citation mapping table from claim to source

## Quality bar

- Every added citation supports a specific nearby claim
- BibTeX fields are complete and consistent
- No duplicate or malformed entries
