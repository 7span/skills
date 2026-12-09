# List Pages

## Purpose

Define how list pages look, behave and are built. A list page represents the rows of one database table. For how the app is structured (apps, modules, lists, items), see [app.md](app.md); for where the files live, see [directory-structure.md](directory-structure.md).

## Layout

The layout is the UI design guide for every admin panel screen. Design screens with these areas and build them with the same names, and use the area names in designs, code, tickets and conversation, so everyone means the same part of the screen.

### Placement

```
┌──────┬────────────────┬──────────────────────────────────────────────────────┐
│ Logo │                │ HEADER                                               │
│      │                │ [Breadcrumbs]                         [Page Actions] │
│      │                ├──────────────────────────────────────────────────────┤
│ Apps │                │ LIST HEADER                                          │
│      │                │ [Title] [Search]       [Settings] [Filters] [Refresh]│
│      │     MODULE     ├──────────────────────────────────────────────────────┤
│ APP  │     SIDEBAR    │                                                      │
│ RAIL │                │                        LIST                          │
│      │                │                                                      │
│      │                ├──────────────────────────────────────────────────────┤
│Alerts│                │ LIST PAGINATION                                      │
│ User │                │ [Per Page]                                   [Pages] │
└──────┴────────────────┴──────────────────────────────────────────────────────┘
```

### Areas

| Area            | Position                                   | Contains                                                           |
| --------------- | ------------------------------------------ | ------------------------------------------------------------------ |
| App Rail        | Far left, full height, narrow, icon-only   | Logo (top), Apps (middle), Alerts/Badges and User (bottom)         |
| Module Sidebar  | Right of the App Rail, full height         | The modules of the current app; submodules nest under their parent |
| Header          | Top of the content area                    | Breadcrumbs (left), Page Actions (right)                           |
| List Header     | Below the Header, above the List           | Title and Search (left); Settings, Filters and Refresh (right)     |
| List            | Main body of the content area              | The rows of the module's table (see [Behavior](#behavior))         |
| List Pagination | Bottom of the content area, below the List | Per Page selector (left), page navigation (right)                  |

The content area is everything right of the Module Sidebar: Header, List Header, List and List Pagination.

### Layout rules

1. Every admin panel screen uses this layout. Only the content area changes between pages.
2. The App Rail lists apps only. Notifications and the user menu are utilities and sit at its bottom, never among the apps.
3. The Module Sidebar shows the modules of the active app only. Switching apps replaces its contents.
4. Breadcrumbs follow `App › Module › Page`, matching the route (see [routes.md](routes.md)).
5. Page Actions hold actions for the whole page, such as CREATE. Never put them in the List Header.
6. List Header controls act on the list only: Search and Filters narrow the rows, Settings changes columns and view, Refresh reloads the data.
7. The List Header and List Pagination stay visible while the List scrolls.
8. Item pages keep the App Rail, Module Sidebar and Header. They replace the List Header, List and List Pagination with the item layout (see [item-pages.md](item-pages.md)).

## Behavior

1. Use the table format by default.
2. Each table row represents one item (one row) of the database table.
3. Do not add row actions such as `delete` or `view` by default.
4. Rows are always clickable for more actions. Clicking a row opens its ITEM page.
5. If the ITEM page has related data, it gets a sidebar (see [item-pages.md](item-pages.md)).

## Implementation

Build list pages (data listing with pagination, search, filters, sorting) with 7Span's list packages by default.

| Framework   | Package                 | Source Code                                             |
| ----------- | ----------------------- | ------------------------------------------------------- |
| Nuxt, Vue   | `@shilp.dev/vue-list`   | https://github.com/shilpdev/list/tree/main/packages/vue |
| Next, React | `@shilp.dev/react-list` | https://github.com/shilpdev/list/tree/main/packages/vue |

Pick the package from the project's framework. Never mix them.

1. Always create a wrapper component that implements `@shilp.dev/vue-list` or `@shilp.dev/react-list` by importing all of the package's components.
2. Let the user customise how the list binds with the UI (e.g. via slots in Vue, render props or children in React).
3. The wrapper component exposes props as required.
4. Always reuse the wrapper component at all instances. Never use the package's components directly in pages.

> Snippets: to be added.

## Related

- [app.md](app.md)
- [nomenclature.md](nomenclature.md)
- [routes.md](routes.md)
- [item-pages.md](item-pages.md)
- [directory-structure.md](directory-structure.md)
