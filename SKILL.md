---
name: markdown
description: Markdown writing conventions. Use when drafting or editing README files, documentation, changelogs, skill files, or any .md content.
---

# Markdown

## Voice and Style

- Active voice. "Run the command" not "The command should be run".
- Imperative for instructions. "Add the flag" not "You can add the flag".
- No emoji.
- No filler: "simply", "just", "easily", "note that", "please note".
- No punchy or hyperbolic word choices. Prefer understated, clinical language. "precise" not "surgical". "removes" not "eliminates". "improves" not "supercharges". When a plain word covers it, use the plain word. Do not make performance or quality claims (fast, powerful, robust) unless they are substantiated by the content.
- Prefer short sentences. One idea per sentence.

## Structure

- Only one `#` (h1) per document, at the top.
- Do not add a heading for every paragraph. Use headings to divide major sections, not to label every thought.
- Do not add a conclusion or summary section unless the document is long enough to warrant one.

## Lists

- Use a list when there are 3+ parallel items. Two items are usually fine as prose.
- Use a table when items have consistent attributes worth comparing side by side.
- Do not use nested lists more than one level deep. Restructure instead.

## Code

- Always specify the language on fenced code blocks.
- Inline code for: file paths, command names, flag names, variable names, and literal values.
- Do not inline code for general concepts.

## Links

- Use descriptive link text. "See the [configuration reference](./config.md)" not "[click here](./config.md)".

## Formatting

- Bold for UI labels or key terms on first use. Avoid bold for emphasis — rewrite the sentence instead.
- Do not use italics for emphasis. Use them only for titles of external works if needed.
- No trailing spaces. No more than one blank line between sections.
