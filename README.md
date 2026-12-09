# 7Span Skills

The way we build software at 7Span, written down so your AI agent can follow it too.

## Introduction

Every team builds up its own way of doing things: how files are named, how list pages behave, which packages to use, how a Directus table is modelled. Most of it lives in people's heads and in code reviews.

This repository collects those opinionated patterns and conventions across technologies, software development and design, and packages them as skills. Once installed, your agent (Claude, Cursor, Copilot and others) picks the relevant skill up on its own and writes code the 7Span way, without you repeating the same instructions in every prompt.

For example, ask your agent to "create a users list page" and it will follow our routes, list page behaviour and file naming instead of inventing its own.

## How to use

### Any editor or agent

Skills are distributed with [skills.sh](https://skills.sh) by Vercel, which works with a variety of code editors, models and agents. From the root of your project, run:

```bash
npx skills add 7span/skills
```

That's it. The skills are added to your project and your agent loads them when the task matches.

### Claude

Install `7span-core` plus the plugin for your stack. In Claude, go to **Settings > Customize > Plugins**, search for **7Span** and install them.

In Claude Code, you can also install them from the terminal:

```
/plugin marketplace add 7span/skills
/plugin install 7span-core@7span
/plugin install 7span-javascript@7span
/plugin install 7span-web@7span
```

Skills load automatically, or you can call one directly, for example `/7span-web:tailwind`.

## Plugins

Skills are split into plugins by stack, so you only install the rules for the stacks you work on. `7span-core` holds the reasoning and recommended defaults shared by every stack; each stack plugin holds the syntax and examples for its technology.

| Plugin              | Skills                                                  | Install when                                                        | Use with                                          |
| ------------------- | ------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------- |
| `7span-core`        | `core` (comments, components, constants, icons, fonts)  | Always: these apply to every stack                                  | Every other plugin                                |
| `7span-javascript`  | `javascript`                                            | You write JavaScript or TypeScript (Node, React, Vue, Next, Nuxt)   | `7span-core`                                      |
| `7span-web`         | `html`, `css`, `tailwind`                               | You build web frontends                                             | `7span-core`, `7span-javascript`                  |
| `7span-react`      | `react`                                                 | You build with React or Next.js                                     | `7span-core`, `7span-javascript`, `7span-web`     |
| `7span-vue`        | `vue`                                                   | You build with Vue or Nuxt                                          | `7span-core`, `7span-javascript`, `7span-web`     |
| `7span-admin-panel` | `admin-panel`                                           | You design or build admin panels, dashboards or apps behind a login | `7span-core`, `7span-javascript`, `7span-web`     |
| `7span-ui`          | `ui`                                                    | You design UI in Figma or Claude Design                             | `7span-core`, `7span-admin-panel` for admin panels |
| `7span-laravel`     | `laravel`                                               | You build Laravel APIs                                              | `7span-core`                                      |
| `7span-flutter`     | `flutter`                                               | You build Flutter apps                                              | `7span-core`                                      |
| `7span-directus`    | `directus`                                              | You use Directus as the backend                                     | `7span-core`, `7span-javascript`                  |
| `7span-supabase`    | `supabase`                                              | You use Supabase as the backend                                     | `7span-core`, `7span-javascript`                  |
| `7span-nodejs`      | `nodejs`                                                | You build a Node.js backend or API                                  | `7span-core`, `7span-javascript`                  |
| `7span-devops`      | `devops`                                                | You set up deployment, hosting, CI/CD or infrastructure             | `7span-core`                                      |
| `shadcn-design`     | Pro Blocks and Figma kit skills                         | You use shadcndesign.com (see below)                                | `7span-core`, `7span-javascript`, `7span-web`, `7span-react`, `7span-ui` |

`7span-core` holds only the reasoning and defaults, so always install it with the stack plugin that shows the syntax. Directus and Supabase pair with `7span-javascript` because their generated types, SDK calls and Edge Functions are TypeScript.

### Common setups

| Project                                       | Install                                                                                     |
| --------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Admin panel on Directus (Nuxt or Next)        | `7span-core`, `7span-javascript`, `7span-web`, `7span-vue` or `7span-react`, `7span-admin-panel`, `7span-directus`        |
| Admin panel on Supabase (Nuxt or Next)        | `7span-core`, `7span-javascript`, `7span-web`, `7span-vue` or `7span-react`, `7span-admin-panel`, `7span-supabase`        |
| Admin panel on a Laravel API                  | `7span-core`, `7span-javascript`, `7span-web`, `7span-vue` or `7span-react`, `7span-admin-panel`, `7span-laravel`         |
| Marketing site or landing page                | `7span-core`, `7span-javascript`, `7span-web`, `7span-vue` or `7span-react`                                             |
| Laravel API only                              | `7span-core`, `7span-laravel`                                                               |
| Flutter app                                   | `7span-core`, `7span-flutter`                                                               |
| Node service                                  | `7span-core`, `7span-javascript`, `7span-nodejs`                                            |
| Designing an admin panel                      | `7span-core`, `7span-ui`, `7span-admin-panel`                                               |

Each skill covers one of:

- **Technology**: rules for specific tools and technologies, such as Tailwind CSS, Directus, JavaScript, and Laravel APIs.
- **Use case**: a specific task within a technology, such as generating Directus types.
- **Convention**: how code is written, such as file naming, comments or icons.
- **Pattern**: how the application works, such as routes, list pages and item pages of an admin panel.
- **Code snippets**: ready-to-use files, such as scripts and config, that a skill points to.

### Migrating from 7span-skills

The `7span-skills` plugin was removed in favour of the plugins above. Uninstall it and install `7span-core` plus your stack plugins:

```
/plugin uninstall 7span-skills@7span
/plugin install 7span-core@7span
```

### shadcn-design

Only relevant if you use [shadcndesign.com](https://shadcndesign.com/) Pro Blocks in React (Next.js) or their shadcn/ui kit for Figma. It helps your agent set up, pick, build and brand Pro Blocks pages, and move designs between Figma and code. Skip it otherwise.

## How to contribute

Contributions are welcome through pull requests. A good skill captures a decision your team has already made, so the agent stops guessing. See [CONTRIBUTING.md](CONTRIBUTING.md) for what to include and where things go.

## Author

Harsh Kansagara ([harsh@7span.com](mailto:harsh@7span.com))

Copyright 7Span Internet Private Limited. Licensed under MIT.
