# LLM Wiki Skills

自包含的 Claude Code Skills，用于知识库闭环管理。

## 核心流程

```
capture → inbox-prepare → compile → crystallize → query
```

## Skills

| Skill | 用途 | 触发词 |
|-------|------|--------|
| `wiki-capture` | 捕获内容到 inbox | "save this", "capture", "add to inbox" |
| `inbox-prepare` | 去重分类 inbox 条目 | "process inbox", "prepare raw" |
| `wiki-compile` | 编译 raw 到 wiki 页面 | "compile", "ingest" |
| `wiki-crystallize` | 固化不稳定知识 | "crystallize", "promote" |
| `wiki-query` | 查询 wiki 知识 | "search wiki", "query" |
| `wiki-research` | 填补知识缺口 | "research", "look up" |
| `wiki-lint` | 健康检查 wiki | "lint wiki", "check health" |

## 使用方式

将 `skills/` 目录复制到你的 Claude Code skills 目录：

```bash
cp -r skills/* ~/.claude/skills/
```

或在项目 `CLAUDE.md` 中引用：

```markdown
## Skills
- wiki-capture: skills/wiki-capture/SKILL.md
- inbox-prepare: skills/inbox-prepare/SKILL.md
- ...
```

## 依赖

- `inbox-prepare` 需要 Obsidian MCP (`search_vault_smart`) 进行语义搜索去重
- 其他 skills 可独立运行

## 设计原则

1. **自包含** — 每个 SKILL.md 包含完整执行指令，不依赖外部代码
2. **用户确认** — 关键决策前暂停确认，防止误操作
3. **保守策略** — 去重时宁可新建不误删，避免知识丢失

## License

MIT