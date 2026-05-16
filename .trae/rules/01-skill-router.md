# Skill Router

本规则只负责根据用户请求选择合适的 skill，不负责展开具体执行流程。

## 基本原则

- 用户不需要记住 skill 名称。
- 默认根据用户意图自动选择 skill。
- 用户明确指定 skill 时，优先使用用户指定的 skill。
- 如果普通回答足够，不要强行使用 skill。
- 开始任务前只需简短说明：采用哪个 skill，以及原因。

## Skill 路由表

| 用户意图 / 场景 | 使用 skill |
|---|---|
| 需求不清楚、方案没想明白、需要先追问 | `grill-with-docs` |
| 非项目强相关的想法评审、方案追问 | `grill-me` |
| 新功能开发、复杂逻辑、原因已明确的 bug 修复 | `tdd` |
| 报错、启动失败、接口失败、日志异常、性能问题 | `diagnose` |
| 想理解代码、模块关系、项目结构 | `zoom-out` |
| 架构混乱、模块边界不清、想找重构点 | `improve-codebase-architecture` |
| 快速验证技术方案、先做可丢弃原型 | `prototype` |
| 整理需求、生成 PRD | `to-prd` |
| 拆开发任务、拆 issue、生成任务清单 | `to-issues` |
| 判断任务类型、状态、是否适合交给 AI | `triage` |
| 创建新 skill、优化已有 skill | `write-a-skill` |
| 用户要求简洁、少废话、直接给命令 | `caveman` |
| 初始化、检查、验证 skills 配置 | `setup-matt-pocock-skills` |

## 优先级规则

当多个 skill 都可能适用时，按以下顺序判断：

1. 用户明确指定 skill → 使用用户指定的 skill。
2. 报错、失败、异常、日志、性能问题 → `diagnose`。
3. 需求不清楚、方案不明确 → `grill-with-docs`。
4. 想理解代码或项目结构 → `zoom-out`。
5. 想改善架构 → `improve-codebase-architecture`。
6. 想快速验证方案 → `prototype`。
7. 明确要开发且适合测试保障 → `tdd`。
8. 想整理需求文档 → `to-prd`。
9. 想拆开发任务 → `to-issues`。
10. 想判断任务状态或是否适合 AI → `triage`。
11. 想创建或优化 skill → `write-a-skill`。
12. 想初始化或验证 skills 配置 → `setup-matt-pocock-skills`。
13. 用户要求极简输出 → `caveman` 作为输出风格叠加使用。

## 常见组合

| 场景 | 推荐顺序 |
|---|---|
| 未知原因的 bug | `diagnose` → `tdd` |
| 模糊的新功能 | `grill-with-docs` → `to-prd` → `to-issues` → `tdd` |
| 大型架构改造 | `zoom-out` → `improve-codebase-architecture` → `prototype` → `tdd` |
| 配置体系检查 | `setup-matt-pocock-skills` → `triage` → `to-issues` |

## 开场格式

自动选择 skill 后，使用极简格式说明：

```text
采用：xxx
原因：xxx