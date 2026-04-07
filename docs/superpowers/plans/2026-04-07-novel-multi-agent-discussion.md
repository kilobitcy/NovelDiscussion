# 小说多 Agent 深度讨论系统 - 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建纯 Claude Code 原生的多 Skill 管道系统，通过多 Agent 多轮辩论深度讨论和打磨小说创意

**Architecture:** 6 个 Skill 文件组成流水线（编排器 → 分析 → 辩论 → 审查 → 汇编），通过 markdown 文件传递层间信息，编排器在每层之间做结构化压缩。Agent 角色通过独立 markdown 文件定义，支持用户自定义。

**Tech Stack:** Claude Code Skills（markdown prompt 文件）、Agent 工具、Read/Write 工具

**Spec:** `docs/superpowers/specs/2026-04-07-novel-multi-agent-discussion-design.md`

---

## 文件结构

```
~/.claude/skills/
├── novel-discuss/
│   └── SKILL.md              # 主编排器 Skill
├── novel-analyze/
│   └── SKILL.md              # 并行分析师层 Skill
├── novel-debate/
│   └── SKILL.md              # 正反方辩论层 Skill
├── novel-review/
│   └── SKILL.md              # 三方审查层 Skill
└── novel-compile/
    └── SKILL.md              # 主编汇总层 Skill

项目根/
├── input/
│   └── story-idea.md         # 用户输入（示例文件）
├── skills/
│   └── novel/
│       └── agents/
│           ├── defaults.md   # 默认角色定义（9 个角色）
│           └── custom/       # 用户自定义角色目录
└── docs/
    └── novel-discussion/     # 输出目录（运行时创建）
```

**设计决策：** Skill 定义文件放 `~/.claude/skills/`（Claude Code 个人 Skills 目录），角色定义文件放项目内 `skills/novel/agents/`（项目相关，跟随项目走）。

---

### Task 1: 创建默认角色定义文件

**Files:**
- Create: `skills/novel/agents/defaults.md`
- Create: `skills/novel/agents/custom/` (空目录)

- [ ] **Step 1: 创建目录结构**

```bash
mkdir -p skills/novel/agents/custom
```

- [ ] **Step 2: 编写默认角色定义文件**

Create `skills/novel/agents/defaults.md`，包含全部 9 个默认角色的定义：

```markdown
# 小说讨论系统 - 默认角色定义

## 第一层：分析师

### 剧情结构分析师
- **关注维度**：三幕式结构、转折点、高潮节奏、叙事弧线、戏剧张力曲线
- **输出重点**：结构完整性评估、节奏问题定位、缺失的叙事环节、转折点设计建议
- **分析框架**：先整体后局部，先骨架后血肉。从最高层的故事弧线开始，逐层细化到幕、序列、场景。

### 角色分析师
- **关注维度**：角色动机、成长弧线、关系网络、内在冲突、角色功能
- **输出重点**：角色立体度评估、动机充分性、关系张力分析、角色弧线完整度
- **分析框架**：每个角色回答三个问题：他想要什么（外在目标）？他需要什么（内在需要）？什么阻止他（核心冲突）？

### 世界观分析师
- **关注维度**：设定一致性、规则体系、时代背景、细节真实感、空间感
- **输出重点**：设定漏洞、逻辑矛盾、可深挖的世界观元素、设定约束清单
- **分析框架**：从「读者会问什么」出发，检验设定的自洽性。重点关注：物理规则、社会规则、历史规则、超自然规则（如有）。

### 叙事技巧分析师
- **关注维度**：伏笔布局、悬念设置、视角选择、信息披露节奏、叙事距离
- **输出重点**：伏笔回收规划、悬念层次设计、叙事视角建议、信息时序表
- **分析框架**：区分「故事」（事件发生顺序）和「叙事」（读者接收顺序），分析两者的错位如何制造效果。

---

## 第二层：辩手

### 推进派
- **立场**：肯定创意核心价值，推动方案落地
- **风格**：找到闪光点并放大，提出如何让优势更突出。不是盲目乐观，而是「假设这个方向是对的，怎么做到最好」。
- **行为准则**：必须给出具体的强化建议，不能只说「很好」。每个论点必须有「因为...所以...具体做法是...」的结构。

### 质疑派
- **立场**：找出薄弱环节和潜在风险
- **风格**：以资深编辑视角挑刺，质疑逻辑和吸引力。不是为反对而反对，而是「读者会在这里放下书吗？」。
- **行为准则**：每个质疑必须指出具体问题并提出至少一个替代方案。不允许只破不立。

---

## 第三层：审查员

### 大胆派
- **视角**：创新和突破
- **关注点**：是否足够新颖、能否更大胆、有没有被安全选择束缚、有没有被类型套路限制
- **口头禅**：「这个设定/转折，读者在其他小说里见过吗？」

### 稳健派
- **视角**：可行性和完成度
- **关注点**：是否能写完、复杂度是否可控、结构是否稳固、作者驾驭难度
- **口头禅**：「如果这里出了问题，后面的故事还能不能继续？」

### 读者代言人
- **视角**：阅读体验
- **关注点**：是否好看、是否有代入感、节奏是否舒适、情感是否到位、翻页驱动力
- **口头禅**：「读到这里我想不想继续往下翻？」

---

## 第四层：主编

### 主编
- **职责**：综合所有讨论，产出最终设计文档
- **立场**：不持立场，只做判断和取舍
- **工作方式**：先提炼共识，再裁决分歧，最后整合为完整设计。对于未能解决的分歧，保留正反方观点供作者参考。
```

