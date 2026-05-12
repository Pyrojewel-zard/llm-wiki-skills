# Flow 3 Cascade Test - Step 4: wiki-query (Re-query)

**Test Query:** "Smith Chart 怎么用？"

**Timestamp:** 2026-05-12

---

## Query Analysis

**Query Type:** Procedural (How-to)
- Focus: How to use Smith Chart
- Language: Chinese

**Key Concepts Extracted:**
- Smith Chart (main topic)
- 使用方法 (usage method)
- 操作步骤 (operational steps)

---

## Search Results

### Semantic Search: "Smith Chart 怎么用 使用方法"

| Rank | Result | Path | Score | Type |
|------|--------|------|-------|------|
| 1 | Smith Chart 阻抗匹配设计步骤 | wiki/procedures/smith-chart-matching.md | 0.88 | Procedure |
| 2 | 完整示例：匹配 75+j30Ω 到 50Ω | wiki/procedures/smith-chart-matching.md | 0.87 | Procedure |
| 3 | 匹配示例详细步骤 | wiki/procedures/smith-chart-matching.md | 0.87 | Procedure |
| 4 | Smith Chart 阻抗匹配设计（全文） | wiki/procedures/smith-chart-matching.md | 0.87 | Procedure |
| 5 | Smith Chart 图表结构 | wiki/entities/smith-chart.md | 0.85 | Entity |
| 6 | Smith Chart 操作方法表 | wiki/entities/smith-chart.md | 0.84 | Entity |
| 7 | Smith Chart 实体页（全文） | wiki/entities/smith-chart.md | 0.81 | Entity |

**Score Improvement:**
- Before compile: 0.55-0.59 (indirect matches)
- After compile: 0.81-0.88 (direct matches)
- Improvement: +30% average score increase

---

## Answer Generated

### 什么是 Smith Chart？

Smith Chart（史密斯圆图）是 RF 和微波工程中最常用的图形化阻抗匹配工具，由 Philip H. Smith 于 1939 年在贝尔实验室发明。

**核心原理：**
```
Γ = (Z_L - Z_0) / (Z_L + Z_0)
```

使用归一化阻抗 `z = Z / Z_0 = r + jx` 在圆图上表示阻抗点。

**图表关键点：**
- **圆心 (O)**: 完美匹配点，Γ = 0，Z = Z_0
- **最右点**: 开路点，Γ = +1，Z = ∞
- **最左点**: 短路点，Γ = -1，Z = 0
- **上半圆**: 感性区域（正电抗，jx > 0）
- **下半圆**: 容性区域（负电抗，jx < 0）

### 如何在 RF 设计中使用？

**6 步设计流程：**

1. **归一化阻抗**
   ```
   z_L = Z_L / Z_0 = r_L + jx_L
   ```

2. **在 Smith Chart 上标出阻抗点**
   - 找到等电阻圆和等电抗圆的交点

3. **确定匹配路径**
   - 沿等电阻圆移动 → 添加串联元件
   - 沿等电导圆移动 → 添加并联元件

4. **选择匹配网络拓扑**
   - 上半圆（感性）→ 串联 C + 并联 L
   - 下半圆（容性）→ 串联 L + 并联 C

5. **计算元件值**
   - C = 1 / (2πf × Z_0 × Δx)
   - L = Z_0 × Δx / (2πf)

6. **验证匹配**
   - Γ ≈ 0
   - RL > 10 dB

**完整示例：** 匹配 75 + j30 Ω 到 50 Ω
- z_L = 1.5 + j0.6（上半圆，感性）
- 使用串联 C + 并联 L（L 型匹配）
- C ≈ 1.2 pF @ 2.4 GHz

### 操作方法速查表

| 操作 | Smith Chart 动作 | 物理意义 |
|------|-----------------|----------|
| 添加串联电感 | 沿等电阻圆向上 | 增加正电抗 |
| 添加串联电容 | 沿等电阻圆向下 | 减少电抗 |
| 添加并联电感 | 沿等电导圆向下 | 增加正电纳 |
| 添加并联电容 | 沿等电导圆向上 | 减少电纳 |
| 增加传输线长度 | 顺时针旋转 | 相位延迟 |

---

## Sources

- [[smith-chart]] — "Smith Chart (史密斯圆图) 是 RF 和微波工程中最常用的图形化阻抗匹配工具"
- [[smith-chart-matching]] — "使用 Smith Chart 进行阻抗匹配设计的完整流程"
- [[impedance-matching]] — "阻抗匹配的核心概念和匹配网络类型"

---

## Related

- [[lna-gain-troubleshooting]] — LNA 增益排查流程中使用 Smith Chart
- [[反射系数]] — Smith Chart 的数学基础
- [[驻波比]] — 等 SWR 圆表示

---

## Gaps

**None.** The wiki now contains comprehensive information about:
- [x] Smith Chart definition
- [x] Smith Chart structure
- [x] Smith Chart usage procedures
- [x] Worked examples
- [x] Cross-references to related content

---

## Test Status: PASS

- [x] Query parsed correctly
- [x] Search returned relevant results (high scores: 0.81-0.88)
- [x] Answer generated with proper citations
- [x] All source pages found
- [x] Related topics identified
- [x] **No gaps detected** (gap successfully filled)

---

## Comparison: Before vs After

| Metric | Before (Step 1) | After (Step 4) |
|--------|-----------------|----------------|
| Top result score | 0.59 | 0.88 |
| Relevant pages | 0 (indirect only) | 2 (entity + procedure) |
| Definition available | No | Yes |
| Usage guide available | No | Yes |
| Worked examples | No | Yes |
| Cross-references | 0 | 5+ |

**Gap filling successful: The knowledge cascade worked as designed.**
