# Constants

How the constants rules of the `core` skill (`7span-core` plugin) apply in JavaScript and TypeScript projects.

## Rules

1. Always create a `constants` folder and put all static configuration in it.
2. Put a generic constant that does not belong to any group in `constants/index.js`.
3. Give each group of related constants its own file named after the group, for example icon constants in `constants/icons.js` (see [icons.md](icons.md)).
4. Use `.ts` instead of `.js` in TypeScript projects.

## Structure

```
constants
├── index.js     generic constants that do not belong to a group
└── icons.js     one file per group of related constants
```
