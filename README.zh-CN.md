# grounded-thesis-docx

[中文](./README.zh-CN.md) | [English](./README.en.md)

## 简介

这是一个面向 Codex 的本地 skill，用于把“真实项目代码 + 学校模板 + 中期/前期材料”落地成可交付的中文毕业论文 DOCX。

它不是普通的论文写作说明，而是一套偏交付的工作流，核心能力包括：

- 按 `lunwen` 逻辑先锁输入、锁事实、锁目录、锁字数
- 基于模板生成 Word 成稿
- 写入自动目录字段
- 写入可编辑 OMML 公式
- 做安全 AIGC 润色，不改技术事实
- 生成后自动审查并回修生成器

## 适用场景

- 你有真实项目工作区，希望直接生成毕业论文
- 你有学校模板、写作指南、任务书、中期报告、前期报告、答辩 PPT
- 你需要 `.docx` 最终成稿，而不是只要 Markdown
- 你希望论文“贴合代码”，并且能自动检查结构、格式、公式和引用

## 仓库结构

- `SKILL.md`：skill 主说明
- `agents/openai.yaml`：skill UI 元信息
- `references/auto-review-checklist.md`：自动审查清单
- `references/aigc-polish.md`：安全 AIGC 润色规则
- `references/task-input-template.md`：固定开题输入模板

## 快速开始

1. 把本仓库内容放到你的 Codex skills 目录，或按你自己的方式接入本地 skill。
2. 开新论文任务时，直接复制 `references/task-input-template.md` 里的固定模板。
3. 在 Codex 中使用：

```text
使用 $grounded-thesis-docx，基于当前项目、学校模板和参考材料生成并自动审查毕业论文 DOCX。
```

## 使用说明

详细用法见：

- [中文使用说明](./docs/USAGE.zh-CN.md)
- [English Usage](./docs/USAGE.en.md)

