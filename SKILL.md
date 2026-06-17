---
name: polish-doc-expression
description: Structure-preserving Chinese business-document expression polishing. Use when Codex needs to improve wording, logic, concision, readability, or anti-AI tone in an existing Chinese business document, Feishu/Lark doc, memo, weekly update, project note, meeting material, risk note, or product/strategy text while keeping the original document structure, headings, order, tables, bullets, links, and facts unchanged unless the user explicitly approves structural changes.
---

# Polish Doc Expression

## Core Rule

Polish expression, not structure.

Keep the original headings, section order, paragraph order, lists, tables, links, mentions, images, and factual claims. Do not add a new framework, reorganize modules, merge sections, split sections, or rewrite the document into a different shape unless the user explicitly asks for structural changes.

If the document cannot be made clear without changing structure, state the structural suggestion separately and wait for approval before applying it.

## Workflow

1. Identify the document type and reader.
   - Infer the likely reader, purpose, and expected action from the text.
   - If reader or purpose is ambiguous, make a conservative assumption and continue.
   - Optimize for the reader's understanding and decision, not the writer's work log.

2. Lock the structure.
   - Preserve heading hierarchy, block order, list nesting, table rows/columns, links, citations, mentions, and media blocks.
   - For Feishu/Lark or other rich documents, preserve resource tokens and block semantics. Do not replace mentions, document citations, images, sheets, or whiteboards with plain text.
   - Do not introduce tables, callouts, diagrams, or new sections unless the user asks for layout or structure advice.

3. Polish the expression.
   - Put the main judgment early in the sentence or paragraph.
   - Make hidden relationships explicit: cause, result, contrast, dependency, priority, trade-off, risk, owner, or next action.
   - Replace vague nouns with verbs and objects.
   - Prefer concrete terms, metrics, examples, constraints, dates, owners, and scope where already present.
   - Compress background that does not change the reader's judgment.
   - Keep uncertainty honest: use "当前判断", "待验证", "需确认", or "风险在于" when the source is not final.

4. Remove low-value language.
   - Cut repeated background, filler transitions, slogan-like summaries, and generic AI/business phrases.
   - Avoid empty phrases such as "持续赋能", "全面提升", "形成闭环", "多维协同", "显著优化" unless the mechanism is stated.
   - Replace soft verbs like "看", "做", "推进", "优化" when a clearer action is available.
   - Avoid over-polished parallel sentences. One clear sentence is better than a symmetrical but vague sentence.

5. Preserve facts and boundaries.
   - Do not invent metrics, owners, dates, conclusions, legal judgments, or risk levels.
   - Do not strengthen a tentative claim into a definite conclusion.
   - Do not weaken a clear risk into a vague concern.
   - Keep domain terms, abbreviations, and project names unless they are clearly typos.

6. Review before output or write-back.
   - Structure unchanged.
   - Facts unchanged.
   - Wording shorter or clearer.
   - Logic easier to follow.
   - No new "AI flavor" added.

## Output Modes

Choose the mode that matches the user's request.

- Clean rewrite: provide the polished version directly.
- Annotated rewrite: use `~~deleted text~~` for deletions and `**new text**` for additions or replacements.
- Direct document edit: when the user asks to edit a live Feishu/Lark document, fetch the document first, preserve rich blocks, write back with the smallest safe edit, and read back to verify.
- Suggestions only: when layout or structure changes would help, list them separately instead of applying them.

## Editing Rules

Use these rules as the default bar:

- Change "罗列工作内容" into "说明结果、影响、风险、动作".
- Change "是否大/是否可行" into a clear judgment when the source already supports it.
- Change "已完成对齐，沉淀中" into "已完成什么，正在沉淀什么".
- Change "需确认" items into "需确认对象 + 原因/影响" when source context is present.
- Change "可能有风险" into "风险是什么、触发条件是什么、后续需要谁确认" when source context is present.
- Use short, direct Chinese business prose.
- Keep useful caveats and imperfect but honest language.

## Examples

Original:

```text
例：爬取小红书的笔记，生成类似回答，我们展示在抖音，被小红书发现起诉侵权
```

Polished:

```text
例如：抓取小红书笔记后生成相似内容，并在抖音展示；若被小红书发现，可能面临侵权诉讼。
```

Original:

```text
已搭建测评工具，可实现快速 PE 创建、query 录入、示例生产、测评打分、PE 间横评
```

Polished:

```text
已搭建测评工具，支持快速创建 PE、录入 query、生产示例、测评打分和 PE 横评。
```

Original:

```text
待信息梳理完成后、由法务给到风险等级评估，内部审批
```

Polished:

```text
待信息梳理完成后，由法务给出风险等级评估，并进入内部审批。
```

## When The User Wants Layout Advice

Do not silently apply layout changes. Provide a short prioritized list:

1. The smallest layout change with the highest reading benefit.
2. Which sections or tables it affects.
3. Why it helps the reader.
4. Whether it changes structure or only presentation.

Then ask for approval before applying layout or structure changes.
