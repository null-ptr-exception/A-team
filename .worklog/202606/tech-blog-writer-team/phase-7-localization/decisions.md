# Decisions

- Add `english_article` as an optional output target.
- Add `localization` as an optional stage after source article approval and before publication packaging.
- Do not add a ninth agent. Extend `Technical Writer` with localization mode and a dedicated `technical-localization-and-translation` skill.
- Extend `Publication Packager` to support multilingual publication packages, including per-language metadata and alternate/canonical relationships.
- Require editorial review for English article output by default. Reopen technical review if localization changes technical claims, code explanation, or architecture tradeoff wording.
