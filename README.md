# Medical Research Skills - curated subset for Claude Science

A curated set of 115 skills taken from [aipoch/medical-research-skills](https://github.com/aipoch/medical-research-skills) (MIT License, Copyright (c) 2026 AIpoch), selected for epidemiology, public health nutrition, systematic review / meta-analysis, study design, clinical statistics and manuscript writing.

## Why a subset

Claude Science's **Import from GitHub** has two 100 MB limits (repository download, and combined size of skill folders). The upstream repository is about 554 MB, so it cannot be imported whole. This subset is about 16 MB.

## Changes from upstream

- Flat layout: `skills/<skill-name>/SKILL.md`; each folder name equals the `name` field.
- `meta-analysis`: YAML frontmatter fixed (unquoted colon in `description` made it unparseable).
- Folders renamed to match their `name` field: `INPLASY-registration-helper`, `Case-control-study-quality-assessment-nos`, `meta-rob2-plot` (-> `meta-rob-plot`), `rct-bias-assessment-rob2` (-> `rct-bias-assessment-rob`), `diagnostic-study-quality-assessment-quadas-2` (-> `...-quadas`).
- Where two copies existed, the `awesome-med-research-skills` version was kept (`cover-letter-drafter`).
- Skill content is otherwise unchanged.

## Import into Claude Science

1. Push this folder to a GitHub repository (private is fine).
2. If private: Claude Science > Settings > Credentials > add a GitHub token.
3. Settings > Skills > Add skill > Import from GitHub > paste the repository URL.
4. Updates: Settings > Skills > Imported > (three-dot menu) > Check for updates.

See `SKILLS_INDEX.md` for the full list.