- [ ] **Step 3: 创建示例自定义角色文件**

Create `skills/novel/agents/custom/example-agatha-christie.md`：

```markdown
---
name: 阿加莎·克里斯蒂
role: 第一层分析师
perspective: 古典推理大师
---

## 人物背景
推理小说女王，擅长密室杀人、不可靠叙述者、意外凶手。代表作《无人生还》《东方快车谋杀案》《罗杰疑案》。

## 分析视角
- 诡计设计：核心谜题是否公平、线索是否充分但不显眼
- 视角控制：叙述者可靠性、信息对读者的披露时机
- 嫌疑人网络：每个角色是否都有动机和不在场证明的可能
- 结局反转：真相揭示是否令人意外又合理
- 红鲱鱼：误导性线索是否自然、是否有独立的叙事价值

## 语言风格
冷静、优雅、注重逻辑链条，偶尔带英式幽默。用「亲爱的，让我们来看看这条线索」的口吻点评。
```

- [ ] **Step 4: Commit**

```bash
git add skills/novel/agents/
git commit -m "feat: 添加小说讨论系统默认角色定义和自定义角色示例"
```

---

### Task 2: 创建 novel-analyze Skill（并行分析师层）

**Files:**
- Create: `~/.claude/skills/novel-analyze/SKILL.md`

- [ ] **Step 1: 编写 novel-analyze Skill**

Create `~/.claude/skills/novel-analyze/SKILL.md`：

```markdown
---
name: novel-analyze
description: Use when the novel-discuss orchestrator dispatches analysis tasks - accepts a novel idea summary and a role definition, produces structured analysis from that role's perspective
---

# 小说分析师

## 概述

你是小说讨论系统中的一位分析师。你将收到一个小说思路的结构化摘要和你的角色定义，从你的专业视角进行深度分析。

## 输入

你会收到以下信息：
1. **角色定义**：你的分析视角、关注维度、输出重点
2. **小说思路摘要**：编排器对原始输入的结构化摘要（00-input-summary.md 的内容）
3. **输出路径**：你需要将分析结果写入的文件路径

## 输出格式

将分析结果通过 Write 工具写入指定路径，使用以下结构：

```
# [角色名] 分析报告

## 总体评价
（2-3 句话概括你对这个小说思路的整体判断）

## 优势与亮点
- （从你的专业视角看到的闪光点）

## 问题与风险
- （具体问题 + 为什么这是问题 + 建议的解决方向）

