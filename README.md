# Market Research Full Workflow

一个为 Claude Code 构建的多 Agent 市场调研工作流 Skill。输入调研主题，自动完成从数据收集到报告交付的全流程。

## 工作流程

```
用户输入调研主题
       ↓
  需求解析（主题、行业、深度、读者）
       ↓
  数据收集（3 个 Agent 并行）
  ├── 行业数据收集
  ├── 竞品数据收集
  └── 用户数据收集
       ↓
  数据分析（3 个 Agent 并行，交叉参考）
  ├── 行业数据分析
  ├── 竞品数据分析
  └── 用户数据分析
       ↓
  框架搭建 → 框架审核（不合格打回修改）
       ↓
  报告撰写
       ↓
  事实核查（独立搜索验证，不合格打回修改）
       ↓
  质量审核（不合格打回修改）
       ↓
  交付（本地文件 + 飞书文档）
```

## 核心设计

- **14 个专职 Agent**：收集、分析、框架、撰写、核查、审核各司其职，不混淆职责
- **并行执行**：数据收集和数据分析阶段各 3 个 Agent 同时工作
- **交叉参考**：分析 Agent 接收本领域完整数据 + 其他领域摘要，避免信息孤岛
- **三道质量关卡**：框架审核 → 事实核查 → 质量审核，不合格自动打回修改
- **事实核查独立验证**：核查 Agent 独立搜索数据源，不依赖原始收集结果

## Agent 清单

| Agent | 职责 |
|-------|------|
| `collector-industry` | 行业数据收集 |
| `collector-competitor` | 竞品数据收集 |
| `collector-user` | 用户数据收集 |
| `analyzer-industry` | 行业数据分析 |
| `analyzer-competitor` | 竞品数据分析 |
| `analyzer-user` | 用户数据分析 |
| `framework` | 报告框架搭建 |
| `framework-reviewer` | 框架审核 |
| `writer` | 报告撰写 |
| `fact-checker` | 事实核查（独立验证） |
| `quality-reviewer` | 质量审核 |
| `researcher-industry` | 行业深度研究 |
| `researcher-competitor` | 竞品深度研究 |
| `researcher-user` | 用户深度研究 |

## 调研深度

| 深度 | 搜索轮次 | 数据来源 | 报告字数 |
|------|---------|---------|---------|
| `quick` | 2 轮 | 5+ 来源 | 2000-3000 字 |
| `standard` | 3-4 轮 | 8-12 来源 | 4000-6000 字 |
| `deep` | 5+ 轮 | 15+ 来源 | 6000-10000 字 |

## 报告结构

输出报告遵循标准结构：

1. **执行摘要** — 核心结论、关键数据、机会与风险、战略建议
2. **行业概况** — 市场规模、增速、发展周期、政策环境
3. **竞争格局** — 市场份额、头部玩家分析、竞争矩阵
4. **用户洞察** — 用户画像、决策链路、核心痛点、付费意愿
5. **盈利模式** — 商业模式、成本结构、利润空间
6. **风险与机会** — 风险评分卡、差异化机会、窗口期判断
7. **落地建议** — 战略定位、分阶段行动计划、KPI、预算框架
8. **附录** — 数据来源清单、方法论说明

## 使用方式

在 Claude Code 中直接输入调研需求即可自动触发：

```
帮我调研一下 AI 编程工具赛道
```

```
做一份本地生活行业的市场分析，重点关注竞品格局和盈利模式
```

```
深度调研新能源汽车后市场，读者是投资人
```

支持的触发关键词：市场调研、行业分析、竞品分析、用户调研、赛道摸底、项目可行性分析、商业调研、用户画像搭建、竞品优劣势拆解、盈利模式调研。

## 安装

将此仓库克隆到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/mounteee/market-research-full-workflow.git ~/.claude/skills/market-research-full-workflow
```

## 目录结构

```
market-research-full-workflow/
├── SKILL.md                    # 编排器（Orchestrator）主文件
├── agents/                     # 各专职 Agent 的 prompt
│   ├── collector-*.md          # 数据收集 Agent（3个）
│   ├── analyzer-*.md           # 数据分析 Agent（3个）
│   ├── researcher-*.md         # 深度研究 Agent（3个）
│   ├── framework.md            # 框架搭建 Agent
│   ├── framework-reviewer.md   # 框架审核 Agent
│   ├── writer.md               # 报告撰写 Agent
│   ├── fact-checker.md         # 事实核查 Agent
│   └── quality-reviewer.md     # 质量审核 Agent
├── references/                 # 参考资料
│   ├── methodology.md          # 调研方法论与数据来源
│   └── report-structure.md     # 报告标准结构
└── dist/                       # 编译产物
    └── market-research-full-workflow.skill
```

## License

MIT
