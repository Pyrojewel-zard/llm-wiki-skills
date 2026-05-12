---
name: inbox-prepare
description: |
  Transform inbox content into high-quality raw files with intelligent deduplication.
  Use this skill whenever the user mentions "process inbox", "prepare raw", "move to raw",
  "deduplicate", "organize inbox", or when inbox items need processing. Also trigger
  when the user has captured content that needs to enter the knowledge pipeline.
  This is the critical intake layer for knowledge quality.
---

# inbox-prepare

Transform `inbox/` content into high-quality `raw/` entries through intelligent
deduplication and type classification. This skill is **fully self-contained** —
follow these instructions to execute the complete workflow.

## Overview

```
inbox/*.md → [inbox-prepare] → raw/<type>/*.md
                    ↓
         Decision: existing | append | new
```

**Pipeline position:** `capture → inbox-prepare → compile → crystallize → query`

---

## Execution Steps

### Step 1: Scan Inbox

List all files in `inbox/` directory. For each `.md` file:

1. Read the file content
2. Parse frontmatter (YAML between `---` markers)
3. Extract: `type`, `source`, `created`, `project`, `tags`

**Tool:** Use `listDirectory` then `readFile` for each file.

---

### Step 2: Analyze Each Inbox Entry

For each inbox file, perform content analysis:

#### 2a. Extract Title

Priority order:
1. First `# heading` in content
2. `title:` from frontmatter
3. First 50 characters of content

#### 2b. Detect Content Type

Analyze content to determine type:

| Type | Indicators | File Pattern |
|------|------------|--------------|
| **log** | Date patterns (`YYYY-MM-DD`), project context, chronological entries | `raw/log/YYYY-MM-DD-<slug>.md` |
| **procedure** | Numbered steps, "how to", "步骤", "first/then/finally" | `raw/procedure/<topic>.md` |
| **troubleshooting** | Problem-solution pattern, "error", "fix", "解决", "问题" | `raw/troubleshooting/<issue>.md` |
| **note** | Short content, no clear structure, miscellaneous | `raw/note/YYYY-MM-DD-<slug>.md` |

**Detection heuristics:**

```
IF content has date pattern AND (project name OR "项目")
  → type = log
ELSE IF content has numbered steps AND NOT problem keywords
  → type = procedure
ELSE IF content has (problem keywords AND solution keywords)
  → type = troubleshooting
ELSE
  → type = note
```

#### 2c. Generate Slug

Convert title to URL-safe slug:
1. Lowercase
2. Replace spaces with hyphens
3. Remove special characters (keep alphanumeric, CJK, hyphens)
4. Limit to 50 characters

**Example:** "React Hooks 使用指南" → `react-hooks-使用指南`

---

### Step 3: Search for Similar Content

**Critical step for deduplication.** Use Obsidian semantic search:

```
mcp__obsidian-mcp-tools__search_vault_smart(
  query: "<main keywords from content>",
  filter: {
    folders: ["raw/", "wiki/sources/", "wiki/entities/"],
    limit: 10
  }
)
```

**Extract keywords:**
- Title words (excluding stop words)
- Key technical terms
- Project names
- Main concepts

**Stop words to exclude:**
```
的, 是, 了, 什么, 在, 有, 和, 与, 对, 从
the, is, a, an, what, how, are, was, were, do, does, did
```

---

### Step 4: Make Decision

Based on search results, decide for each inbox entry:

#### Decision Matrix

| Condition | Decision | Action |
|-----------|----------|--------|
| No similar results found | `new` | Create new raw file |
| Similar result with >85% topic overlap | `existing` | Skip, log as duplicate |
| Similar result with 50-85% overlap | `append` | Append to existing file |
| Multiple partial matches | `new` | Create new, link to related |

**Similarity assessment:**

Compare the inbox content with each search result:
- **Title similarity:** Do titles refer to the same topic?
- **Content overlap:** Do they cover the same information?
- **Type match:** Are they the same content type?

**Conservative principle:** When in doubt, prefer `new` over `existing`. False duplicates are worse than missed duplicates.

**⚠️ Index cache validation:** Search results may include stale cached entries. Before deciding `existing`, verify the target file actually exists using `readFile`. If file not found, treat as `new`.

---

### Step 5: Enforce Granularity

Check content size against targets:

| Type | Min | Target | Max | Action if too small |
|------|-----|--------|-----|---------------------|
| log | 800 | 1500 | 3000 | Consider merging with related log |
| procedure | 800 | 1200 | 2000 | Expand with context or merge |
| troubleshooting | 800 | 1200 | 2000 | Add more context |
| note | 500 | 800 | 1500 | Merge with existing note |

**For content > max:** Split into logical chunks, each with context.

**For content < min:** Strongly prefer `append` over `new`.

---

### Step 5.5: ⚠️ Decision Confirmation Checkpoint (IMPORTANT)

**Before writing files, confirm decisions with user:**

When processing multiple inbox entries (≥3) or making significant decisions, pause and ask:

```
Inbox Prepare Decisions:

| Inbox File | Decision | Target |
|------------|----------|--------|
| session-1.md | new | raw/procedure/react-patterns.md |
| debug-log.md | append | raw/troubleshooting/memory-leak.md |
| duplicate.md | existing | (skip - 90% overlap) |

Proceed with all decisions? Or adjust specific ones?
```

**Why this checkpoint matters:**
- Prevents incorrect deduplication decisions
- Allows user to override `existing` → `new` when needed
- Catches type misclassifications before writing
- Ensures granularity decisions are appropriate

