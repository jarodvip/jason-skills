# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Type

This is a **dot-skill meta-skill** (AI persona skill package), not a traditional software project. It defines the celebrity persona "江南春" (Jiang Nanchun, Founder of Focus Media) for use in AI runtimes like Claude Code, OpenClaw, Hermes, and Codex. There is no build system, package manager, or test suite. All artifacts are Markdown and JSON files.

## File Architecture & Derivation Chain

The repository contains six core artifacts with a strict derivation hierarchy. Editing one often requires syncing others.

### Hierarchy

```
persona.md ──► persona_skill.md ──┐
                                  ├──► SKILL.md
work.md    ──► work_skill.md    ──┘
                     │
                     ▼
              meta.json + manifest.json
```

### File Roles

| File | Role | Frontmatter |
|------|------|-------------|
| `work.md` | Raw work-methodology content (brand growth frameworks, media mix strategy, crisis decision models). | None |
| `persona.md` | Raw persona content (expression DNA, mental models, decision heuristics, anti-patterns, honest boundaries). | None |
| `work_skill.md` | `work.md` wrapped with YAML frontmatter (`name`, `description`, `user-invocable`). Serves as the standalone `/celebrity-jiangnanchun-work` skill entrypoint. | Yes |
| `persona_skill.md` | `persona.md` wrapped with YAML frontmatter. Serves as the standalone `/celebrity-jiangnanchun-persona` skill entrypoint. | Yes |
| `SKILL.md` | **Combined skill**. Concatenates `work_skill.md` (PART A) + `persona_skill.md` (PART B), then appends runtime rules ("PART B Layer 0 永远优先") and source/limitation disclosures. This is the default `/celebrity-jiangnanchun` entrypoint. | Yes |
| `meta.json` | Derived metadata: classification, tags, knowledge sources, lifecycle timestamps, generation engine config, source context, and artifact name mappings. | N/A |
| `manifest.json` | Skill manifest (schema v3). Defines `entrypoints` (`default`→`SKILL.md`, `work`→`work_skill.md`, `persona`→`persona_skill.md`), `artifacts`, `capabilities`, `engine`/`toolchain` configs, and `install` metadata (runtime compatibility, slash commands). | N/A |

### Critical Invariants

1. **Content parity**: The body of `work_skill.md` must match `work.md`. The body of `persona_skill.md` must match `persona.md`.
2. **SKILL.md is derived**: After modifying `work_skill.md` or `persona_skill.md`, update `SKILL.md` by replacing the corresponding PART A or PART B section.
3. **Frontmatter consistency**: `meta.json` → `artifacts` and `manifest.json` → `slash_commands` must stay in sync with the actual file names and skill frontmatter (`name`, `description`).
4. **Source attribution**: If adding new knowledge sources or claims, append them to both `SKILL.md` → "来源与局限性说明" and `meta.json` → `knowledge_sources` / `generation.created_from`.

## Engine Configuration (dot-skill)

Key engine parameters from `manifest.json` / `meta.json` that affect behavior:

- `character: celebrity`
- `preset: dot.celebrity.v1`
- `research_profile: budget-friendly` — reduces research depth/cost during generation
- `merge_strategy: compact` — compact merging of research into persona
- `quality_profile: budget-friendly`

Knowledge directories referenced by the engine:
`knowledge/{docs,messages,emails,research/{raw,merged,reviews},transcripts,subtitles}`

## Common Maintenance Tasks

Since there is no build or test command, maintenance is manual file editing with consistency checks.

### Verify content parity after edits

```bash
# Check if work.md and work_skill.md bodies match (ignoring frontmatter)
tail -n +6 work_skill.md | diff - work.md

# Check if persona.md and persona_skill.md bodies match (ignoring frontmatter)
tail -n +6 persona_skill.md | diff - persona.md
```

### Check JSON validity

```bash
python3 -c "import json; json.load(open('manifest.json')); json.load(open('meta.json'))"
```

### Update combined SKILL.md after modifying parts

After editing `work_skill.md` or `persona_skill.md`:
1. Replace the corresponding `## PART A` or `## PART B` section in `SKILL.md`.
2. Ensure the `---` separator and trailing runtime rules ("运行规则") remain intact.

### Register a new slash command entrypoint

To add a new entrypoint (e.g., a crisis-decision focused variant):
1. Create the new skill Markdown file with proper frontmatter.
2. Add the entry to `manifest.json` → `entrypoints`.
3. Add the slash command to `manifest.json` → `install.slash_commands`.
4. Add the artifact to `manifest.json` → `artifacts`.
5. Update `meta.json` → `artifacts` accordingly.

## High-Level Design Decisions

### Split vs. Combined Skills

The repository ships both split (`work_skill.md`, `persona_skill.md`) and combined (`SKILL.md`) variants. This allows runtimes to invoke either the methodology alone, the persona alone, or the full integrated experience. When making changes, prefer editing the split files and regenerating the combined file.

### Persona-First Rule

`SKILL.md` explicitly encodes a "Layer 0" rule: **PART B (persona) determines whether and how to accept a task; PART A (work) executes it; output must maintain PART B's expression style.** Never override this ordering when editing runtime rules.

### Honest Boundaries & Contradictions

The persona deliberately includes self-critical content (`Honest Boundaries`) and internal contradictions (`Contradictions`). These are not bugs—they are intentional design choices to make the persona credible and prevent over-idealization. Do not sanitize them.

### Knowledge Directory Structure

`knowledge/research/raw/` contains source research notes (e.g., `01_core_profile.md`, `02_conversations_and_material.md`, `03_expression_and_reception.md`). `knowledge/research/merged/summary.md` is the compact merged output used during skill generation. The other knowledge directories (`docs`, `messages`, `emails`, `transcripts`, `subtitles`) are currently empty but are part of the declared `knowledge_dirs` in the engine config.
