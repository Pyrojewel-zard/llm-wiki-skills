# Wiki Lint Report

**Generated:** 2026-05-12
**Pages scanned:** 9
**Issues found:** 40 (38 warnings, 2 info)

---

## Warnings

### Broken Links / Missing Pages

| Source | Broken Link | Status |
|--------|-------------|--------|
| queries/2026-05-12-lna-gain-drop-solution.md | [[lna 设计基础]] | Missing page |
| queries/2026-05-12-lna-gain-drop-solution.md | [[阻抗匹配原理]] | Missing page |
| queries/2026-05-12-lna-gain-drop-solution.md | [[s 参数分析]] | Missing page |
| procedures/docker-container-debugging.md | [[raw/procedure/docker-container-debugging.md]] | Raw reference (not wiki) |
| concepts/impedance-matching.md | [[lna 设计]] | Missing page |
| concepts/impedance-matching.md | [[功率放大器]] | Missing page |
| concepts/impedance-matching.md | [[天线接口]] | Missing page |
| concepts/impedance-matching.md | [[滤波器]] | Missing page |
| concepts/impedance-matching.md | [[lna]] | Missing page |
| concepts/impedance-matching.md | [[s 参数]] | Missing page |
| concepts/impedance-matching.md | [[反射系数]] | Missing page |
| concepts/impedance-matching.md | [[驻波比]] | Missing page |
| troubleshooting/lna-gain-drop-at-frequency.md | [[s 参数分析]] | Missing page |
| troubleshooting/lna-gain-drop-at-frequency.md | [[阻抗匹配原理]] | Missing page |
| troubleshooting/lna-gain-drop-at-frequency.md | [[lna 设计基础]] | Missing page |
| sources/projects/rf-circuit/lna-gain-drop-troubleshooting.md | [[lna 设计基础]] | Missing page |
| sources/projects/rf-circuit/lna-gain-drop-troubleshooting.md | [[s 参数分析]] | Missing page |
| sources/projects/rf-circuit/lna-gain-drop-troubleshooting.md | [[阻抗匹配网络]] | Missing page |
| sources/projects/rf-circuit/lna-gain-drop-troubleshooting.md | [[lna 仿真验证流程]] | Missing page |
| sources/projects/rf-circuit/lna-gain-drop-troubleshooting.md | [[匹配网络调试方法]] | Missing page |
| procedures/lna-gain-troubleshooting.md | [[lna 仿真验证流程]] | Missing page |
| procedures/lna-gain-troubleshooting.md | [[阻抗匹配网络设计]] | Missing page |
| queries/research-smith-chart-2026-05-12.md | [[阻抗匹配网络]] | Missing page |
| queries/research-smith-chart-2026-05-12.md | [[s 参数分析]] | Missing page |
| entities/smith-chart.md | [[阻抗匹配]] | Link to existing concept (case mismatch) |
| entities/smith-chart.md | [[传输线分析]] | Missing page |
| entities/smith-chart.md | [[放大器设计]] | Missing page |
| entities/smith-chart.md | [[滤波器设计]] | Missing page |
| entities/smith-chart.md | [[lna]] | Missing page |
| entities/smith-chart.md | [[s 参数]] | Missing page |
| entities/smith-chart.md | [[反射系数]] | Missing page |
| entities/smith-chart.md | [[驻波比]] | Missing page |
| entities/smith-chart.md | [[归一化阻抗]] | Missing page |
| procedures/smith-chart-matching.md | [[lna]] | Missing page |
| procedures/smith-chart-matching.md | [[reflection-coefficient]] | Missing page |
| procedures/smith-chart-matching.md | [[s-parameters]] | Missing page |

---

## Info

### Orphan Pages (no inbound links)

| Page | Title | Suggestion |
|------|-------|------------|
| queries/2026-05-12-lna-gain-drop-solution.md | "Q: LNA 增益下降怎么解决？" | Add links from related pages |
| procedures/docker-container-debugging.md | "Docker 容器调试步骤" | Add links from related pages |

### Pages with No Outbound Links

No pages found with zero outbound links.

---

## Missing Page Analysis

### Most Referenced Missing Pages

| Page | Ref Count | Sources |
|------|-----------|---------|
| s 参数分析 | 4 | queries, troubleshooting, source |
| lna | 3 | impedance-matching, smith-chart, smith-chart-matching |
| lna 设计基础 | 3 | queries, troubleshooting, source |
| s 参数 | 2 | impedance-matching, smith-chart |
| 反射系数 | 2 | impedance-matching, smith-chart |
| 驻波比 | 2 | impedance-matching, smith-chart |
| lna 仿真验证流程 | 2 | lna-gain-troubleshooting, source |
| 阻抗匹配原理 | 2 | queries, troubleshooting |
| 阻抗匹配网络 | 2 | queries, source |

---

## Crystallization Candidates

From lint analysis, the following pages should be created:

1. **High Priority (3+ references):**
   - `lna` — Entity page for Low Noise Amplifier (3 refs)
   - `lna 设计基础` — Concept page for LNA design fundamentals (3 refs)
   - `s-parameters` — Entity page for S-parameters (4 refs, mixed naming)

2. **Medium Priority (2 references):**
   - `reflection-coefficient` — Concept page (2 refs)
   - `vswr` or `驻波比` — Concept page for VSWR (2 refs)
   - `阻抗匹配网络` — Procedure/concept for matching network design (2 refs)

3. **Fix Required:**
   - `[[阻抗匹配]]` in smith-chart.md should link to existing `impedance-matching.md` (case/slug mismatch)

---

## Statistics

| Metric | Count |
|--------|-------|
| Total pages | 9 |
| Orphan pages | 2 |
| Broken links | 38 |
| Unique missing pages | 24 |
| Pages with no outlinks | 0 |

---

## Next Steps

1. Create missing entity pages: `lna`, `s-parameters`
2. Create missing concept pages: `lna 设计基础`, `reflection-coefficient`, `驻波比`
3. Fix broken wikilinks by creating or redirecting
4. Integrate orphan pages into wiki graph
5. Run `/wiki-crystallize` to formalize candidates