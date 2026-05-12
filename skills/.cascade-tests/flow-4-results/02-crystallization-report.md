# Crystallization Report

**Processed:** 2026-05-12

---

## Pages Created

| Type | Title | Path |
|------|-------|------|
| entity | LNA 低噪声放大器 | wiki/entities/lna.md |
| entity | S 参数散射参数 | wiki/entities/s-parameters.md |
| concept | 反射系数 Reflection Coefficient | wiki/concepts/reflection-coefficient.md |
| concept | 驻波比 VSWR | wiki/concepts/vswr.md |

---

## Links Fixed

| Source | Before | After |
|--------|--------|-------|
| entities/smith-chart.md | [[阻抗匹配]] | [[impedance-matching]] |
| entities/smith-chart.md | [[LNA]] | [[lna]] |
| entities/smith-chart.md | [[S 参数]] | [[s-parameters]] |
| entities/smith-chart.md | [[反射系数]] | [[reflection-coefficient]] |
| entities/smith-chart.md | [[驻波比]] | [[vswr]] |
| entities/smith-chart.md | "(待创建) Smith Chart 阻抗匹配流程" | [[smith-chart-matching]] (exists) |
| concepts/impedance-matching.md | [[S 参数]] | [[s-parameters]] |
| concepts/impedance-matching.md | [[反射系数]] | [[reflection-coefficient]] |
| concepts/impedance-matching.md | [[驻波比]] | [[vswr]] |
| procedures/smith-chart-matching.md | [[S-parameters]] | [[s-parameters]] |
| procedures/lna-gain-troubleshooting.md | (added link) | [[2026-05-12-lna-gain-drop-solution]] |

---

## Orphan Status

| Page | Before | After |
|------|--------|-------|
| queries/2026-05-12-lna-gain-drop-solution.md | Orphan | **Linked** from lna-gain-troubleshooting |
| procedures/docker-container-debugging.md | Orphan | Remains orphan (Docker topic, not RF) |

---

## Statistics

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Total pages | 9 | 13 | +4 |
| Orphan pages | 2 | 1 | -1 |
| Unique missing pages (critical) | 24 | 44 | +20 (forward refs in new pages) |
| Critical missing (3+ refs) | 5 | 0 | -5 |

---

## Remaining Issues

### Non-Critical Forward References

New pages contain forward references to pages not yet created:

| Page | Forward References |
|------|-------------------|
| lna.md | wireless-communication, satellite-receiver, radar-system, test-equipment |
| s-parameters.md | vna, gain |
| reflection-coefficient.md | vna, return-loss |
| vswr.md | antenna-matching, transmission-line |

These are acceptable placeholders for future expansion.

### Orphan Page

- `procedures/docker-container-debugging.md` — Docker topic, not integrated with RF wiki content

---

## Crystallization Candidates Resolved

From lint analysis:

| Candidate | Status |
|-----------|--------|
| `lna` (3 refs) | **Created** as entity |
| `s-parameters` / `s 参数` (4 refs) | **Created** as entity |
| `reflection-coefficient` / `反射系数` (2 refs) | **Created** as concept |
| `vswr` / `驻波比` (2 refs) | **Created** as concept |

---

## Next Steps

1. Create `vna` entity (Network Analyzer) — referenced by s-parameters and reflection-coefficient
2. Create `return-loss` concept — referenced by multiple concepts
3. Integrate docker-container-debugging into a separate DevOps topic cluster
4. Run `/wiki-lint` periodically to monitor wiki health