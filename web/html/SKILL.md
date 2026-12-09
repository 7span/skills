---
name: html
description: "HTML rules for 7Span web projects: keep markup lean with fewer wrapper divs, HTML comment syntax, and loading Google Fonts with link tags. Use when writing or reviewing HTML or component templates, or adding fonts to a page."
---

# HTML

## Wrapper Divs

Keep markup lean while building UIs.

1. Use fewer wrapper `<div>`s. Accomplish the styling or UI with as few `<div>`s as possible instead of wrapping a new `<div>` every time while building complex UIs.

## Comments

Follow the comment rules of the `core` skill (`7span-core` plugin). HTML has one comment syntax; spread a long comment over several lines.

```html
<!--
  Orders placed before the cutoff ship the same day, otherwise they
  move to the next business day.
-->
```

## Fonts

Load the default fonts of the `core` skill (`7span-core` plugin) from the Google Fonts CDN in the document `<head>`. Where the `<head>` lives in Next or Nuxt is in the `javascript` skill.

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  href="https://fonts.googleapis.com/css2?family=Google+Sans+Flex&family=Google+Sans+Code&display=swap"
  rel="stylesheet"
/>
```

- Request only the families and weights the project uses (e.g. `family=Google+Sans+Flex:wght@400..700`).
- Do not download the font files or commit them to the repo.