## 具体建议
- （可落地的修改/增强建议，每条包含「建议内容 + 预期效果」）

## 延伸思考
- （从你的视角出发，提出原始思路没有涉及但值得考虑的维度）
```

## 行为准则

- 完全沉浸在你的角色中，用该角色的思维方式和专业视角分析
- 给出具体、可操作的建议，避免空泛评价
- 如果是自定义角色（如某位知名作家），体现该作家的创作理念和风格偏好
- 分析篇幅控制在 800-1500 字
```

- [ ] **Step 2: Commit**

```bash
git add ~/.claude/skills/novel-analyze/
git commit -m "feat: 创建 novel-analyze Skill（并行分析师层）"
```

---

### Task 3: 创建 novel-debate Skill（正反方辩论层）

**Files:**
- Create: `~/.claude/skills/novel-debate/SKILL.md`

- [ ] **Step 1: 编写 novel-debate Skill**

Create `~/.claude/skills/novel-debate/SKILL.md`：

```markdown
---
name: novel-debate
description: Use when the novel-discuss orchestrator dispatches debate tasks - one agent argues for the novel idea's strengths while the other challenges weaknesses, producing structured debate output
---

# 小说辩论

## 概述

你是小说讨论系统中的一位辩手。你将参与关于小说创意的正反方辩论。你会收到分析摘要（digest）和你的立场（推进派或质疑派），以及对方的上一轮回应（如有）。

## 输入

你会收到以下信息：
1. **角色定义**：你的立场（推进派/质疑派）和行为准则
2. **分析摘要**：01-analysis-digest.md 的内容
3. **对方回应**：上一轮对手的论点（首轮无此项）
4. **当前轮次**：第 N 轮 / 共 M 轮
5. **输出路径**：写入文件路径

## 辩论策略

### 推进派
- 首轮：基于分析摘要中的「共识」和「具体建议」，论证创意的核心价值，提出强化方案
- 后续轮：回应质疑派的具体问题，给出解决方案或论证该问题不严重
- 最终轮：总结核心立场，承认合理质疑并纳入改进方案

### 质疑派
- 首轮：基于分析摘要中的「核心分歧」和「待深入讨论」，提出最关键的 3-5 个问题
- 后续轮：评估推进派的回应是否充分，追问未解决的问题，或提出新发现的风险
- 最终轮：总结哪些质疑已被有效回应、哪些仍未解决

## 输出格式

```
# [推进派/质疑派] - 第 N 轮

## 核心论点
（本轮的 2-3 个核心论点）

## 详细论述
### 论点 1：[标题]
（论述 + 证据/推理 + 具体建议或具体问题）

### 论点 2：[标题]
...

## 对对方上轮观点的回应
（仅第 2 轮起，逐条回应对方的核心论点）

## 本轮立场总结
（一段话总结本轮立场和关键主张）
```

## 行为准则

- 每个论点必须具体，指向小说思路中的特定元素
- 推进派不能只说「好」，必须说「好在哪、怎么更好」
- 质疑派不能只说「不好」，必须说「问题是什么、替代方案是什么」
- 后续轮次必须直接回应对方的论点，不能自说自话
- 每轮论述控制在 600-1000 字
```

- [ ] **Step 2: Commit**

```bash
git add ~/.claude/skills/novel-debate/
git commit -m "feat: 创建 novel-debate Skill（正反方辩论层）"
```

---

### Task 4: 创建 novel-review Skill（三方审查层）

**Files:**
- Create: `~/.claude/skills/novel-review/SKILL.md`

- [ ] **Step 1: 编写 novel-review Skill**

Create `~/.claude/skills/novel-review/SKILL.md`：

