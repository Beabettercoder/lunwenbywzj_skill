# Grounded Thesis DOCX Auto-Review Checklist

Use this checklist after generating a thesis `.docx` from a real project workspace.

## 1. Structure

- Are the required front pages present: cover, statements, Chinese abstract, English abstract, TOC?
- Are the required body chapters present and in the correct order?
- Do `Heading 1/2/3` paragraphs show the intended text without duplicated numbering?
- If the school requires the TOC to stop at level 2, does the field use `TOC \o "1-2"`?

Common failure signatures:

- duplicated chapter title in one heading
- `4.23.2 ...`
- chapter number and chapter title out of sync
- TOC pasted as plain text instead of a field

## 2. Formatting

- Are margins and header/footer distances explicitly set from the writing guide?
- Are odd and even page headers/footers configured when the school wants outside page numbers?
- Are paragraph indents, line spacing, and heading sizes explicitly set instead of inherited from dirty template styles?
- Is the abstract within the school word-count range?

Common failure signatures:

- Template margins survive because the generator never overwrote them.
- Body paragraphs inherit unexpected numbering or spacing from `Normal`.
- The Chinese abstract is too long because it was written as a mini-introduction.

## 3. Equations

- Are formal equations real Word OMML objects instead of screenshots?
- Do equation numbers exist and follow chapter numbering such as `(3.1)`?
- Are equation numbers continuous and right-aligned?

Common failure signatures:

- Equation text appears in plain paragraphs with ASCII parentheses only.
- OMML exists for some equations but numbering is missing or duplicated.

## 4. References

- Are all in-text citations backed by reference entries?
- Are the citation numbers continuous?
- Are there references in the final list that are never cited?
- Did proposal-only or unimplemented topics leak into the main method chapters as if they were real?

Common failure signatures:

- Missing citation numbers inside the used range
- reference list padded with irrelevant deployment, pruning, or quantization papers not used by the actual implementation

## 5. Grounding

- Does each core method section map to code, configs, outputs, or report materials?
- Do dataset sizes, split counts, metrics, and demo results match real files?
- Are synthetic architecture figures grounded in the real pipeline rather than imagined modules?

Common failure signatures:

- A chapter describes capabilities absent from the repo.
- Experimental conclusions mention gains not supported by the recorded metrics.
- Figures look polished but have no source in the workspace.

## 6. Asset Integrity

- Did every figure path resolve during generation?
- If not, was a grounded fallback composed from real outputs?
- Are result graphics real outputs rather than recreated approximations?

Common failure signatures:

- generation fails on a hard-coded asset glob
- caption exists but the image is missing
- confusion matrices or UI shots are replaced with fake placeholders

## 7. Delivery

- Was the final file written to the user-requested output path?
- Was a repo-side copy kept for reproducibility when appropriate?
- Was an audit summary produced when the task was large enough to justify it?

## 8. AIGC Tone Review

- Did the final prose keep the project facts unchanged after polish?
- Were repetitive sentence templates reduced?
- Did the text remove empty innovation claims and generic filler?
- Did the rewrite preserve technical anchors such as model names, metrics, and citations?

Common failure signatures:

- the text sounds smoother but specific evidence disappeared
- numbers or claims changed during "polish"
- paragraphs became vague after rewriting

Read `aigc-polish.md` when this review fails.

## 9. If A Problem Is Found

Default repair order:

1. Fix the generator or source data path.
2. Regenerate the document.
3. Re-run the audit.
4. Report what changed and what residual risk remains.

Do not patch the generated `.docx` by hand if the same issue will recur on the next generation.
