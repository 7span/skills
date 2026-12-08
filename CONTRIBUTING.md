# Contributing

Contributions are welcome through pull requests. A good skill captures a decision your team has already made, so the agent stops guessing.

## What to include in your PR

1. **The problem**: what goes wrong or stays inconsistent today.
2. **Why it's needed**: why this approach over the alternatives.
3. **How it helps**: what changes once the agent follows it.
4. **A small example**: the code or behaviour before and after.

## Be specific, not generic

Agents already know general best practices. A skill is only useful when it states a concrete, opinionated choice.

| Avoid (generic)                                   | Prefer (specific)                                                                                                          |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Use a consistent color scheme across the project. | Create `primary` and `secondary` color variants in Tailwind and use them in classes (`bg-primary-500`, not `bg-blue-500`). |
| Avoid duplicate code.                             | If the same logic is used more than 2 times, move it to a function and import it everywhere it's used.                     |
| Name database tables properly.                    | Name Directus tables in plural `snake_case` without a `master_` prefix (`countries`, not `master_countries`).              |

If a rule could apply to any team in the world, it probably doesn't belong here.

## Where things go

- **Technology**: `7span-skills/<technology>/SKILL.md`, one skill per technology. Use cases are sections inside it.
- **Convention** (how code is written): a `<name>.md` file in `7span-skills/conventions/`, mapped in that folder's `SKILL.md`.
- **Pattern** (how the application works): a `<name>.md` file in `7span-skills/patterns/`, mapped in that folder's `SKILL.md`.
- **QA** (test cases and test automation): a `<name>.md` file in `7span-skills/qa/`, mapped in that folder's `SKILL.md`. If a topic needs more files, put extra docs in `7span-skills/qa/references/` and scripts in `7span-skills/qa/snippets/<topic>/`, linked from the topic file.
- **Code snippet**: a real file (`.ts`, `.json`, ...) in `7span-skills/<technology>/snippets/<use-case>/`, linked with a relative path from the `SKILL.md` that uses it. Don't paste snippets into markdown.
- **shadcn-design**: each subfolder of `shadcn-design/` is a standalone skill with its own `SKILL.md`.

## Rules

- Each technology, pattern and snippet is its own file; never merge several into one.
- Use `kebab-case` for all file names.
- A technology skill folder is named after the technology, and the `name` in its `SKILL.md` matches the folder.
- The `description` in `SKILL.md` must say what the skill covers and when to use it, since that decides when the agent loads it.
- Quote `description` and `argument-hint` in `SKILL.md` frontmatter. An unquoted colon breaks YAML parsing and the skill disappears from skills.sh.
- Add every new skill to the `skills` list of its plugin in `.claude-plugin/marketplace.json`; skills.sh only discovers it that way.
- Bump the plugin's `version` in `.claude-plugin/marketplace.json` when you change its contents.
- Keep fixed paths and names (script locations, output paths, npm script names) identical across projects and frameworks.
- Store snippets exactly as written; don't reformat existing ones in an unrelated PR.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).

Some skills keep their own license instead, when the author chose one or the skill is adapted from third-party work. These carry a license file or a credit line next to the skill; for example `7span-skills/qa/` holds an Apache-2.0 skill and a skill credited to its original MIT author. Keep such notices in place, and do not remove or change a third-party license.