**Skip checkpoint only when:**
- Single inbox entry (auto-proceed)
- User explicitly requested "process all inbox"
- Running in automated/batch mode with prior approval

---

### Step 6: Write Raw Files

#### 6a. For `new` Decision

Create new file at determined path with this structure:

```markdown
---
type: <log|procedure|troubleshooting|note>
title: "<inferred title>"
created: YYYY-MM-DD
project: <project-name>  # Only for logs
tags: [<auto-detected-tags>]
sources: ["inbox/<original-filename>"]
---

# <title>

<processed content>

<!-- Prepared from: inbox/<original-filename> -->
<!-- Prepared on: YYYY-MM-DD -->
```

#### 6b. For `append` Decision

Read existing file, then append:

```markdown
---

## <YYYY-MM-DD> — <source description>

<new content>

<!-- Appended from: inbox/<original-filename> -->
<!-- Appended on: YYYY-MM-DD -->
```

**Important:** Preserve existing content exactly. Only append new section.

#### 6c. For `existing` Decision

Do not write. Log the decision with reason.

---

### Step 7: Generate Decision Log

After processing all inbox entries, output a summary:

```markdown
# Inbox Prepare Report

**Processed:** YYYY-MM-DD HH:mm

## Decisions

| Inbox File | Decision | Type | Raw Target | Reason |
|------------|----------|------|------------|--------|
| inbox/session-1.md | new | procedure | raw/procedure/react-patterns.md | No similar content found |
| inbox/debug-log.md | append | troubleshooting | raw/troubleshooting/memory-leak.md | Extends existing troubleshooting |
| inbox/duplicate.md | existing | - | raw/note/same-topic.md | Already exists with 90% overlap |

## Statistics

- Total processed: 3
- New files created: 1
- Files appended: 1
- Duplicates skipped: 1

## Handoff

Ready for `wiki-compile`:
- raw/procedure/react-patterns.md
- raw/troubleshooting/memory-leak.md (updated)
```

---

## File Structure Reference

### Inbox Entry Format (Input)

```markdown
---
type: log | note | procedure | troubleshooting  # Optional hint
source: chat | file | snippet | command
created: YYYY-MM-DD
project: <project-name>  # Optional
tags: [tag1, tag2]  # Optional
---

# <title>

<content>
```

### Raw File Format (Output)

```
raw/
├── log/
│   └── 2026-05-12-<project>-<topic>.md
├── procedure/
│   └── <topic-slug>.md
├── troubleshooting/
│   └── <issue-slug>.md
└── note/
    └── 2026-05-12-<topic>.md
```

---

## Tools to Use

| Tool | Purpose | When |
|------|---------|------|
| `listDirectory` | Scan inbox and raw directories | Step 1, Step 3 |
| `readFile` | Read inbox entries and existing raw files | Step 1, Step 6b |
| `writeFile` | Create or append to raw files | Step 6 |
| `mcp__obsidian-mcp-tools__search_vault_smart` | Semantic search for duplicates | Step 3 |

---

## Examples

### Example 1: New Procedure

**Input:** `inbox/2026-05-12-git-workflow.md`

```markdown
---
type: procedure
source: chat
created: 2026-05-12
---

# Git 分支管理流程

1. 从 main 创建 feature 分支
2. 开发完成后提交 PR
3. Code review 通过后合并
```

**Process:**
1. Type: procedure (has numbered steps)
2. Search: "git 分支管理 workflow" → no similar results
3. Decision: `new`
4. Write: `raw/procedure/git-分支管理流程.md`

### Example 2: Append to Troubleshooting

**Input:** `inbox/2026-05-12-memory-fix.md`

```markdown
---
type: troubleshooting
source: debug
created: 2026-05-12
---

# 内存泄漏修复

发现 Worker 进程内存持续增长，原因是连接未正确关闭。
解决方案：在 finally 块中显式关闭连接。
```

**Process:**
1. Type: troubleshooting (problem + solution)
2. Search: "内存泄漏 worker" → found `raw/troubleshooting/memory-leak.md`
3. Compare: Same issue, new solution
4. Decision: `append`
5. Append new solution section to existing file

### Example 3: Duplicate Detection

**Input:** `inbox/2026-05-12-react-hooks.md`

```markdown
# React Hooks 基础

useState 和 useEffect 是最常用的两个 Hook...
```

**Process:**
1. Type: note
2. Search: "react hooks" → found `raw/note/react-hooks.md` with 90%+ overlap
3. Decision: `existing`
4. Skip, log as duplicate

---

## Quality Principles

1. **Conservative on `existing`** — Only skip if truly redundant
2. **Prefer `append` over `new`** — Related knowledge should be together
3. **Log all decisions** — Transparency enables debugging
4. **Size targets are guidelines** — Content quality > strict limits
5. **Preserve context** — When splitting or merging, keep essential context

---

## Error Handling

| Error | Action |
|-------|--------|
| Inbox directory not found | Create it, report empty inbox |
| Cannot read inbox file | Log error, skip file, continue |
| Cannot write to raw | Log error, report failure |
| Search tool unavailable | Fall back to filename comparison |
| Existing raw file corrupted | Log warning, create new file |

---

## Completion Checklist

- [ ] All inbox files processed
- [ ] Decision made for each entry
- [ ] Raw files written (new or appended)
- [ ] Decision log generated
- [ ] Original inbox files remain (do not delete)
- [ ] Report provided to user
