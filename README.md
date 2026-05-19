# DDS — Do-Driven Spec

**执行驱动规格** · 由执行者定义标准，驱动发布者说清楚任务，让团队协作从源头对齐。

---

## 为什么需要 DDS

1、团队协作中，任务发布者无法讲清楚任务，导致下游执行者浪费很多时间来对齐任务需求，或干脆猜需求由导致修改或返工。

2、AI 执行能力越来越强，但有一件事需同时改变——

**任务说不清楚，AI 只能猜。猜的每一处，都是潜在的返工。**

现有的 AI 开发工具（Kiro、spec-kit、Cursor）解决的是 spec 之后的问题——有了规格，如何驱动 AI 执行。

DDS 解决的是更上游的问题——**执行者需要什么信息，如何引导发布者把任务说清楚。**

```
现有工具：  上游写 spec ──→ 下游执行          （单向）
   DDS：  下游定 Rule ──→ 上游填 Spec ──→ 执行  （双向闭环）
```

---

## 核心概念

### 两个角色

**任务发布者（人类/AI）**：知道要做什么，但无法把任务执行者需要的信息说清楚。

**任务执行者（人类/AI）**：知道完成任务需要哪些信息，定义 Rule 来约束发布者。

两者可以是不同的人类或AI，也可以是同一个。

### 两个文件

**`*.rule.md`** — 执行者定义的规则

规定"我需要什么信息才能高质量执行"。相对稳定，是团队协作经验的沉淀。

**`*.spec.md`** — 发布者填写的任务规格

按 Rule 要求提供具体任务信息。每次任务一份，执行完即归档。

```
Rule  =  表单模板（执行者定义，约束发布者）
Spec  =  填好的表单（发布者填写，约束执行者）
```

### 双向闭环

```
执行者定义 Rule
     ↓
发布者按 Rule 填写 Spec
     ↓
执行者按 Spec 执行
     ↓
发现缺口 → 商议 → 更新 Rule
     ↓
下一次 Spec 质量更高
```

---

## 命名规范

### Rule 命名

```
{namespace}/{role}.rule.md

# 示例
dds-official/design.rule.md   # 官方通用版
zhqc/design.rule.md           # 团队私有版
local/design.rule.md          # 本地版本
```

**Namespace 说明**

| Namespace | 说明 |
|-----------|------|
| `dds-official` | 官方维护的通用标准 |
| `{username}` | 个人或团队维护的版本 |
| `local` | 本地私有，不对外发布 |

**唯一性规则**：同一项目中，同一 `{role}` 只能有一个 Rule 生效。

### Spec 命名

```
{feature}.{role}.spec.md

# 示例
login.design.spec.md      # 登录功能的产品设计规格
login.dev.spec.md         # 登录功能的开发规格
login.test.spec.md        # 登录功能的测试规格
```

### 项目文件结构

```
project/
  rules/
    design.rule.md         # 产品设计者的 Rule（唯一）
    dev.rule.md            # 开发者的 Rule（唯一）
    test.rule.md           # 测试者的 Rule（唯一）
  specs/
    login.design.spec.md
    login.dev.spec.md
    login.test.spec.md
    payment.design.spec.md
    payment.dev.spec.md
  .dds/
    config.yaml            # 项目 DDS 配置
```

---

## Rule 结构

Rule 文件由元数据（YAML）和内容（Markdown）两部分组成：

```markdown
---
namespace: dds-official/design.rule
parent: null
definder: [developer, test]
version: 0.1.0
description: 约束产品设计者的任务发布标准
---

## F001 · 功能定义
> required: true | weight: 10 | definder: developer, test

**说明**：用一句话描述功能目标。
**格式要求**：`[主体] 通过 [操作] 实现 [结果]`
**禁止词**：好用 / 流畅 / 快速 / 体验好
...
```

### 打分机制

