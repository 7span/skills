---
name: admin-panel
description: "7Span patterns for designing and building admin panels, dashboards and web apps behind authentication that manage records: nomenclature (app, module, submodule, page, tab, section, feature), the list and item model, routes, list pages (screen layout as the UI design guide, behavior, and the @shilp.dev/vue-list and @shilp.dev/react-list packages), item (create, edit, view) pages (item layouts with and without the Item Sidebar as the UI design guide, create and update modes, building forms, sidebar entries for related data), and the directory structure of their files. Use when designing or building screens, navigation or URLs of such an app. Not for marketing sites or landing pages."
---

# Admin Panel

How an admin panel or authenticated web app should work: structure, behavior and UX decisions that stay the same across projects, for designing the screens as well as building them. Read the file that matches the task.

| Pattern       | File                                 | Use when                                                                    | NPM packages                                   |
| ------------- | ------------------------------------ | --------------------------------------------------------------------------- | ---------------------------------------------- |
| Nomenclature  | [nomenclature.md](nomenclature.md) | Naming the parts of the app: app, module, submodule, page, tab, section, feature | |
| App           | [app.md](app.md)                     | Building admin panels, dashboards or CRUD systems (the list and item model) |                                                |
| Routes        | [routes.md](routes.md)               | Defining pages and URLs                                                     |                                                |
| List pages    | [list-pages.md](list-pages.md)       | Designing or building a list page: the screen layout (UI design guide), list behavior and the list packages | `@shilp.dev/vue-list`, `@shilp.dev/react-list` |
| Directory structure | [directory-structure.md](directory-structure.md) | Creating the files of a list or item page | |
| Item pages    | [item-pages.md](item-pages.md)       | Designing or building a page to create, edit or view a single record: the item layouts with and without the Item Sidebar (UI design guide), create and update modes, building forms and sidebar entries for related data | |
