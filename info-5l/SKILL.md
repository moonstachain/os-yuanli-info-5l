---
name: info-5l
title: 五层萃取 / 信息层析 / 炼丹（os-yuanli-info-5l）
version: 0.1.0
trigger: /wuceng
aliases: [info-5l, wuceng, wuceng-distill, 五层, 炼丹, information-five-layers]
repo: https://github.com/moonstachain/os-yuanli-info-5l
---

# 五层萃取 (wuceng-distill)

> 让讨论 / 对话 / AI 产出**快速跃迁到洞察层**，把高价值洞察**固化成单（框架）**。
>
> 用在：团队讨论、AI 对话审阅、报告终章、调研输出。

## 核心契约

信息分 5 层，层层向上。本 skill 只做 3 件事：

1. **层析**：判定当前这段信息停在第几层
2. **跃迁**：给出跨到下一层的具体提问
3. **炼丹**（`--deep` 模式）：输出候选洞察 + 候选单

### 5 层定义（速查）

| 层 | 别名 | 一句话 | 典型糊弄词 |
|---|---|---|---|
| L1 | 碎片 raw | 原始未加工素材 | "一堆资料" |
| L2 | 特征 feature | 分类 / 分层 / 打标签 / 维度拆解 | "top 3"、"分 A/B/C 类"、"5 大维度" |
| L3 | 观点 viewpoint | 有态度有判断（好/不好 + 为什么） | 万能正确话（"要聚焦用户"） |
| L4 | 洞察 insight | **观点的观点** — 捅灭其他观点的那一个 | — |
| L5 | 单 / 框架 dan | 能**稳定复现**洞察的方法（E=mc² 级） | — |

完整层级定义、糊弄词典、跃迁提问 → [references/layer-definitions.md](references/layer-definitions.md)

## 触发姿势

### 1. 主动挂载（基础）

```
/wuceng <对话片段 / 报告路径 / 问题>
```

### 2. 深度模式

```
/wuceng --deep <对话片段 / 报告路径 / 问题>
```

默认只给诊断卡；加 `--deep` 出洞察候选 + 单候选。

### 3. 报告收尾强制回填

当用户意图是"收尾 / 完成 / 总结 / 发出去"时，本 skill 会**强制追问**：

- 当前这份产出停在第几层？
- 不到 L4（洞察）时 **不让收尾**，除非用户明确豁免

### 4. 关键词自动提示

对话中检测到以下关键词时，主动提示"可能停在 L2 特征层"：

- "top N" / "最好的 N 个"
- "分几类" / "分几层" / "N 大维度"
- "拆解为 A / B / C"
- "feature" / "标签"

被提示不等于有问题 — 只是**提醒过一遍 L3/L4 判断**。

## 输出契约

### 默认 · 诊断卡（light mode）

```yaml
current_layer: L2
evidence:
  - "原文：top3 变现能力是 A/B/C"
  - "原文：按用户年龄分 3 档"
fooled_risk:
  - "给了分类但没说为什么这三个是关键"
  - "缺少 '不用这三个会怎样' 的对照"
leap_questions:
  - "这 3 个里，哪 1 个去掉会让方案塌掉？"
  - "为什么是这 3 个，不是另外 3 个？有什么**筛选公式**？"
  - "如果只能保留 1 条观点，是哪条？"
```

### `--deep` · 炼丹产出（full mode）

```yaml
current_layer: L2
# ... 上述诊断卡全部字段 ...
insight_candidates:
  - insight: "候选洞察 A"
    reason: "为什么说这是洞察（捅灭哪些观点）"
    falsifiability: "可证伪条件 — 什么情况下这条不成立"
dan_candidates:
  - name: "候选单名"
    formula: "一句话公式（E=mc² 级紧凑度）"
    reusable_scenarios: [场景 1, 场景 2, 场景 3]
    evolution_hook: "建议固化位置（个人框架库 / 团队 playbook）"
```

完整模板 → [references/output-templates.md](references/output-templates.md)

## 工作流程

### 1. 识别输入形态

- 对话片段 → 按 L1-L5 扫层级标志
- 报告文档 → 扫标题 / 结论 / 分类项 / 推荐项
- AI 产出 → 特别注意 AI 常见的"L2 平推"模式（大表 + 分类 + 推荐 3 个）

### 2. 判层

按 `references/layer-definitions.md` 的层级词典逐条匹配，取**最低命中层**（保守估计，避免高估）。

### 3. 出诊断卡

- evidence 必须**引原文**
- fooled_risk 必须**具体**，不能写 "分析不深入" 这种废话
- leap_questions 至少 3 条，每条必须是**下一层**的判断问题

### 4. `--deep` 时出洞察候选 + 单候选

- insight_candidates：**至少 1 条**，若原文能挖到 3 条就全出
- dan_candidates：有条件才出（能形成公式的才叫单）
- 如果手头材料不够炼丹，**诚实声明"材料不够，需要 XXX"**

### 5. Evolution hook（每次运行结束）

- 若 `--deep` 出了单候选 → 询问用户"固化到哪里"
- 累积高频使用的单 → 建议建 `framework-library/` 个人资产

## 与其他 skill 的边界

### 与 os-yuanli

`os-yuanli` 的**策略层次阶梯**（数据 → 特征 → 观点 → 洞察 → 全局最优）与本 skill 的 5 层是**同一套思想**：

| 关系 | 做法 |
|---|---|
| os-yuanli 在策略 gate 判层时 | 可以 `call wuceng-distill` 复用层析能力 |
| wuceng-distill 出单 | 单本身可成为 os-yuanli 新的 protocol 候选 |
| 两者重复定义的部分 | **本 skill 的 `references/layer-definitions.md` 为准** |

### 与 brainstorming / intent-grounding

| skill | 做什么 | 何时用 |
|---|---|---|
| `intent-grounding` | 把模糊需求压缩成 objective | 任务开头 |
| `brainstorming` | 发散候选 | 任务中段 |
| **`wuceng-distill`** | 层析现有信息 + 跃迁 | **任何时候觉得"讨论没深下去"** |

三者不重叠，可串联。

## Guardrails

- **不替用户思考**：默认模式只给"跃迁提问"，不直接给洞察。用户加 `--deep` 才出洞察候选 —— 这是显式邀请
- **层数保守估计**：能归 L2 绝不敢写 L3。宁可低估让用户反驳，不能高估让用户被糊弄
- **糊弄词识别**：L2 常见糊弄词必须触发警告
- **不收尾不到 L4**：报告 / 方案 / 结论类产出，不到 L4 不允许标"完成"，除非用户明确豁免
- **单必须验证**：声明"这是单"必须能说出 3 个以上不同场景都能复用

## References

- [references/layer-definitions.md](references/layer-definitions.md) · 5 层完整定义 + 糊弄词典 + 跃迁提问库
- [references/output-templates.md](references/output-templates.md) · 诊断卡 + 炼丹产出模板
- [references/examples.md](references/examples.md) · 讨论样例库（大学生失业 / 飞鱼 top3 / 杨老师内容调性）

## 起源

本 skill 萃取自 2026-04-22 HAY 与涛哥"信息 5 层"商科方法讨论。
