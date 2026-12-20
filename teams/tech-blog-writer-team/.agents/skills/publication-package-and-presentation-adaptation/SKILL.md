---
name: Publication Package And Presentation Adaptation
description: Produce publication metadata, Gamma prompt/import text, deck content, and PPTX artifacts or fallback notes.
---

# Publication Package And Presentation Adaptation

## Description

Use this skill after article approval or for `presentation_only` requests. It adapts approved article variants into publication and presentation outputs without changing approved technical meaning.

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

Multilingual publication package when requested:

- one final Markdown path per approved language variant
- per-language frontmatter, slug, title variants, excerpt, tags, SEO metadata, and OG/social copy
- `language`
- `translation_of` or equivalent source relationship
- `canonical_url` and alternate language URLs when known

Presentation targets:

- Gamma prompt/import text
- slide-by-slide deck content
- `.pptx` artifact when tooling and validation are available

## Application Guide

1. Confirm requested targets.
2. Preserve article level, prerequisites, and approved technical meaning.
3. Build publication metadata from the final approved article or each approved language variant.
4. Build Gamma prompt/import text that states audience, level, narrative arc, slide count, and visual guidance.
5. Build deck content with slide titles, bullets, speaker notes, and visual suggestions.
6. Use the installed `slides` skill for `.pptx` when available.
7. If `.pptx` generation or validation fails, return deck content, Gamma prompt/import text, and a fallback note.
8. Do not translate or materially rewrite article正文 during packaging; request `english_article` from Technical Writer when English article text is needed.

## Quality Checkpoints

- [ ] Publication package includes every required field when requested.
- [ ] Multilingual packages keep per-language metadata separate.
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
