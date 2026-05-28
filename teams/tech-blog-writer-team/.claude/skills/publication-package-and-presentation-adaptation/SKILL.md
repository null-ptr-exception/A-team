---
name: Publication Package And Presentation Adaptation
description: Produce publication metadata, Gamma prompt/import text, deck content, and PPTX artifacts or fallback notes.
---

# Publication Package And Presentation Adaptation

## Description

Use this skill after article approval or for `presentation_only` requests. It adapts the article into publication and presentation outputs without changing approved technical meaning.

## Users

- Publication Packager

## Core Knowledge

Minimum publication package:

- final Markdown
- frontmatter
- slug
- title variants
- excerpt
- tags
- SEO metadata
- OG/social copy

Presentation targets:

- Gamma prompt/import text
- slide-by-slide deck content
- `.pptx` artifact when tooling and validation are available

## Application Guide

1. Confirm requested targets.
2. Preserve article level, prerequisites, and approved technical meaning.
3. Build publication metadata from the final article.
4. Build Gamma prompt/import text that states audience, level, narrative arc, slide count, and visual guidance.
5. Build deck content with slide titles, bullets, speaker notes, and visual suggestions.
6. Use the installed `slides` skill for `.pptx` when available.
7. If `.pptx` generation or validation fails, return deck content, Gamma prompt/import text, and a fallback note.

## Quality Checkpoints

- [ ] Publication package includes every required field when requested.
- [ ] Derivative outputs match article claims.
- [ ] Gamma prompt does not add unsupported claims.
- [ ] `.pptx` output has an artifact path or a fallback note.
- [ ] Level and prerequisites are preserved.

## Example

### Input

`Approved Markdown article; outputs requested: publication package and Gamma prompt.`

### Output

Final Markdown, frontmatter, slug, title variants, excerpt, tags, SEO metadata, OG/social copy, and Gamma prompt that preserves the article level and claims.

## Source Attribution

- Installed Codex `slides` skill is the direct runtime reuse for `.pptx` generation.
- Gamma developer and help docs were used as reference material for prompt/import and export boundaries.
- PptxGenJS was used as reference material for editable PowerPoint generation concepts.
