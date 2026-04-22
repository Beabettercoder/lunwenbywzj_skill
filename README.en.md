# grounded-thesis-docx

[中文](./README.zh-CN.md) | [English](./README.en.md)

## Overview

This is a local Codex skill for turning a real code project, school thesis template, and report materials into a grounded Chinese thesis DOCX.

It is not just a writing note. It is a delivery-oriented workflow with:

- `lunwen`-style input locking, fact freezing, and chapter planning
- template-based Word generation
- automatic TOC fields
- editable OMML equations
- safe AIGC-tone reduction without changing technical facts
- auto-review and regenerate-and-fix loops

## Best Use Cases

- You already have a real software or ML/CV/systems project workspace
- You have a school template, writing guide, proposal, mid-report, or slides
- You need a final `.docx`, not just Markdown
- You want the thesis to stay grounded in the actual repo and outputs

## Repository Structure

- `SKILL.md`: main skill instructions
- `agents/openai.yaml`: UI metadata
- `references/auto-review-checklist.md`: auto-review checklist
- `references/aigc-polish.md`: safe AIGC polishing rules
- `references/task-input-template.md`: fixed kickoff input template

## Quick Start

1. Place this repository content into your local Codex skills directory, or import it into your own local skill setup.
2. Start a new thesis task with the fixed template in `references/task-input-template.md`.
3. Invoke it in Codex with a prompt such as:

```text
Use $grounded-thesis-docx to generate and auto-review a grounded Chinese thesis DOCX from my real project, school template, and report materials.
```

## Usage Guide

See:

- [中文使用说明](./docs/USAGE.zh-CN.md)
- [English Usage](./docs/USAGE.en.md)

