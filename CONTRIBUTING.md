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

Skills are grouped into plugins by stack. Each plugin has its own folder:

| Plugin              | Folder         | For                                                                 |
| ------------------- | -------------- | ------------------------------------------------------------------- |
| `7span-core`        | `core/`        | Reasoning and recommended defaults that apply to every stack        |
| `7span-javascript`  | `javascript/`  | JavaScript and TypeScript (Node, React, Vue, Next, Nuxt)            |
| `7span-web`         | `web/`         | HTML, CSS and Tailwind CSS, one folder per skill                    |
| `7span-react`       | `react/`       | React and Next.js                                                   |
| `7span-vue`         | `vue/`         | Vue and Nuxt                                                        |
| `7span-admin-panel` | `admin-panel/` | Designing and building admin panels and authenticated web apps      |
| `7span-ui`          | `ui/`          | UI design in Figma and Claude Design                                |
| `7span-laravel`     | `laravel/`     | Laravel APIs                                                        |
| `7span-flutter`     | `flutter/`     | Flutter apps                                                        |
| `7span-directus`    | `directus/`    | Directus                                                            |
| `7span-supabase`    | `supabase/`    | Supabase                                                            |
| `7span-devops`      | `devops/`      | Deployment, hosting, CI/CD and infrastructure                       |
| `7span-qa`          | `qa/`          | Test cases, test automation and AI red teaming                      |

- **Technology**: a plugin with one skill keeps its `SKILL.md` at the top of its folder (`laravel/SKILL.md`); a new technology gets its own plugin and folder. In `web/`, each technology has its own folder (`web/tailwind/SKILL.md`). Use cases are sections inside it.
- **Convention for every stack**: split it in two. The reasoning and recommended defaults go in a `<name>.md` file in `core/`, mapped in `core/SKILL.md`, with no code. The syntax, packages, file locations and examples go in each technology skill (for example `javascript/<name>.md`, or a section in `flutter/SKILL.md`).
- **Convention for one technology** (such as file naming in JavaScript): a `<name>.md` file in that technology's folder, mapped in its `SKILL.md`.
- **Admin panel pattern** (how an admin panel or authenticated web app works): a `<name>.md` file in `admin-panel/`, mapped in its `SKILL.md`.
- **QA** (test cases and test automation): a `<name>.md` file in `qa/`, mapped in its `SKILL.md`. If a topic needs more files, put extra docs in `qa/references/` and scripts in `qa/snippets/<topic>/`, linked from the topic file.
- **Code snippet**: a real file (`.ts`, `.json`, ...) in `<skill-folder>/snippets/<use-case>/`, linked with a relative path from the `SKILL.md` that uses it. Don't paste snippets into markdown.
- **shadcn-design**: each subfolder of `shadcn-design/` is a standalone skill with its own `SKILL.md`.

## Rules

- Each technology, pattern and snippet is its own file; never merge several into one.
- Use `kebab-case` for all file names.
- A technology skill folder is named after the technology, and the `name` in its `SKILL.md` matches the folder.
- The `description` in `SKILL.md` must say what the skill covers and when to use it, since that decides when the agent loads it.
- Quote `description` and `argument-hint` in `SKILL.md` frontmatter. An unquoted colon breaks YAML parsing and the skill disappears from skills.sh.
- Add every new skill to the `skills` list of its plugin in `.claude-plugin/marketplace.json`; skills.sh only discovers it that way. A new stack gets its own plugin entry and folder.
- Skill names must be unique across all plugins.
- Relative links only work inside one plugin. To point to a skill in another plugin, name it ("the `core` skill (`7span-core` plugin)") instead of linking to its path.
- Bump the plugin's `version` in `.claude-plugin/marketplace.json` when you change its contents.
- Keep fixed paths and names (script locations, output paths, npm script names) identical across projects and frameworks.
- Store snippets exactly as written; don't reformat existing ones in an unrelated PR.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