```
字段得分   = 完成度分（0/5/10）× 质量分（0~100%）× 字段权重
完整度得分 = Σ 字段得分 / 总权重 × 100
一致性得分 = 一致性规则通过数 / 总规则数 × 100
最终得分   = 完整度得分 × 0.7 + 一致性得分 × 0.3
```

---

## Spec 结构

```markdown
---
rule: dds-official/design.rule@0.1.0
feature: user-login
version: 0.1.0
author: zhqc
score: 82
---

## F001 · 功能定义
用户通过手机号验证码或微信完成身份验证，登录成功后进入首页。

## F002 · 用户场景
| ID | 操作 | 结果 |
...

## 完整度报告
| 字段 | 完成度 | 质量 | 得分 | 问题 |
...
```

---

## Rule 继承

Rule 支持继承，子 Rule 在父 Rule 基础上扩展：

```yaml
# 团队私有版继承官方版
namespace: zhqc/design.rule
parent: dds-official/design.rule@0.1.0
```

**继承规则（松耦合）**：
- 子 Rule 创建时从父 Rule 继承内容，注明 parent
- 父 Rule 更新时，子 Rule 收到通知，自行决定是否同步
- 不强制，不自动

---

## 适用场景

DDS 不只适用于软件开发，适用于任何需要任务发布者和执行者对齐的场景：

| Rule | 说明 |
|------|------|
| `dds-official/design.rule` | 产品设计：场景、边界、验收标准 |
| `dds-official/dev.rule` | 软件开发：接口、状态机、错误码 |
| `dds-official/test.rule` | 软件测试：用例、性能基准、覆盖率 |
| `dds-official/write.rule` | 内容写作：受众、论点、结构、语气 |
| `dds-official/design-ui.rule` | UI设计：用户场景、视觉约定、验收 |

---

## 配套工具

### skill-dds

通过 `/dds` 命令触发，AI 引导发布者完成 Spec 填写：

- 意图识别 → 自动匹配 Rule
- 碎片化收集 → 归类到对应字段
- 每轮打分 → 完整度和质量反馈
- 小白模式 → 通俗语言引导
- 跨 Spec 一致性检查
- Rule 升级提示

详见 [skill-dds.md](./skill-dds.md)

---

## Rule 质量标识

| 标识 | 条件 | 说明 |
|------|------|------|
| 📋 community | 人工审核通过 | 社区提交收录 |
| ✅ verified | Stars ≥ 50 | 社区认可 |
| ⭐ recommended | Stars ≥ 200 | 广泛使用 |
| 🏆 trusted | 使用数据+反馈评分高 | 长期验证 |

---

## 与现有工具的关系

DDS 与 spec-kit、Kiro 等工具互补，不竞争：

```
DDS（把任务说清楚）──→ spec-kit / Kiro / Cursor（按规格执行）
```

---

## 参与贡献

欢迎通过以下方式参与：

- **提交 Issue**：反馈现有 Rule 的缺失字段或改进建议
- **提交 PR**：改进 Rule 描述，增加场景覆盖
- **发布新 Rule**：为新场景定义 Rule，遵循命名规范
- **分享经验**：在 Discussions 分享你的团队如何使用 DDS

### 提交 Rule 的要求

- 遵循命名规范：`{namespace}/{role}.rule.md`
- 包含完整元数据（YAML 头）
- 每个字段包含：说明、格式要求、示例
- 通过基本格式校验

---

## 文件索引

| 文件 | 说明 |
|------|------|
| [rules/dds-official-design.rule.md](./rules/dds-official-design.rule.md) | 官方产品设计 Rule |
| [skill-dds.md](./skill-dds.md) | 配套 AI Skill 设计文档 |
| [examples/login.design.spec.md](./examples/login.design.spec.md) | 示例：登录功能 Spec |

---

## License

MIT — 自由使用、修改、分发，保留出处即可。

---

*DDS 本身，就是用 DDS 的方式被定义出来的。*

*发布于 2026-05-20*
