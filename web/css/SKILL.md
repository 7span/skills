---
name: css
description: "Plain CSS rules for 7Span web projects: comment syntax and font stacks. Use when writing or reviewing plain CSS; for Tailwind CSS use the tailwind skill."
---

# CSS

Plain CSS rules. Tailwind CSS rules are in the `tailwind` skill.

## Comments

Follow the comment rules of the `core` skill (`7span-core` plugin). CSS has only `/* */` comments, for one line and for several.

```css
/*
 * The header stays above the map, whose controls use z-index 1000.
 */
.header {
  z-index: 1001;
}
```

## Fonts

Use the default fonts of the `core` skill (`7span-core` plugin), loaded with the `<link>` tags from the `html` skill. Do not use `@import url(...)` for them; the `<link>` tag loads faster. Set the stacks once:

```css
body {
  font-family: "Google Sans Flex", sans-serif;
}

code,
pre {
  font-family: "Google Sans Code", monospace;
}
```
