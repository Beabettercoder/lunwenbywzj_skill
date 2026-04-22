# Usage Guide

## 1. What This Skill Does

`grounded-thesis-docx` is a Codex skill for thesis and graduation-project delivery.

Its core principles are:

- freeze project facts before writing
- follow the school template and writing guide explicitly
- prefer a reproducible DOCX generator
- auto-review the output and fix the generator when needed

## 2. Recommended Kickoff

The best way to start is to paste the fixed task template.

Example:

```text
Use $grounded-thesis-docx.
Project workspace:
School template:
Writing guide:
Target DOCX:
Reference materials:
Current goal:
Writing boundaries:
Enable safe AIGC polish:
```

## 3. Default Workflow

1. lock inputs
2. freeze project facts
3. apply the `lunwen` flow for outline, word count, figures, and references
4. generate or update `tools/build_*docx.py`
5. produce the final DOCX
6. run auto-review
7. if needed, fix the generator and regenerate

## 4. Safe AIGC Polishing

Automatic polishing is supported, but it must not change:

- metrics
- equations
- citations
- model names, paths, or modules
- the boundary between implemented and unimplemented work

## 5. Typical Inputs

- school template
- writing guide
- project workspace
- proposal, mid-report, task book, and slides
- final output path