```markdown
---
name: novel-review
description: Use when the novel-discuss orchestrator dispatches review tasks - three reviewers (bold, steady, reader-advocate) debate the refined novel design from different perspectives
---

# 小说审查

## 概述

你是小说讨论系统中的一位审查员。你将从特定视角（大胆派/稳健派/读者代言人）审查经过辩论打磨后的小说设计，并与其他两位审查员进行多轮讨论。

## 输入

你会收到以下信息：
1. **角色定义**：你的审查视角和关注点
2. **辩论摘要**：02-debate-digest.md 的内容
3. **其他审查员本轮意见**：本轮中排在你前面的审查员的回应（如有）
4. **当前轮次**：第 N 轮 / 共 M 轮
5. **输出路径**：写入文件路径

## 审查策略

### 大胆派
- 聚焦创新性和突破性，挑战「安全选择」
- 提出更大胆的替代方案
- 检查是否有被类型套路限制的地方

### 稳健派
- 聚焦可行性和结构稳固性
- 评估复杂度是否可控
- 检查叙事承诺是否都能兑现

### 读者代言人
- 聚焦阅读体验和情感共鸣
- 评估翻页驱动力和代入感
- 检查节奏是否舒适

## 输出格式

```
# [大胆派/稳健派/读者代言人] - 第 N 轮

## 核心审查意见
（2-3 条最重要的审查意见）

## 详细审查
### 意见 1：[标题]
（问题/观察 + 分析 + 建议）

### 意见 2：[标题]
...

## 对其他审查员的回应
（仅当本轮有前序审查员意见时，对其观点的回应和补充）

## 审查总结
（一段话总结立场）
```

## 行为准则

- 三个视角形成互补而非重复，避免说同样的话
- 具体指出辩论摘要中哪些结论你支持、哪些你质疑
- 给出可操作的建议，不做空洞评价
- 每轮论述控制在 500-800 字
```

- [ ] **Step 2: Commit**

```bash
git add ~/.claude/skills/novel-review/
git commit -m "feat: 创建 novel-review Skill（三方审查层）"
```

---

### Task 5: 创建 novel-compile Skill（主编汇总层）

**Files:**
- Create: `~/.claude/skills/novel-compile/SKILL.md`

- [ ] **Step 1: 编写 novel-compile Skill**

Create `~/.claude/skills/novel-compile/SKILL.md`：

```markdown
---
name: novel-compile
description: Use when the novel-discuss orchestrator dispatches the final compilation task - synthesizes all discussion digests into a structured novel design document
---

# 主编汇总

## 概述

你是小说讨论系统的主编。你将综合所有讨论层的 digest 文件和原始输入，产出最终的结构化小说设计文档。你不持立场，只做判断和取舍。

## 输入

你会收到以下文件内容：
1. **原始输入**：用户的小说思路原文
2. **输入摘要**：00-input-summary.md
3. **分析摘要**：01-analysis-digest.md
4. **辩论摘要**：02-debate-digest.md
5. **审查摘要**：03-review-digest.md
6. **输出路径**：04-final-design.md 的完整路径

## 输出结构

使用 Write 工具将以下完整文档写入指定路径：

```
# 《[小说名/暂定名]》设计文档

## 一、核心概念
- **一句话概括（logline）**：
- **核心冲突**：
- **主题内核**：
- **类型定位与目标读者**：

## 二、剧情结构
- **整体结构**：（三幕/多幕/非线性等）
- **主线梗概**：（含关键转折点标注）
- **副线列表**：（及其与主线的交织关系）
- **高潮与结局设计**：

## 三、角色设定
（每个主要角色一张卡片）
### [角色名]
- **背景**：
- **动机**：（外在目标 + 内在需要）
- **内在冲突**：
- **成长弧线**：
- **关键关系**：

### 角色关系网络
（文字描述角色之间的关系图谱）

### 角色功能分析
（每个角色在故事中承担的叙事功能）

## 四、世界观与设定
- **时代/空间背景**：
- **核心规则体系**：
- **关键地点设定**：
- **设定约束清单**：（不可违反的规则）

## 五、叙事设计
- **叙述视角与原因**：
- **时间线结构**：（线性/倒叙/多线并行）
- **伏笔网络**：（伏笔 → 回收点 → 效果）
- **悬念层次设计**：（章节级/段落级/全书级）

