# Frameworks

Use this file when you need a default information architecture for project-philosophy extraction.

## Preferred Four-Layer Structure

This is the preferred scaffold, not a universal law.

### 1. Product Worldview

What the project believes is fundamentally true about:
- the user
- the problem space
- the role of AI
- the nature of knowledge, learning, creativity, or coordination

This is the closest layer to ontology.

Typical outputs:
- why the product must exist
- what kind of world it assumes
- what core tensions it is built around
- anti-goals that would betray its identity

### 2. Understanding Standards

What counts as real understanding, progress, or validity in this project.

This is the closest layer to epistemology.

Typical outputs:
- what counts as a good answer
- what counts as shallow success vs real success
- what evidence or interaction signals should be trusted
- why certain workflows are insufficient

### 3. Building Approach

How the product and engineering work should operationalize the first two layers.

This is the closest layer to methodology.

Typical outputs:
- design rules
- implementation constraints
- collaboration expectations
- task-level decision heuristics

### 4. Project Situation

What is true right now, but may change.

Typical outputs:
- current phase
- stable current assumptions
- emerging insights
- active risks and opportunities

Do not mix this layer into the formal philosophy layer unless the idea has clearly stabilized.

## Formal vs Candidate Layering

This split is core to the skill.

### Formal Layer

Use for ideas that are:
- explicitly confirmed
- stable enough to cite in future tasks
- intended to constrain later decisions

### Candidate Layer

Use for ideas that are:
- promising but still incomplete
- inferred from fragments
- waiting for confirmation, sharper wording, or more evidence

Default rule:
- if in doubt, keep it candidate

## Principle Card Format

Use stable IDs when the work is becoming reusable.

Recommended format:

```markdown
# P-001 Principle Title

- Status: formal | candidate
- Layer: Product Worldview | Understanding Standards | Building Approach
- Constraint level: strong | weak
- Keywords: keyword1, keyword2

## Principle
One sentence describing the claim.

## Explanation
Why this principle exists, what it protects, and what it rejects.

## Counterexamples / Anti-goals
- what this should not become
- common tempting misreadings

## Source line fragments
> a short high-signal quote or paraphrase anchor

## Typical citation contexts
- when to cite this card later
```

## Task Citation Mechanism

When this work eventually becomes operationalized in a repo or planning system, prefer:
- tasks cite formal principle IDs
- plans cite the specific worldview or anti-goal they depend on
- candidate ideas do not get cited as authoritative truth

Example:
- `依据原则: P-001, P-004`
- `Based on: P-003 (avoid collapsing into a chat wrapper)`

## Escalation Rule

If the user asks for a formal repository structure, doc center, or harness after the philosophy conversation is mature, then suggest:
- a start-here entry point
- formal layer docs
- candidate layer docs
- a dynamic project-situation layer

Do not jump there too early.
