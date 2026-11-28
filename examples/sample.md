---
template: template-default
---

# Project Overview {#sec:overview}

This document uses the schema-free **Litho Default** template. Write plain 3-tier Markdown without defining custom frontmatter fields or shortcodes—only `template: template-default` is needed.

Inline formatting works out of the box: **bold**, *italic*, `inline code`, ==highlighted text==, ~~strikethrough~~, ++underlined++, x^2^, H~2~O, ^^small caps^^, and footnotes^[Footnotes are placed automatically at the bottom of the page.].

> Clean defaults keep focus on content while preserving reproducible LaTeX typography and lossless XMP source recovery.

## Equations & Cross-References

Labeled display math such as [#eq:energy] and sections such as [#sec:overview] resolve automatically:

$$ {#eq:energy}
E = \sqrt{(pc)^2 + (m c^2)^2}
$$

## Built-in Blocks & Code

::: note
All Tier-2 Litho blocks—including `note`, `tip`, `important`, `warning`, `caution`, `callout`, `box`, `columns`, `table`, `figure`, `appendix`, and `references`—work without any custom `schema.json`.
:::

```python
def greet(name: str) -> str:
    return f"Hello from {name}!"
```

## Tables & Checklists

:::table caption="Core Pipeline Stages" label="tab:stages"
| Stage | Responsibility | Output |
| :--- | :--- | :--- |
| Lexer & Parser | Tokenize Markdown into a typed AST | Document AST |
| Validator | Verify template schema and package allowlist | Diagnostics |
| Codegen | Emit deterministic LaTeX and embed XMP source | PDF |
:::

- [x] Zero custom schema or required frontmatter fields
- [x] Full Tier-1 & Tier-2 Markdown support
- [/] Optional custom templates whenever specialized layouts are needed
- [ ] Zero raw LaTeX required in content files

Term
: Definition lists render as structured LaTeX description entries.
