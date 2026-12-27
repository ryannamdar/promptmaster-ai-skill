# Prompt optimization workflow

Use this process to improve an existing prompt while preserving its purpose.

## Step 1 — Capture the baseline

Record the original prompt, target model, task, and a representative input. If outputs are available, save them unchanged.

## Step 2 — Diagnose

Review:
- Ambiguous objective or audience
- Missing context or input definitions
- Conflicting or duplicated instructions
- Unclear output format
- Unbounded scope
- Missing edge cases or uncertainty handling
- Unsupported assumptions about the target model

## Step 3 — Prioritize

Rank issues by likely impact. Fix the highest-impact issue first rather than rewriting everything at once.

## Step 4 — Rewrite

Make the objective explicit, add only relevant context, organize steps, define constraints, and specify a verifiable output.

## Step 5 — Compare

Use the same representative input for baseline and revised prompts. Compare both against a fixed rubric:
- Correctness
- Relevance
- Completeness
- Format compliance
- Consistency
- Safety

## Step 6 — Iterate

Change one major factor per iteration where practical. Keep a short record of the change and its observed effect.

## Step 7 — Report honestly

Provide the revised prompt, key changes, evaluation method, and limitations. Distinguish a reasoned improvement from a prompt that has actually been tested.
