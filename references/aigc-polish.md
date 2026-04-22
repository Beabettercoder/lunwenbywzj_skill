# Safe AIGC Polish For Grounded Thesis DOCX

Use this reference only after the thesis facts, structure, citations, formulas, and result tables are already frozen.

## Goal

Reduce obvious machine-written tone without damaging technical accuracy.

The target is not "human-like at any cost." The target is:

- technically stable
- natural enough for thesis reading
- less templated
- still faithful to the project workspace

## Hard Constraints

Never change:

- metric values
- dataset counts
- split descriptions
- formula symbols and numbering
- citation numbers
- file paths, script names, model names, or module names
- the status of implemented versus unimplemented work

Never introduce:

- fake innovation claims
- fake comparisons
- fake deployment claims
- fake robustness claims
- generic filler that weakens the chapter's technical meaning

## Typical AIGC Signals To Reduce

- repeated paragraph openings such as "first", "second", "finally" in every section
- stacked transitions such as "therefore, at the same time, in addition, further"
- overuse of inflated framing like "has important theoretical and practical significance"
- empty phrases that do not add project facts
- perfectly uniform sentence length across a whole paragraph
- chapter endings that only restate the heading with no concrete information

## Preferred Rewrite Moves

### 1. Replace Template Transitions With Real Logic

Weak:

- "Furthermore, in order to improve performance, this paper further adopts..."

Better:

- "Because the single-modality baseline was unstable across scenes, the second phase adds..."

### 2. Compress Empty Praise

Weak:

- "This method has important application value and broad development prospects."

Better:

- "This pipeline supports later dataset expansion and fusion refinement."

### 3. Preserve Technical Nouns

Keep exact technical anchors unchanged:

- `ResNet18`
- `MTCNN`
- `Dlib`
- `solvePnP`
- `EAR`
- `SVM`
- `Random Forest`
- `MLP`
- `track_id`

### 4. Break Over-Symmetric Paragraphs

If three consecutive sentences follow the same template, vary the syntax but keep the logic order.

### 5. Prefer Concrete Cause-Effect Sentences

Better thesis prose usually becomes more natural when it says:

- what happened
- why it matters
- what constraint it creates next

instead of looping through abstract evaluation language.

## Safe Polish Order

1. Freeze facts.
2. Freeze formulas, tables, and references.
3. Polish body paragraphs only.
4. Re-check citations, numbers, and chapter claims.
5. Run the document audit again.

## Do Not Polish These Aggressively

- formula blocks
- table captions
- figure captions
- reference list
- dataset statistics paragraphs with dense numbers
- environment and parameter settings paragraphs

These areas are more likely to be damaged by stylistic rewriting than improved.

## Final Sanity Check

After polish, verify:

- no number changed
- no citation changed
- no chapter heading changed unintentionally
- no implemented/unimplemented boundary moved
- no paragraph became more vague than before