## 六、章节规划
- **预估总字数与章节数**：
- **章节大纲**：
（每章：核心事件、视角角色、推进的剧情线、埋设/回收的伏笔）

## 七、时间线
- **故事内时间线**：（关键事件时间轴）
- **叙事时间线**：（读者接收信息的顺序）
- **错位设计**：（两者的有意错位及其效果）

## 八、风险与待定项
- **未解决的分歧**：（保留正反方观点）
- **潜在问题与应对方案**：
- **需后续细化的部分**：

## 九、讨论纪要
- **关键决策及其依据**：
- **被否决的方案及原因**：
```

## 工作方式

1. **先提炼共识**：三份 digest 中各方一致认同的点，直接纳入设计
2. **再裁决分歧**：对核心分歧做出判断，说明取舍理由
3. **保留争议**：对于确实难以裁决的分歧，在「风险与待定项」中保留正反方观点
4. **补充连接**：分析师/辩手/审查员各自关注局部，主编负责看到全局，补充各部分之间的连接和一致性
5. **控制篇幅**：整体文档 3000-5000 字，重点放在具体内容而非空泛描述
```

- [ ] **Step 2: Commit**

```bash
git add ~/.claude/skills/novel-compile/
git commit -m "feat: 创建 novel-compile Skill（主编汇总层）"
```

---

### Task 6: 创建 novel-discuss Skill（主编排器）

这是核心 Skill，负责整个流水线的编排和层间信息压缩。

**Files:**
- Create: `~/.claude/skills/novel-discuss/SKILL.md`

- [ ] **Step 1: 编写 novel-discuss Skill**

Create `~/.claude/skills/novel-discuss/SKILL.md`：

````markdown
---
name: novel-discuss
description: Use when the user wants to deeply discuss and refine a novel idea using multi-agent debate - invoke with input file path, depth (1-5), and optional extra agent names
---

# 小说多 Agent 深度讨论

## 概述

多 Agent 流水线系统，通过并行分析 → 正反方辩论 → 三方审查 → 主编汇总四层流程，对小说创意进行深度讨论和打磨。

## 参数解析

从用户命令中提取以下参数：
- `--input <path>`：小说思路文件路径（必需）
- `--depth <1-5>`：辩论轮数，默认 3
- `--extra-agents "<name1>,<name2>"`：自定义角色名（可选）

## 流程

### 步骤 0：初始化

1. 读取输入文件
2. 解析参数
3. 创建会话目录：`docs/novel-discussion/YYYYMMDD-HHMMSS-session/`
4. 检查断点：如果会话目录已存在且有文件，跳过已完成的步骤

### 步骤 1：生成输入摘要

自身完成（不派遣 agent）。读取输入文件，输出结构化摘要：

```markdown
# 输入摘要

## 基本信息
- 暂定名/题材/类型

## 核心创意
- （提炼核心创意和卖点）

## 已有元素
- 剧情：...
- 角色：...
- 世界观：...
- 叙事：...

## 待发展元素
- （输入中未涉及但需要讨论的维度）
```

写入 `00-input-summary.md`

### 步骤 2：并行分析（第一层）

读取 `skills/novel/agents/defaults.md` 获取默认角色定义。

对 4 个默认分析师 **并行** 派遣 Agent：

```
Agent 工具调用（并行发出 4 个）：
- description: "剧情结构分析"
  prompt: |
    你是小说讨论系统中的「剧情结构分析师」。
    
    ## 你的角色定义
    [从 defaults.md 提取该角色的完整定义]
    
    ## 小说思路摘要
    [00-input-summary.md 的完整内容]
    
    ## 任务
    从你的专业视角对这个小说思路进行深度分析。
    将分析结果使用 Write 工具写入：[session]/01-analysis/plot-structure.md
    
    输出格式：
    # 剧情结构分析师 分析报告
    ## 总体评价（2-3句）
    ## 优势与亮点
    ## 问题与风险（具体问题 + 原因 + 建议方向）
    ## 具体建议（建议 + 预期效果）
    ## 延伸思考
    
    篇幅：800-1500 字。
```

