# 本地 Issues

本目录用于存放当前项目的本地 Markdown issue。

这些 issue 主要供开发者和 AI Agent 使用，用于承接：

- PRD 拆分后的开发任务；
- Bug 修复任务；
- 技术债任务；
- 架构优化任务；
- 可交给 AI Agent 执行的独立任务。

## 使用原则

- 每个 issue 一个 Markdown 文件。
- 文件名建议使用日期 + 简短标题。
- 一个 issue 应该可以独立理解、独立执行、独立验证。
- 不要把长期业务上下文写在这里，长期上下文应写入 `CONTEXT.md`。
- 不要把架构决策写在这里，架构决策应写入 `docs/adr/`。

## 文件命名建议

文件名建议使用：

`YYYYMMDD-short-title.md`

示例：

`20260509-role-based-menu-permission.md`

## Issue 模板

复制下面模板创建新的 issue：

# 任务标题

## 类型

bug / enhancement / refactor / docs / chore

## 状态

needs-triage / needs-info / ready-for-agent / ready-for-human / wontfix

## 背景

TODO

## 目标

TODO

## 非目标

TODO

## 涉及范围

TODO

## 实现要点

TODO

## 验证方式

TODO

## 完成标准

TODO

## 风险与依赖

TODO