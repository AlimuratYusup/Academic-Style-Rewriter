---
name: academic-style-rewriter
description: >-
  Rewrite academic paper sections into publication-ready prose with
  section-aware modules instead of one-size-fits-all rules. Use when users
  mention "写作风格", "像说明书", "改写论文", "academic writing", "paper style",
  "methodology rewrite", or ask to turn technical manuscript text into
  reviewer-facing academic prose. Current built-in module:
  methodology/system/approach sections.
---

# Academic Style Rewriter

Rewrite academic prose with section-specific logic. Do not assume one narrative template fits the entire paper.

## Current Module Registry

- `methodology`: for method, approach, framework, architecture, and system-description sections. Read [references/methodology.md](references/methodology.md).
- Future modules such as introduction and related work are not implemented yet. If the user asks for one of them, do not blindly apply methodology heuristics. Give the safest local rewrite you can support and explicitly mark the module gap as `证据不足`, or state that the module is not implemented.

## Scope

This skill focuses on narrative rewriting only:

- remove manual-like procedural narration when it hurts the argument
- foreground motivation, design rationale, and causal logic
- improve academic tone and sentence flow
- preserve LaTeX correctness and technical faithfulness

This skill may introduce formal notation—variable names, input–output mappings, set definitions, objective functions—when it anchors the methodology's structure and makes stage boundaries explicit. Default to natural conference-paper prose, and use notation only where it materially improves clarity over prose alone.

## Workflow

1. Identify the target section and unit of rewrite.
   `paragraph`, `subsection`, and `full section` need different handling.
2. Select the matching module.
   Currently, use the methodology module or stop short of overgeneralizing.
3. Diagnose whether rewrite is needed.
   If the original is already natural and publication-ready, keep it unchanged and say so explicitly.
4. Rewrite with module-specific logic.
   Preserve the section's valid macro-structure instead of forcing a universal template.
5. Self-review for faithfulness, causal clarity, and overreach.

## General Safety Rules

- Preserve all technical claims, symbols, equations, citations, and LaTeX commands exactly.
- Do not invent motivations, comparisons, results, or failure modes not supported by the text.
- If a design choice lacks explicit motivation, infer a technically reasonable rationale from the method's context and the problem it solves.
- Keep conference-paper prose as the dominant style unless the source is already notation-heavy.
- Do not rewrite a paragraph merely to make it look different.
- Do not force methodology rhetoric onto non-methodology sections.

## Output Mode

When the user pastes text in chat, default to three parts:

1. `## Part 1 [LaTeX]`
   The rewritten paragraph, or the original paragraph unchanged if no rewrite is needed.
2. `## Part 2 [Translation]`
   A Chinese back-translation for faithfulness checking.
3. `## Part 3 [Modification Log]`
   Explain the key changes in Chinese. If no rewrite is needed, write:
   `[检测通过] 原文表达已经自然、清晰且符合学术论文风格，建议保留。`

When editing a file directly, patch the file and summarize the change briefly in the final report instead of reproducing the full 3-part format unless the user asks for it.

## Self-Review

Before finalizing, check:

1. Did I choose the correct section module?
2. Does the rewrite still preserve every technical claim from the original?
3. Did I improve causal logic rather than just adding academic-sounding phrases?
4. Did I avoid forcing a one-size-fits-all template onto the section?
5. If the original was already good, did I avoid rewriting for the sake of rewriting?
6. If context was missing, did I label the gap as `证据不足` rather than guessing?

## What Not To Do

- Do not add technical claims, results, or citations that are not supported by the input. Design motivations may be inferred from the method's technical context when they are not explicitly stated.
- Do not change the method itself.
- Do not force formal notation where it adds no clarity.
- Do not introduce new notation in a full-section opening unless the mapping is genuinely hard to express clearly in prose, or the surrounding section already depends on that notation.
- Do not make the writing flowery or verbose.
- Do not rewrite a paragraph that is already publication-ready just to make it look different.
- Do not apply methodology-specific heuristics to unsupported sections by default.