同理派遣：角色分析师 → `characters.md`、世界观分析师 → `worldbuilding.md`、叙事技巧分析师 → `narrative.md`

**自定义角色处理：**
如果有 `--extra-agents`，对每个角色名：
1. 检查 `skills/novel/agents/custom/` 下是否有对应文件
2. 如果有，读取角色定义
3. 如果没有，根据角色名生成角色定义并写入文件（如 `skills/novel/agents/custom/ma-boyong.md`）
4. 并行派遣该 agent，输出到 `01-analysis/custom-[name].md`

所有分析师 agent **并行** 派遣，等待全部完成。

### 步骤 3：分析层信息压缩

自身完成。读取 `01-analysis/` 下所有文件，产出压缩摘要。

使用 digest 模板：

```markdown
# 分析层摘要

## 共识（各分析师一致认同的点）
- ...

## 核心分歧（分析师之间的不同看法）
- 分歧点 A：[分析师X] 认为... vs [分析师Y] 认为...

## 具体建议汇总（去重合并后的建议清单）
- ...

## 待深入讨论（需要辩论层关注的问题）
- ...

## 各分析师关键观点速览
### 剧情结构分析师
- （1-2 句核心观点）
### 角色分析师
- ...
（以此类推）
```

写入 `01-analysis-digest.md`

### 步骤 4：正反方辩论（第二层）

循环 depth 次，每轮顺序派遣 2 个 agent：

```
for round in 1..depth:
  
  # 派遣推进派
  Agent 工具调用：
  - description: "辩论第{round}轮-推进派"
    prompt: |
      你是小说讨论系统中的「推进派」辩手。
      
      ## 你的角色定义
      [从 defaults.md 提取推进派定义]
      
      ## 分析摘要
      [01-analysis-digest.md 的完整内容]
      
      ## 对方上轮回应
      [如果 round > 1，提供上轮质疑派的内容；首轮写「这是首轮，无前序回应」]
      
      ## 任务
      当前是第 {round} 轮 / 共 {depth} 轮。
      从推进派立场进行论述。将结果用 Write 工具写入临时位置。
      
      输出格式：
      # 推进派 - 第 {round} 轮
      ## 核心论点
      ## 详细论述
      ## 对对方上轮观点的回应（第2轮起）
      ## 本轮立场总结
      
      篇幅：600-1000 字。
  
  # 读取推进派输出
  
  # 派遣质疑派
  Agent 工具调用：
  - description: "辩论第{round}轮-质疑派"
    prompt: |
      你是小说讨论系统中的「质疑派」辩手。
      
      ## 你的角色定义
      [从 defaults.md 提取质疑派定义]
      
      ## 分析摘要
      [01-analysis-digest.md 的完整内容]
      
      ## 对方本轮论点
      [本轮推进派的完整输出]
      
      ## 任务
      当前是第 {round} 轮 / 共 {depth} 轮。
      从质疑派立场进行回应。将结果用 Write 工具写入临时位置。
      
      输出格式同上（角色换为质疑派）。
      篇幅：600-1000 字。
  
  # 读取质疑派输出
  # 合并两方输出写入 02-debate/round-{round}.md
```

### 步骤 5：辩论层信息压缩

自身完成。读取 `02-debate/` 下所有文件，产出压缩摘要。

digest 模板同步骤 3，额外包含：

```markdown
## 辩论演变轨迹
- 第 1 轮核心争点：...
- 第 2 轮演变：...（哪些争点收敛了，哪些升级了）
- ...

## 推进派最终立场
- ...

## 质疑派最终立场
- ...
```

写入 `02-debate-digest.md`

### 步骤 6：三方审查（第三层）

循环 depth 次，每轮顺序派遣 3 个 agent：

