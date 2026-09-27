---
name: mapping-design-space
description: Use when a user asks for the full set of options and open questions around an early feature or architecture, or says the choices were narrowed or aggregated too soon.
---

# Mapping the Design Space

Build a practical decision map before an early design narrows. Keep independent choices separate, show plausible answers and tradeoffs, and let the user decide what to settle.

## When to Use

Use this when the user asks for all options, all questions worth considering, or a broad set of alternatives. Also use it when they say a previous answer collapsed choices or narrowed the field too soon.

Do not use it for a bounded implementation whose behavior is already settled. Use it within the existing brainstorming and approval workflow, which still controls the implementation gate.

## Workflow

1. **Record the current state.** Preserve the user's request, constraints, decisions, rejected options, and tentative preferences. Do not ask them to repeat an answer they have already given.
2. **Ground the map.** In an existing codebase, inspect relevant implementation and cite paths and lines for factual claims. Separate verified facts from assumptions. Mark unknowns instead of guessing.
3. **Separate decision axes.** Keep product behavior, interface, storage, lifecycle, security, CLI, and implementation structure distinct. Do not collapse them into one A-or-B question.
4. **List plausible answers.** For each axis, show the reasonable choices, their tradeoffs, dependencies, and any meaningful rejected options. Do not hide alternatives behind a consensus summary.
5. **Build a question bank.** List questions that could change the design, plausible answers, and why each matters. Mark which choices block progress and which can wait.
6. **Present the map first.** Use labeled sections and tables in chat for conceptual decisions. Use a visual companion when layout or relationships are clearer by sight. Explain that "all" means a practical inventory of axes and plausible answers, not every combination in the cross-product.
7. **Continue as a conversation.** After presenting the map, ask one useful question at a time when an answer would change the next design step. Leave non-blocking choices open. If the user says to proceed, state any assumptions and continue without requiring answers to the whole question bank.
8. **Keep the map current.** Add each new answer to settled decisions, update the remaining questions, and do not reopen settled choices unless new evidence conflicts with them.

## Output

Separate the response into:

- Decisions already settled
- Verified facts about the current system
- Independent decision axes and plausible answers
- Questions the user may want to consider, with answer choices
- Decisions that block progress versus ones that can wait

Do not make a recommendation unless the user asks for one. When asked, give it after showing the options and explain which tradeoff it favors.
