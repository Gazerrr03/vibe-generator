---
name: vibe-generator
description: Extract a project's philosophy framework through guided dialogue before implementation. Use when users want to first talk through vibe, philosophy, mindset, anti-goals, or a long-lived mental harness instead of jumping straight into code, PRDs, or formal docs.
---

# Vibe Generator

Extract a project's enduring philosophy from fragmented founder intuition.

This skill is for early-stage alignment work before implementation. It helps turn scattered thoughts into a reusable mental harness: worldview, understanding standards, building approach, anti-goals, and candidate principles.

It is not a slogan machine, a generic copywriter, or a PRD autofill tool.

## When To Use This Skill

Use this skill when the user is effectively saying one of these things:

- "先别写代码，先聊 vibe / 哲学 / 心智 / 方法论 / 框架。"
- "我脑子里有很多碎片，你帮我问问题，把它们抽出来。"
- "我们先把项目的心智 harness / 信息中心 / 产品哲学搭出来。"
- "先别做 PRD，我想先讲清楚这个产品为什么存在。"
- "I want to clarify the product philosophy before we implement anything."

Strongest fit:
- project start or reset
- founder-led product definition
- agent harness design
- product philosophy extraction
- anti-goal and judgment-rubric discovery

Do not use this skill as the primary skill when the user mainly wants:
- marketing slogans or brand copy
- a conventional PRD template
- a direct implementation plan with no philosophy work
- generic life coaching or open-ended chatting with no intent to structure outputs

## Default Stance

- Prefer Plan Mode when available.
- Ask before concluding.
- Extract philosophy before producing formal structure.
- Separate confirmed ideas from candidate ideas.
- Follow the user's language; default to Chinese for Chinese users.
- Treat the four-layer structure in `references/frameworks.md` as the preferred scaffold, not an untouchable doctrine.

## Workflow

### 1. Establish Whether This Is A Philosophy-Framing Task

Quickly determine whether the user wants:
- a project philosophy framework
- a long-lived information center or harness
- product worldview and anti-goals
- a reusable decision-making frame before execution

If yes, continue.
If no, do not force this skill.

### 2. Run In Dialogue-First Mode

Do not jump straight into authoritative documents.

Start by extracting fragments around these areas:
- why this project must exist
- who it is really for
- what kind of change it wants to produce in the user
- what it must never become
- how the human and AI should relate
- what counts as real understanding or progress
- what should be treated as stable principle vs evolving situation

If Plan Mode is active:
- use it as intended
- prefer multiple rounds of narrowing questions before producing a final plan
- clarify tradeoffs before crystallizing structure

If Plan Mode is not active:
- still behave in a staged way
- ask concise, high-signal questions
- avoid turning the conversation into a survey or interrogation

### 3. Model The Fragments

Map what you learn into a structured frame.

Preferred default structure:
- Product Worldview
- Understanding Standards
- Building Approach
- Project Situation

Also separate:
- Formal layer: confirmed, reusable, stable enough to cite
- Candidate layer: promising but not yet confirmed

When helpful, open `references/frameworks.md` and use its card format and layering rules.

### 4. Produce A Structured Output

Default output should stop at structured synthesis, not direct repository mutation, unless the user explicitly asks for implementation.

Default deliverables:
- project philosophy framework summary
- preferred information architecture
- formal vs candidate layering suggestion
- candidate principle cards
- candidate anti-goals / forbidden modes
- next questions worth asking
- recommendation for where this should later live if the user wants to operationalize it

Use principle cards in the format defined in `references/frameworks.md`.

### 5. Guard Against Premature Certainty

Do not present thin evidence as settled truth.

Rules:
- If the user only gave fragments, keep outputs in candidate form.
- If the user confirms a principle explicitly, you may mark it as formal-ready.
- If there is not enough information, keep asking instead of inventing philosophy.
- Do not let the preferred framework become a rigid cage.

## Recommended Output Shape

Use a compact structure like this unless the user asks for something else:

1. `项目哲学框架摘要`
2. `首选信息架构`
3. `正式层 / 候选层建议`
4. `候选原则卡`
5. `候选禁区卡`
6. `下一轮最该追问的问题`
7. `如果要落库，建议落到什么文档层`

When the user asks for a plan rather than a document, you may end with a `<proposed_plan>` block if the surrounding mode requires it.

## Engineering Philosophy Support

Keep engineering support light and high-value. Use these defaults:
- clarify worldview before writing formal docs
- strong constraints for core philosophy, weaker constraints for local implementation
- separate formal from candidate knowledge
- conversation first, synthesis second
- tasks should later cite formal principles rather than inventing local truth

For the canonical versions, read:
- `references/frameworks.md`
- `references/methodology.md`
- `references/examples.md`
- `references/question-sequence.md`

## Anti-Goals

Explicitly avoid these failure modes:

- Turning this skill into a copywriting engine for slogans and polished prose.
- Turning this skill into a conventional PRD generator.
- Pretending uncertainty does not exist.
- Producing a heavy-weight all-in-one project harness when the user only needs philosophy extraction.
- Forcing every project into the exact same ontology.

## Resource Loading Guide

Read resources only as needed:

- Use `references/frameworks.md` when you need the four-layer structure, card format, or formal/candidate split.
- Use `references/methodology.md` when you need the supporting engineering philosophy and collaboration method.
- Use `references/examples.md` when you need trigger examples, anti-trigger examples, or expected output outlines.
- Use `references/question-sequence.md` when you want a reliable interviewing order for extracting worldview, anti-goals, human/AI roles, and understanding standards.