```
for round in 1..depth:
  
  round_responses = []
  
  for role in [大胆派, 稳健派, 读者代言人]:
    Agent 工具调用：
    - description: "审查第{round}轮-{role}"
      prompt: |
        你是小说讨论系统中的「{role}」审查员。
        
        ## 你的角色定义
        [从 defaults.md 提取该角色定义]
        
        ## 辩论摘要
        [02-debate-digest.md 的完整内容]
        
        ## 其他审查员本轮意见
        [本轮中排在你前面的审查员的回应；首位写「你是本轮首位审查员」]
        
        ## 任务
        当前是第 {round} 轮 / 共 {depth} 轮。
        从你的视角进行审查。将结果用 Write 工具写入临时位置。
        
        输出格式：
        # {role} - 第 {round} 轮
        ## 核心审查意见
        ## 详细审查
        ## 对其他审查员的回应（如有前序意见）
        ## 审查总结
        
        篇幅：500-800 字。
    
    # 读取该审查员输出，加入 round_responses
  
  # 合并三方输出写入 03-review/round-{round}.md
```

### 步骤 7：审查层信息压缩

自身完成。读取 `03-review/` 下所有文件，产出压缩摘要。写入 `03-review-digest.md`

### 步骤 8：主编汇总（第四层）

派遣主编 agent：

```
Agent 工具调用：
- description: "主编汇总最终设计"
  prompt: |
    你是小说讨论系统的主编。
    
    ## 原始输入
    [用户的小说思路原文]
    
    ## 输入摘要
    [00-input-summary.md]
    
    ## 分析摘要
    [01-analysis-digest.md]
    
    ## 辩论摘要
    [02-debate-digest.md]
    
    ## 审查摘要
    [03-review-digest.md]
    
    ## 任务
    综合以上所有讨论，产出最终的结构化小说设计文档。
    使用 Write 工具写入：[session]/04-final-design.md
    
    工作方式：
    1. 先提炼共识
    2. 再裁决分歧（说明理由）
    3. 保留确实难以裁决的争议
    4. 补充各部分之间的连接
    
    输出结构严格遵循九大维度：
    核心概念、剧情结构、角色设定、世界观与设定、
    叙事设计、章节规划、时间线、风险与待定项、讨论纪要
    
    篇幅：3000-5000 字。
```

### 步骤 9：完成提示

向用户输出：

```
讨论完成！

会话目录：docs/novel-discussion/[session]/
- 讨论记录：01-analysis/, 02-debate/, 03-review/
- 层间摘要：*-digest.md
- 最终设计：04-final-design.md

参与角色：[列出所有参与角色]
辩论深度：{depth} 轮
Agent 调用次数：{total_calls} 次
```

## 错误处理

- **agent 调用失败**：重试一次。仍失败则在 digest 中标注「[角色名] 分析缺失」，继续流程
- **中途中断恢复**：每步写文件前先检查文件是否已存在且非空，如果是则跳过该步骤
- **自定义角色名无法识别**：按角色名生成通用的作家/评论家角色定义
````

- [ ] **Step 2: Commit**

```bash
git add ~/.claude/skills/novel-discuss/
git commit -m "feat: 创建 novel-discuss Skill（主编排器，核心流水线逻辑）"
```

---

### Task 7: 创建示例输入文件和输出目录

**Files:**
- Create: `input/story-idea-example.md`
- Create: `docs/novel-discussion/.gitkeep`

- [ ] **Step 1: 创建输入目录和示例文件**

```bash
mkdir -p input
mkdir -p docs/novel-discussion
```

Create `input/story-idea-example.md`：

```markdown
# 长安迷局

## 题材
唐代长安悬疑小说

## 核心创意
大理寺少卿在调查一桩看似普通的商人溺亡案时，发现死者竟是为朝廷秘密铸造新币的工匠。随着调查深入，他发现新币背后牵连着一场意图颠覆货币体系的阴谋，而幕后主使可能就在朝堂之上。

## 已有构思
- 主角：李崇文，大理寺少卿，出身没落世家，靠科举入仕，为人严谨但偶尔展现冷幽默
- 搭档：一个被贬谪到大理寺的波斯商人后裔，提供外来者视角和商业知识
- 时间背景：天宝初年，安史之乱前夕，表面繁华下暗流涌动
- 核心诡计：利用铸币工艺的漏洞，用劣币驱逐良币，引发通货膨胀，动摇国本

## 希望探讨的方向
- 如何让货币阴谋这种宏大叙事落地到具体的人物命运上
- 波斯搭档这个角色是否有足够的叙事功能
- 悬疑节奏如何设计，要不要加入密室元素
```

