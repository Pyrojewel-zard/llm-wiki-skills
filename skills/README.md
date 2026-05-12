# LLM Wiki Skills

This directory contains **fully self-contained skill definitions** for Claude Code and Codex.
Each skill includes complete execution instructions — no external code dependencies required.

## Design Philosophy

**Self-Contained Skills:** Each SKILL.md contains:
- Complete execution steps
- Decision logic and heuristics
- Output formats and examples
- Tool requirements
- Error handling

Claude Code or Codex can execute these skills by reading SKILL.md alone.

## Skill Overview

The skills form a closed-loop knowledge pipeline:

```
capture → inbox-prepare → compile → crystallize → query/reuse
                              ↘ research
                              ↘ lint
```

## Skills

| Skill | Purpose | Trigger Phrases |
|-------|---------|-----------------|
| [wiki-capture](./wiki-capture/) | Capture raw content into inbox | "save to wiki", "capture this", "remember this" |
| [inbox-prepare](./inbox-prepare/) | Transform inbox → raw with deduplication | "process inbox", "prepare raw", "deduplicate" |
| [wiki-compile](./wiki-compile/) | Convert raw → wiki pages | "compile", "ingest", "process sources" |
| [wiki-crystallize](./wiki-crystallize/) | Promote unstable → stable knowledge | "crystallize", "promote", "formalize" |
| [wiki-query](./wiki-query/) | Answer questions from wiki | "search wiki", "query knowledge", "what does wiki say" |
| [wiki-research](./wiki-research/) | Fill gaps from web sources | "research", "look up online", "web search" |
| [wiki-lint](./wiki-lint/) | Health-check wiki quality | "lint wiki", "check health", "audit wiki" |

## Directory Structure

```
skills/
├── wiki-capture/
│   └── SKILL.md          # Complete capture workflow
├── inbox-prepare/
│   └── SKILL.md          # Complete prepare workflow
├── wiki-compile/
│   └── SKILL.md          # Complete compile workflow
├── wiki-crystallize/
│   └── SKILL.md          # Complete crystallize workflow
├── wiki-query/
│   └── SKILL.md          # Complete query workflow
├── wiki-research/
│   └── SKILL.md          # Complete research workflow
├── wiki-lint/
│   └── SKILL.md          # Complete lint workflow
└── README.md
```

## Usage

### In Claude Code

Skills are automatically discovered. Use by:
- Typing the skill name: `/inbox-prepare`
- Or triggering via description phrases

### In Codex

Skills are loaded from definitions. Execute by:
- Referencing the skill name
- Or following the workflow in SKILL.md

### Skill Chaining

Skills can chain together:

```
/wiki-capture → /inbox-prepare → /wiki-compile → /wiki-query
```

### Auto-Triggers

Some skills suggest follow-ups:
- `wiki-research` → suggests `wiki-compile` (auto-ingest)
- `wiki-lint` → suggests `wiki-crystallize` (candidates)
- `inbox-prepare` → suggests `wiki-compile` (handoff)

## Skill Anatomy

Each SKILL.md follows this structure:

```markdown
---
name: skill-name
description: When to trigger, what it does
---

# skill-name

## Overview
## Execution Steps
## Tools to Use
## Examples
## Quality Principles
## Error Handling
## Completion Checklist
```

## Development

When adding new skills:

1. Create directory under `skills/`
2. Write `SKILL.md` with:
   - YAML frontmatter (name, description)
   - Complete execution steps
   - Decision logic
   - Output formats
   - Examples
3. Update this README
4. Test with Claude Code or Codex

## Key Principles

1. **Self-Contained** — No external code dependencies
2. **Actionable** — Clear steps, not abstract descriptions
3. **Grounded** — Real examples and output formats
4. **Robust** — Error handling for common failures
5. **Transparent** — Decision logic explained
