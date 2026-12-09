# Icons

## Purpose

Use icons consistently in every project.

These rules apply to every technology. The package, the constants file and examples are in the skill of each technology (`javascript`, `flutter`).

## Defaults

1. Always use [Iconify](https://iconify.design/), through the package for the project's framework.
2. Always use the `mdi` icon set.
   - **Why:** one set keeps the style of every icon consistent.
3. Always use the outline version of `mdi` icons (names ending in `-outline`, e.g. `mdi:home-outline`).
4. Prefer basic, easy to remember icons over complex ones.

## Rules

1. Do not use icon names directly in components or widgets. Export icon constants from one icons constants file (see [constants.md](constants.md)); components and widgets import the constants.
2. Name each constant after what the icon means in the host application, not after the icon itself (`WORK`, not `BRIEFCASE`).
   - **Why:** it keeps icon usage consistent across the app and documents where each icon is used.

## Finding icons

- Browse the `mdi` collection: https://icones.netlify.app/collection/mdi
- To find an icon through APIs, see the Iconify API query docs: https://iconify.design/docs/api/queries.html
