<p align="center">
  <img src="https://lithomd.tech/api/svg/banner.svg?title=template-default&amp;tagline=Clean%20general-purpose%20LaTeX%20article%20template&amp;kicker=TEMPLATE&amp;theme=dark" alt="template-default — Clean general-purpose LaTeX article template">
</p>

<p align="center">
  <a href="https://lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Website&amp;num=01&amp;theme=dark" alt="Litho Website"></a>
  <a href="https://docs.lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Docs&amp;num=02&amp;theme=dark" alt="Litho Docs"></a>
  <a href="https://editor.lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Editor&amp;num=03&amp;theme=dark" alt="Litho Editor"></a>
  <a href="https://download.lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Download&amp;num=04&amp;theme=dark" alt="Litho Download"></a>
  <a href="https://marketplace.lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Marketplace&amp;num=05&amp;theme=dark" alt="Litho Marketplace"></a>
</p>

Clean, schema-free general-purpose LaTeX article template for Litho.

## Included Article Layout

- `article` class (`11pt, a4paper`), `1in` margins, `lmodern`, `microtype`, `parskip`, and centered page numbers.
- Schema-free frontmatter: only `template: template-default` is required.
- Full Tier-1 and Tier-2 support for headings, lists, 3-state task checklists, definition lists, math (`amsmath`/`amssymb`), multi-page tables (`xltabular` + `booktabs`), code blocks (`listings` + `tcolorbox`), alerts (`:::note`, `:::tip`, `:::important`, `:::warning`, `:::caution`), `[[Ctrl+K]]` keycaps, and cross-references.

## Tier-2 Built-in Shortcodes (Available in Every Template)

- `:::figure` / `:::diagram src="..." caption="..." width="75%" label="..."`
- `:::table caption="..." label="..." cols="0.14 X"`
- `:::callout title="..." tone="info|warning|important"`
- `:::appendix`, `:::references`, `:::pagebreak`, `:::columns` / `:::col`
- `{{ref id="..." kind="..."}}` or shorthand `[#fig:id]`, `[#tab:id]`, `[#eq:id]`

## Tier-3 Default Template

- No custom `schema.json` and no template-specific shortcodes.

## Minimal Usage

```markdown
---
template: template-default
---

# My Document

Write plain Litho Markdown here.
```
