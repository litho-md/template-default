# Litho Default Document Template (`template-default`)

Clean, schema-free general-purpose LaTeX article template for Litho.

## Features
- **No custom `schema.json`:** Requires no custom frontmatter fields or Tier-3 shortcodes.
- **Standard Typography:** `article` class (`11pt, a4paper`), `1in` margins, `lmodern`, `microtype`, `parskip`, and centered page numbers.
- **Full Tier-1 & Tier-2 Support:** Headings, lists, 3-state task checklists, definition lists, math (`amsmath`/`amssymb`), multi-page tables (`xltabular` + `booktabs`), code blocks (`listings` + `tcolorbox`), alerts (`:::note`, `:::tip`, `:::important`, `:::warning`, `:::caution`), `:::callout`, `:::box`, `:::columns`, `:::figure`, `:::table`, `:::appendix`, `:::references`, `:::pagebreak`, `[[Ctrl+K]]`, and cross-references.

## Minimal Usage

```markdown
---
template: template-default
---

# My Document

Write plain Litho Markdown here.
```
