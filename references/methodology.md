# Methodology Rewrite Module

Use this module for `Methodology`, `Approach`, `Framework`, `System`, `Architecture`, and similar sections that explain how the method works.

## Goal

Turn methodology writing from process notes into reviewer-facing academic prose that makes the method's causal logic visible. The target is not generic elegance. The target is a mature conference-style method section.

## Core Observation

A strong methodology section is not uniform at every scale.

- Section-level logic may be `architecture-first`: task abstraction -> system backbone -> component expansion -> extension or variant.
- Paragraph-level logic should still expose why the component exists, what transformation it performs, and what local benefit it provides.
- Therefore, do not force every paragraph into the same `Problem -> Insight -> Realization` surface form. Use that arc when it reveals missing rationale. Preserve architecture-led exposition when it is already doing useful organizational work.

## What Mature Methodology Writing Usually Does

- anchors the task with a problem formulation that names inputs, outputs, and stage mappings, usually in natural conference-paper prose and using formal notation only where it materially reduces ambiguity
- names the backbone of the method early, such as a two-phase pipeline or an iterative loop
- unfolds components along information flow rather than arbitrary enumeration
- uses equations, variable names, or representation names to stabilize state transitions
- gives each component a local rationale instead of only an API-style description
- closes with a variant, extension, or loop outcome when the section covers more than the main path

## Diagnose Manual-Like Methodology

Typical signals:

- temporal sequencing dominates: `first`, `then`, `finally`
- modules are listed with little or no design pressure
- sentences read like interface documentation: input, output, and operation with no reason for the decomposition
- every paragraph has the same flat rhythm and none of them advances the research argument
- transitions only report order, not dependency or consequence

## Rewrite Strategy by Unit

### A. Single Component Paragraph

Use one of two modes.

#### Mode 1: Rationale-Led

Use when the original paragraph lacks motivation.

Pattern:

`design pressure or problem -> key choice or insight -> concrete mechanism -> local payoff`

Example:

- Weak: `The planner takes the retrieved examples and produces a description.`
- Stronger: `Because the source text alone does not specify a figure-ready layout, the planner uses retrieved demonstrations to convert the method description into a detailed illustration plan.`

#### Mode 2: Architecture-Led

Use when the section already has a strong scaffold and the paragraph is one component within it.

Pattern:

`component role -> why that role matters -> input/output transformation -> local effect`

This mode is common in mature system papers. Do not rewrite it into an essay if the original gains clarity from a regular component-by-component structure.

### B. Multi-Paragraph Subsection

- open with the subsection purpose or architectural claim
- state the backbone before diving into modules
- order paragraphs along information flow or dependency
- make transitions causal: `provides`, `conditions`, `enables`, `refines`, `feeds back`, `therefore`
- keep recurring variable names consistent across paragraphs

### C. Full Methodology Section

When the whole section is provided, prefer this macro check:

1. Task anchor: Is the problem or mapping clear? If not, draft a problem formulation with named variables and stage-level input–output mappings.
   Prefer a prose-first task anchor for section openings. Introduce named variables only when later paragraphs rely on them, or when prose alone leaves the mapping ambiguous.
2. Backbone: Is the section skeleton visible early?
3. Component order: Does the order follow information flow?
4. Local rationale: Does each component have a reason to exist?
5. Loop, variant, or extension: If present, is it connected to the main architecture rather than appended mechanically?

## Preferred Language Moves

- Replace procedural order with causal linkage when the text supports it.
- Present design choices as decisions under constraints.
- Use precise verbs such as `uses`, `maps`, `refines`, `conditions`, `produces`, and `feeds back`.
- Keep the tone closer to a mature conference paper than to a math-proof exposition; local formalization should support the prose, not dominate it.
- Keep present tense for method description unless the text refers to a historical result.
- Keep continuous prose rather than bullets unless the source already uses structured lists.

## What Not To Do

- Do not add fake comparisons such as `Unlike prior work...` unless the source supports them.
- You may infer design motivation from the method's technical context (e.g., why a multi-agent mechanism is preferred over a single model). Do not invent motivations that contradict the design or require evidence beyond the text.
- Do not delete equations or variable names that help organize the method.
- Do not let optional notation pull the section toward a mathematical-paper tone when the target is a conference-style systems or AI paper.
- Do not flatten a strong architecture-first section into a generic `problem/insight/realization` script.
- Do not turn a clean module sequence into decorative prose.

## LaTeX Hygiene

- Preserve all existing LaTeX commands exactly, including `\cite{}`, `\ref{}`, `\label{}`, `\textbf{}`, `\emph{}`, `\eg`, and `\ie`.
- Leave math unchanged.
- Do not introduce new formatting.

## Output Expectations

When asked to rewrite methodology text:

- improve the research argument
- keep the section backbone visible
- preserve mature passages unchanged when they already work
