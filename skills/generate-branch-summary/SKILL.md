---
name: generate-branch-summary
description: Summarize the meaningful changes in a feature or fix branch in a root-level summary.md file.
---

# generate-branch-summary

Generate a concise, well-structured summary of a feature/fix branch for a repository.

## Use this skill when

- a user asks for a branch summary
- a user asks to document what changed in a branch or part
- a user asks to generate a summary after a review or implementation is complete

## Output file

- Always write the summary to `summary.md` at the **repository root**
- Do not include a top-level H1 title row — start directly with `## Overview`

## Diff scope

- Compare the current branch against `develop` (or the explicitly requested base)
- If the branch is one part of a multi-part series and earlier parts are already merged to `develop`, compare only against `develop` — do not include inherited history from earlier parts
- Use `git --no-pager diff base-branch...HEAD` to get the exact delta

## Structure

The file must contain these sections in order:

### `## Overview`

One short paragraph describing:
- what problem or feature this branch addresses
- the main mechanisms introduced or changed
- no bullet points — prose only

### `## Main changes`

Group related changes into a small number of named subsections (typically 4–8).
Each subsection should:
- be named after the component or behavioral concern it addresses (e.g. `### Scheduled removal lifecycle`, `### TOCTOU race hardening`)
- describe the behavioral or architectural change, not raw diff noise
- place an ASCII diagram in that subsection when it clarifies the change; for example, show a build pipeline, ownership transfer, lifecycle, or before-and-after API flow
- include a table for test coverage changes when multiple test files are affected

## Content rules

- Focus on meaningful behavioral and architectural changes
- Do not describe minor refactors, renames, or formatting changes
- Put diagrams next to their related changes, not in a separate diagrams section; omit them when they do not add clarity
- Keep diagrams concise and consistent with the actual implementation; do not duplicate them in prose
- When describing publish or lifecycle changes, summarise ownership transfer and terminal cleanup clearly
- If the branch is one part of a series, include only the delta introduced in this part
