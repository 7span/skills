---
name: javascript
description: "JavaScript and TypeScript rules for 7Span projects in Node, React, Vue, Next, Nuxt and others: null checks, reusable functions, NPM package choice, readable code, kebab-case file naming, and the JS syntax for comments, components, constants, icons and fonts. Use when writing or reviewing JavaScript or TypeScript, or creating files, components or constants in a JS project."
---

# JavaScript

Rules for JavaScript and TypeScript in Node, React, Vue, Next, Nuxt and other projects. The reasoning and defaults behind comments, components, constants, icons and fonts are in the `core` skill (`7span-core` plugin); the files below show how they are written in JavaScript. Read the file that matches the task.

| Topic               | File                                             | Use when                                                     | NPM packages                     |
| ------------------- | ------------------------------------------------ | ------------------------------------------------------------ | -------------------------------- |
| File naming         | [file-naming.md](file-naming.md)                 | Creating any new file or folder                              |                                  |
| Comments            | [comments.md](comments.md)                       | Writing or reviewing comments                                |                                  |
| Components          | [components.md](components.md)                   | Creating or reusing UI components                            |                                  |
| Constants           | [constants.md](constants.md)                     | Adding static values or configuration                        |                                  |
| Icons               | [icons.md](icons.md)                             | Adding icons in React, Vue, Next or Nuxt                     | `@iconify/react`, `@iconify/vue` |
| Fonts               | [fonts.md](fonts.md)                             | Setting up fonts in React, Vue, Next or Nuxt                 |                                  |

## Null and Undefined Checks

1. **No overly defensive null/undefined checks.** Trust generated types and return types.
   - Handle a missing value once, at the boundary where it can really happen (e.g. a 404 guard after a lookup).
   - Don't add redundant `?.`, `?? fallback` or `v-if` downstream.
   - Genuinely optional fields still get `v-if`.

## Reusable Functions

1. If the same logic is used more than 2 times, write a function with the required arguments and import it at all the instances.

## NPM Packages

1. Instead of writing all the logic from scratch, try to use popular npm packages like `lodash`, `date-fns`, `dayjs`, etc. Don't reinvent the wheel. Ask for specific instructions when required.
2. Always prefer tree-shakable npm packages to keep the bundle size minimal.

## Readable Code

1. Write readable code instead of fitting it in a one-liner. Readability and maintainability are preferred over shorter code.
