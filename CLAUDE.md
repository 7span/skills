# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code marketplace (`7span`) with plugins split by stack, so people install only the rules for the stacks they use:

- `7span-core` (`core/`): the reasoning and recommended defaults shared by every stack (comments, components, constants, icons, fonts). No syntax or examples: those live in the technology skills. Installed alongside the stack plugins.
- `7span-javascript` (`javascript/`): JavaScript and TypeScript in Node, React, Vue, Next, Nuxt; also owns file naming.
- `7span-web` (`web/`): HTML, CSS and Tailwind CSS.
- `7span-admin-panel` (`admin-panel/`): patterns for designing and building admin panels and authenticated web apps, including the directory structure of list and item pages.
- `7span-react` (`react/`, React and Next.js), `7span-vue` (`vue/`, Vue and Nuxt), `7span-ui` (`ui/`, UI design in Figma and Claude Design), `7span-devops` (`devops/`), `7span-laravel` (`laravel/`), `7span-flutter` (`flutter/`), `7span-directus` (`directus/`), `7span-supabase` (`supabase/`): one technology each.
- `7span-qa` (`qa/`): QA work (test case generation for web and mobile apps, Playwright end-to-end tests). `qa/playwright-e2e.md` only points to the QASkills.sh Playwright E2E skill. Multi-file topics keep extra docs in `qa/references/` and scripts in `qa/snippets/<topic>/`.
- `shadcn-design` (`shadcn-design/`): skills for shadcndesign.com Pro Blocks (Next.js) and the shadcn/ui kit for Figma.

The `7span-*` plugins are documentation only: there is no build, lint or test tooling, and the snippets are reference files, not a runnable project.

Marketplace owner: Harsh Kansagara (harsh@7span.com). Copyright: 7Span Internet Private Limited. License: MIT. Published from GitHub `7span/skills`.

## Structure

- `.claude-plugin/marketplace.json` lists every plugin; it is the only manifest: each plugin is defined there with `"strict": false` and no `plugin.json` (each plugin sets `"source"` to its folder and lists its skill folders in `"skills"` relative to that source).
- A plugin with one skill keeps that skill at the top of its folder: `<plugin-folder>/SKILL.md` plus the `<name>.md` files it maps, with `"skills": ["./"]` (e.g. `core/`, `javascript/`, `react/`, `vue/`, `ui/`, `devops/`, `laravel/`, `flutter/`, `admin-panel/`, `qa/`). The skill `name` matches the folder, invoked as `/7span-<folder>:<folder>` (e.g. `/7span-laravel:laravel`).
- A plugin with several skills has one folder per skill: `web/<technology>/SKILL.md`, invoked as `/7span-web:<technology>`.
- `core/`: each `<name>.md` holds only the reasoning and recommended defaults. The syntax, packages, file locations and examples for a convention go in the technology skill (`javascript/<name>.md`, or a section of `flutter/SKILL.md`, `web/html/SKILL.md`, `web/css/SKILL.md`, `web/tailwind/SKILL.md`, `laravel/`).
- Snippets: `<skill-folder>/snippets/<use-case>/` as real files (`.ts`, `.json`, ...), not pasted into markdown. Link them with relative paths from the `SKILL.md` that uses them.
- `shadcn-design/`: each subfolder is a standalone skill with a `SKILL.md` (`pro-blocks-*`, `shadcn-design-*`).

Install: `/plugin marketplace add 7span/skills`, then `/plugin install 7span-core@7span` plus stack plugins such as `/plugin install 7span-javascript@7span`. skills.sh: `npx skills add 7span/skills`.

A new skill must be added to the `skills` list of its plugin's entry in `marketplace.json`, since skills.sh only discovers it that way; a new `<name>.md` file must be mapped in the `SKILL.md` of its skill. Relative links work only inside one plugin, since each plugin is installed into its own folder: refer to a skill in another plugin by name (e.g. "the `core` skill (`7span-core` plugin)"), not by path. Skill names must be unique across all plugins, since skills.sh installs them by name. Quote `description` and `argument-hint` in `SKILL.md` frontmatter; unquoted colons break YAML parsing and the skill disappears from skills.sh. When changing contents, bump the plugin's `version` in its `marketplace.json` entry; each plugin has its own version. Users only receive changes when that version changes. When removing or renaming a plugin, add it to the top-level `renames` map in `marketplace.json` (`null` for removed, the new name for renamed) instead of only deleting its entry; `forceRemoveDeletedPlugins: true` then uninstalls removed plugins on users' machines. Keep `renames` append-only.

## Conventions

- Each technology, coding pattern and code snippet is its own file; never merge several into one. Use cases are sections inside the technology file.
- Use `kebab-case` for all file names.
- Technology skill folders are named after the technology (`css`, `tailwind`, `directus`, `html`, `javascript`) and the `SKILL.md` `name` matches the folder.
- The `SKILL.md` `description` must say what the skill covers and when to use it, since it decides when Claude loads the skill.
- Files define fixed paths and names (e.g. script location, generated output path, npm script name) that must stay identical across projects and frameworks. Preserve them verbatim when editing; only the framework-specific parts (like env var names) vary.
- Snippets are stored exactly as the author supplied them. Do not reformat or "improve" them without being asked.
