# Examples

Use these examples to recognize when the skill should trigger and what good output should look like.

## Positive Trigger Examples

### Example 1: Project philosophy before coding

User request:

```text
先别写代码，先帮我聊清这个项目的产品哲学。
```

Expected behavior:
- trigger the skill
- ask staged questions
- extract value proposition, anti-goals, worldview, and understanding standards
- produce candidate principles instead of rushing into implementation

### Example 2: Fragmented founder intuition

User request:

```text
我脑子里有很多碎片，你帮我把这个产品的 vibe 和方法论抽出来。
```

Expected behavior:
- trigger the skill
- treat the fragments as source material, not noise
- structure them into a preferred framework
- preserve uncertainty through candidate layering

### Example 3: Build a long-lived information center

User request:

```text
在做这个项目之前，我们先把心智框架和信息中心搭出来。
```

Expected behavior:
- trigger the skill
- first extract philosophy
- then suggest how it could later become a harness or documentation center
- avoid immediately writing final docs unless asked

### Example 4: Human-AI relationship question

User request:

```text
我想先聊清楚这个产品里，人和 AI 应该是什么关系。
```

Expected behavior:
- trigger the skill
- focus on role boundaries, cognition, agency, and anti-goals
- connect the answer back to broader product worldview

## Negative Trigger Examples

### Example 5: Marketing copy request

User request:

```text
给我写一个 landing page slogan。
```

Expected behavior:
- do not default to this skill
- only use it if the user explicitly reframes the request as philosophy extraction

### Example 6: Conventional PRD request

User request:

```text
帮我补一份 PRD。
```

Expected behavior:
- do not default to this skill
- use it only if the user says the PRD should first be grounded in philosophy or anti-goals

### Example 7: Task decomposition only

User request:

```text
把这个需求拆成开发任务。
```

Expected behavior:
- do not default to this skill
- use it only if the user first wants to clarify project philosophy or decision criteria

## Output Outline Example

A strong default output often looks like:

```text
项目哲学框架摘要
- ...

首选信息架构
- 产品世界观
- 理解标准
- 构建方式
- 项目态势

正式层 / 候选层建议
- ...

候选原则卡
- P/C-001 ...
- P/C-002 ...

候选禁区卡
- A-001 ...

下一轮最该追问的问题
- ...

如果要落库，建议落到什么文档层
- ...
```

The key is not perfect prose. The key is a framework that can guide later decisions.
