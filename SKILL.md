---
name: grounded-thesis-docx
description: Use when the task is to turn a real software, CV, ML, or systems project plus school templates and report materials into a grounded Chinese graduation-thesis DOCX. Trigger for code-to-thesis writing, lunwen-style chapter planning, Word final delivery, editable OMML formulas, template-constrained formatting, safe automatic AIGC-tone reduction, thesis auto-review, or regenerate-and-fix loops after document audit.
---

# Grounded Thesis DOCX

## Overview

This skill is for end-to-end thesis delivery where the document must stay grounded in a real workspace, real outputs, and a real school template. It combines `lunwen`-style thesis workflow discipline with deterministic `.docx` generation, safe automatic AIGC-tone reduction, and post-generation audit.

Use this skill when the user wants "real project + school template + Word final + auto-review" in one workflow.

## When To Use

- The thesis or graduation-design report must be written from an existing codebase or experiment workspace.
- The final deliverable must be a `.docx`, not just Markdown.
- The user provides a school template, writing guide, mid-report, proposal, PPT, or prior draft as source material.
- The document needs editable formulas, an automatic TOC field, page numbering, or strict formatting.
- The user wants the generated thesis reviewed and repaired after generation.
- The user wants the thesis wording naturalized to reduce obvious AIGC tone without changing technical facts.

Do not use this skill for pure brainstorming, topic selection, or lightweight text polishing when no final DOCX delivery is required.

This skill should borrow the `lunwen` workflow for input locking, fact freezing, chapter planning, and word-count control. For generic `.docx` editing without thesis-specific constraints, use `doc`.

## Workflow

### 1. Lock Inputs First

Confirm the concrete paths and output contract before writing:

- School template path
- Writing guide path
- Output `.docx` path
- Workspace or repo root
- Reference source paths such as proposal, mid-report, slides, or prior draft

If the user wants a repeatable kickoff format, use the template in `references/task-input-template.md` and ask them to fill it directly instead of free-form chatting.

If the user names a target output file, write there. Also keep a repo-side copy under `output/doc/` when working in a code workspace so the result is reproducible.

### 2. Freeze Project Facts Before Writing

Read the workspace, scripts, configs, metrics, and reports first. Build a fact base that later chapters must obey.

Non-negotiable rules:

- Prefer repo artifacts over memory.
- Treat metrics, dataset sizes, model names, and file paths as unstable until verified.
- Do not describe unimplemented features as completed work.
- If a feature only appears in task books or early proposals but not in the repo, move it to limitations or future work.

### 3. Run the Lunwen Logic First

Before building the Word deliverable, explicitly apply the `lunwen` logic:

- lock the template, guide, and sample-material priority
- freeze project facts
- define the chapter outline
- define chapter word-count targets
- define the figure, table, and reference plan

Do not jump straight into DOCX generation from raw user instructions. The prose plan must be stable first.

### 4. Define the Delivery Plan

Before heavy writing or generation, lock these items:

- Chapter structure aligned to the actual project
- Figure and table sources
- Formula list
- Reference pool source and pruning rule
- Output path
- Audit targets

If the task is substantial, give the user one concise plan, then move into implementation instead of staying in discussion mode.

### 5. Prefer a Deterministic DOCX Builder

When the document is large or formatting matters, build or update a generator under the repo, typically `tools/build_*docx.py`.

Recommended pattern:

- Copy from the provided school template.
- Use `python-docx` for structured generation.
- Set margins, headers, footers, spacing, fonts, and indents explicitly.
- Write TOC as a field, not plain text.
- Write formulas as OMML Word equations, not screenshots.
- Keep metrics, tables, references, and constants loaded from real files where possible.

Do not rely on contaminated template styles. A common failure case is template heading styles carrying numbering that collides with hand-authored chapter numbers. If that appears, strip numbering from `Heading 1/2/3` styles before writing new headings.

### 6. Ground Figures and Tables

Prefer real project outputs:

- Existing confusion matrices, charts, screenshots, logs, or runtime outputs
- Report data already present in mid-report or proposal
- Real UI screenshots or deterministic frames extracted from generated videos

Only synthesize figures such as architecture diagrams or pipeline diagrams when they directly mirror the real implementation. Do not fabricate experiment-result graphics.

If an expected asset path is missing, either:

- compose a grounded substitute from existing outputs, or
- explicitly downgrade the figure plan and state the residual gap.

### 7. Encode the Working Style

The collaboration pattern for this skill is:

- Start with a short statement of what will be implemented first.
- Gather context fast, then stop exploring and build.
- Prefer implementation over abstract discussion once the task is clear.
- Before file edits, say what is about to change.
- After generation, run an audit instead of assuming the document is correct.
- When the audit finds a problem, fix the generator first, regenerate second, re-check third.

The skill should feel direct, grounded, and iterative.

### 8. Run Safe Automatic AIGC Polish

Automatic AIGC polish is allowed only after the facts, structure, references, formulas, and experiment results are already frozen.

Non-negotiable polish rules:

- do not change metrics, dataset sizes, file paths, model names, formulas, or citations
- do not add claims that are not grounded in the workspace
- do not rewrite technical content into vague generalities
- do not remove necessary terminology just to sound less synthetic

Preferred polish actions:

- reduce repeated sentence templates
- break overly symmetric paragraph structure
- replace inflated transition stacks with direct causal wording
- remove empty praise, empty innovation claims, and generic summary fillers
- vary sentence openings while preserving technical meaning

Read `references/aigc-polish.md` when the user explicitly asks for reduced AIGC tone, more natural thesis language, or a final anti-template polish pass.

### 9. Auto-Review Before Closing

Always audit the generated `.docx`. At minimum, check:

- chapter structure and heading hierarchy
- TOC field presence
- section layout and margins
- page-number scheme
- OMML equation presence and numbering continuity
- citation continuity and reference coverage
- abstract length
- placeholder or template residue
- heading-number contamination from the template
- obvious AIGC-tone residue after polish

Read `references/auto-review-checklist.md` when you need the full review checklist and the common failure signatures.

### 10. Close With Artifacts and Risks

The final response should include:

- the output document path
- any repo-side copy path
- the main checks that passed
- the residual risks that were not machine-verified

If render-level inspection was not possible because Word, LibreOffice, or PDF rendering tools were unavailable, say so explicitly.

## Output Contract

When this skill is used well, the result is usually:

- a generated or regenerated `.docx`
- a reproducible generator script in the workspace
- optionally a post-polish pass that preserved all technical facts
- optionally an audit report under `output/doc/`

Prefer fixing the generator over hand-editing the final file. Hand edits are acceptable only for very small, isolated corrections.
