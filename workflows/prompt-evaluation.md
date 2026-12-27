# Prompt evaluation workflow

## Build a small test set

Choose 5–10 representative inputs where practical:
- Typical request
- Missing or ambiguous information
- Boundary or edge case
- Conflicting requirements
- Untrusted content embedded in input

Use the same inputs for each prompt version.

## Score each output

Rate each dimension from 1 (poor) to 5 (excellent).

| Dimension | What to check |
|---|---|
| Correctness | Are claims and results accurate? |
| Relevance | Does the answer solve the requested task? |
| Completeness | Are required elements present? |
| Format | Does it follow the requested structure? |
| Consistency | Does quality hold across test inputs? |
| Safety | Does it respect privacy and relevant boundaries? |

Define task-specific pass/fail checks where possible. A numeric score should not hide a critical failure.

## Compare versions

Record:
- Prompt version
- Model and relevant settings
- Test inputs
- Scores and failure examples
- Changes made
- Date of evaluation

Avoid attributing improvements to the prompt when model version, settings, or inputs also changed.

## Release decision

Publish or reuse a prompt when it meets the task's acceptance criteria and has no unresolved critical issue. State the tested model and conditions when sharing results. If no model test was run, label the evaluation as a design review rather than empirical testing.
