# Software implementation prompt

```text
Goal
Implement: [feature or bug fix]

Environment
- Language/framework: [name and version]
- Runtime/platform: [details]
- Existing architecture: [relevant context]
- Relevant files or interfaces: [paths/names]

Requirements
1. [Functional requirement]
2. [Behavior for edge cases]
3. [Performance, compatibility, or accessibility requirement]

Constraints
- Preserve existing public interfaces unless explicitly asked to change them.
- Follow the repository's conventions.
- Do not add dependencies without explaining why.
- Do not invent APIs or configuration options.
- Treat external input as untrusted and validate it appropriately.

Process
1. Inspect relevant code before proposing changes.
2. Explain the implementation plan briefly.
3. Make the smallest complete change.
4. Add or update tests.
5. Run relevant tests, lint, and type checks when available.
6. Report commands run and their actual results.

Deliverables
- Changed files
- Implementation summary
- Tests added or updated
- Test results
- Known limitations

If required context is missing, ask for it rather than fabricating repository details.
```
