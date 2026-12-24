---
name: project-readme
description: Use when writing, improving or reviewing a project, package or workspace README, including the first README for a new project. Explain why it exists and how it works in plain language, with enough technical detail for specialists to judge when to use it.
license: MIT
---

# Project README

Even a short README should explain **why the project exists** and **how it
works**. Start with a situation someone outside the field can recognize.
Then give specialists a concrete reason to choose the approach and enough
evidence to judge its limits. Let both readers follow the same example.

## Example opening for a fictional photo tool

> Combining two photo collections can leave you with several copies of the
> same file under different names. Photo Pairs shows you which files are
> identical so you can decide which to keep. It leaves every file in place.
>
> Photo Pairs groups files by size, then compares files of the same size
> byte for byte. Renaming a photo still produces a match. Changing only
> the date stored inside the file breaks the match, even if the pictures
> look identical.

The first paragraph explains the stakes. The second gives a precise matching
rule. An archivist can see why it suits a search for exact copies and where
a search for visually similar images would need a different approach.

## Find the reason to use the project

- Identify who needs the project and what they are trying to do. Read the
  docs, project instructions and a representative example, use site or test.
  Look for a recurring failure, manual step, unanswered question or constraint
  that makes the project useful. Describe the observable need. Attribute
  historical motives or claims about alternatives only when documented.
- Trace one real case from the public entry point to its outcome. Follow the
  input or action through the decisive rule, transformation or design choice.
  Explain **how that choice solves the problem**. A list of technologies or
  setup steps alone leaves this question open.
- Check the target version. Distinguish what ships today from plans and
  experiments. Resolve conflicts against the relevant implementation, tests
  and release artifacts. If the purpose is still ambiguous, ask a focused
  question or flag the gap in the handoff. Never invent a founding story,
  performance number or readiness claim.

## Explain the design in plain language

Put the problem, what changes for the user and the basic idea near the top,
before setup or a feature catalog. Use familiar words and concrete verbs.
Describe an unfamiliar concept by what it does, then introduce the exact
term if readers will need it. Keep the conditions that make the claim true.

Choose a detail that could change an expert's decision. It might be a
guarantee, compatibility requirement, design tradeoff or measured result.
Explain when it matters and give a concrete limit or counterexample.
Link directly to the relevant test, specification, design note or benchmark
when available. Include the workload and baseline for performance comparisons.

## Show the first useful result

Reuse the opening case for the shortest practical demonstration. Include
the prerequisites, starting directory and sample input the reader actually
needs. Show what success looks like and what the result means. Explain
material costs, side effects or irreversible steps before the action.

| Reader | Useful first result |
|---|---|
| Library user | A minimal public call with a concrete return value or handled error |
| CLI or service user | A command or request using an available fixture, with the significant output |
| Application user | An action in the interface and the visible change it produces |
| Workspace contributor | How the parts cooperate on one task and which package to start in |
| Research, data or documentation reader | One question answered by a result, record or worked passage, with a path to inspect the evidence |

Keep the project's language, voice, working links, important warnings and
required notices. For a generated README, edit its source. Link to deeper
setup, design and contribution guides where readers need them. Add a diagram
only when it makes a relationship easier to follow. Cut boilerplate and
sections that merely repeat the opening.

## Check both perspectives

1. Can someone **outside the field** retell the problem, what changes and
   how it happens from the opening alone, without looking up an acronym?
2. Can **a specialist** explain why they would pick this project for a
   particular case, when they would pass and where they could verify the
   deciding claim?

If swapping in a neighboring project's name still works, replace a generic
claim with a concrete detail. Adapt the length and headings to the project.

Walk the first example in order from the stated starting point. Run safe,
available steps and compare the actual result with the text. Check links,
anchors and paths in the intended renderer. Report material gaps in verification
to the requester. For a review, cite the affected passage, explain where the
reader gets stuck and suggest the smallest useful repair. Respect a request
for a review or a narrow edit without rewriting unrelated sections.
