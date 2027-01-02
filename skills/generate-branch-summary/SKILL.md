---
name: generate-branch-summary
description: Summarize a feature or fix branch in a root-level summary.md with diagrams covering every meaningful change.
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
- include at least one ASCII diagram and cover every applicable perspective described below
- include a table for test coverage changes when multiple test files are affected

## Required visual coverage

Before writing, map each meaningful change in the diff to the questions a reviewer needs to answer. **Use every applicable diagram type**, not just one representative flow for the branch. A subsection can contain several diagrams; combine views only when each remains easy to follow.

| Review question | Diagram to include |
| --- | --- |
| What changed for callers or users? | Before/after comparison, API flow or UI sketch |
| Which components interact, and who owns what? | Architecture, dependency or ownership map |
| Where do values go, and how are they transformed? | Data flow, schema mapping or resource balance |
| Who acts first, and what happens across boundaries? | Sequence diagram or swimlanes |
| What governs a decision or failure? | Branching flowchart with guards, fallback and rejection paths |
| What persists, changes state or gets cleaned up? | State machine or lifecycle diagram with reset and terminal paths |
| When do events happen or overlap? | Timeline, scheduling or concurrency diagram |
| How does a change reach its destination? | Build, deployment, rollout or migration pipeline |

Use other diagram types when the diff calls for them. For a small or documentation-only change, show the concrete before/after or affected structure rather than inventing runtime behavior.

Use fenced `text` blocks with short labels, aligned columns and explicit arrow directions. Label illustrative values and distinguish them from measured results. Keep diagrams beside the relevant prose, never in a detached gallery.

Before finishing, verify every `###` under `## Main changes` contains a diagram, every meaningful change has visual coverage, and all arrows, conditions and outcomes match the diff. A table or prose alone does not satisfy this requirement.

## Content rules

- Focus on meaningful behavioral and architectural changes
- Do not describe minor refactors, renames, or formatting changes
- Keep each diagram focused on a distinct review question. Use prose for motivation and impact, not a line-by-line retelling of the diagram.
- When describing publish or lifecycle changes, summarise ownership transfer and terminal cleanup clearly
- If the branch is one part of a series, include only the delta introduced in this part