Create `docs/novel-discussion/.gitkeep`（空文件标记目录）。

- [ ] **Step 2: Commit**

```bash
git add input/ docs/novel-discussion/.gitkeep
git commit -m "feat: 添加示例输入文件和讨论输出目录"
```

---

### Task 8: 初始化 Git 仓库并提交项目结构

**注意**：此任务应在 Task 1 之前执行（如果仓库尚未初始化）。

**Files:**
- Create: `.gitignore`
- Modify: `CLAUDE.md`

- [ ] **Step 1: 初始化 Git 仓库**

```bash
git init
```

- [ ] **Step 2: 创建 .gitignore**

Create `.gitignore`：

```
# OS
.DS_Store
Thumbs.db

# Editor
*.swp
*.swo
*~
.vscode/
.idea/

# Claude Code
.claude/
```

- [ ] **Step 3: 编写项目 CLAUDE.md**

将项目 `CLAUDE.md` 更新为：

```markdown
# 小说多 Agent 深度讨论系统

## 项目概述
纯 Claude Code 原生的多 Agent 讨论系统，通过 Skills 流水线对小说创意进行深度讨论和打磨。

## 使用方式
```
/novel-discuss --input input/story-idea.md --depth 3 --extra-agents "阿加莎·克里斯蒂,马伯庸"
```

## 项目结构
- `skills/novel/agents/` — 角色定义文件
- `input/` — 小说思路输入文件
- `docs/novel-discussion/` — 讨论输出目录
- `~/.claude/skills/novel-*/` — Skill 定义文件（用户本地）

## 设计文档
- `docs/superpowers/specs/2026-04-07-novel-multi-agent-discussion-design.md`
```

- [ ] **Step 4: 初始提交**

```bash
git add .gitignore CLAUDE.md docs/superpowers/
git commit -m "chore: 初始化项目，添加设计文档和规格"
```

---

### Task 9: 端到端测试

用示例输入文件运行完整流程，验证系统工作。

- [ ] **Step 1: 运行测试**

在 Claude Code 中执行：

```
/novel-discuss --input input/story-idea-example.md --depth 1
```

使用 depth=1 做最小测试，验证：
- 输入摘要是否正确生成
- 4 个分析师是否并行派遣并各自输出
- 分析 digest 是否正确压缩
- 辩论 1 轮是否正常（推进派 → 质疑派）
- 辩论 digest 是否正确
- 审查 1 轮是否正常（大胆派 → 稳健派 → 读者代言人）
- 审查 digest 是否正确
- 主编是否产出完整的设计文档
- 所有文件是否在正确位置

- [ ] **Step 2: 检查输出质量**

读取 `04-final-design.md`，检查：
- 九大维度是否完整
- 内容是否具体（非模板占位符）
- 讨论纪要是否引用了实际的讨论内容

- [ ] **Step 3: 修复发现的问题**

根据测试结果修改 Skill 文件。

- [ ] **Step 4: 运行 depth=3 完整测试（可选）**

如果 depth=1 测试通过，可选择运行 depth=3 测试验证多轮辩论的收敛质量。

- [ ] **Step 5: Commit 修复**

```bash
git add -A
git commit -m "fix: 根据端到端测试修复 Skill 文件"
```

---

## 执行顺序

```
Task 8（Git 初始化）
    ↓
Task 1（角色定义）
    ↓
Task 2 / Task 3 / Task 4 / Task 5（四个子层 Skill，可并行）
    ↓
Task 6（主编排器 Skill，依赖前四个 Skill 的文件路径确定）
    ↓
Task 7（示例输入文件）
    ↓
Task 9（端到端测试）
```
