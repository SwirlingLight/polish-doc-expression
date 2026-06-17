# polish-doc-expression

A Codex skill for polishing Chinese business-document wording without changing the document structure.

Use it when you want to make an existing memo, Feishu/Lark document, weekly update, meeting note, risk note, or product/strategy text clearer, shorter, and more logical while preserving the original headings, order, bullets, tables, links, and facts.

## What it does

- Improves sentence clarity and logical flow.
- Compresses repetitive or vague wording.
- Reduces AI-like business cliches.
- Keeps facts, uncertainty, owners, dates, links, and resource blocks unchanged.
- Provides either a clean rewrite or an annotated rewrite with deletions and additions.

## What it does not do by default

- It does not redesign the document structure.
- It does not add new sections, tables, diagrams, or callouts.
- It does not invent facts, metrics, conclusions, owners, or risk levels.
- It does not replace rich document objects such as Feishu mentions, document citations, images, sheets, or whiteboards with plain text.

## Install

Clone this repository into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/SwirlingLight/polish-doc-expression.git ~/.codex/skills/polish-doc-expression
```

Restart Codex if the skill does not appear immediately.

## Usage

Invoke the skill explicitly:

```text
Use $polish-doc-expression to polish this Chinese business document without changing its structure.
```

Example:

```text
Use $polish-doc-expression to optimize the wording below. Keep the original bullet structure and provide an annotated diff.
```

## Output modes

- Clean rewrite: polished text only.
- Annotated rewrite: `~~deleted text~~` and `**new text**`.
- Direct document edit: for live Feishu/Lark documents when document tools are available.
- Suggestions only: for layout or structure changes that should not be applied without approval.
