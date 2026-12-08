# Item Pages

## Purpose

Define how pages for a single record look and behave: the create and update modes, how their forms are built and laid out, and the Item Sidebar for related data. For how the app is structured (apps, modules, lists, items), see [app.md](app.md); for where the files live, see [directory-structure.md](directory-structure.md).

## Layout

The layout is the UI design guide for every item page. It keeps the App Rail, Module Sidebar and Header of the [list page layout](list-pages.md#layout) and replaces the rest of the content area with the item areas. Design screens with these areas and build them with the same names.

An item page has two layouts:

| Layout            | Use when                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| Without sidebar   | Creating a new ITEM (route ending in `+`), or any ITEM with no related data, even in update mode |
| With Item Sidebar | Updating or viewing an existing ITEM that has related data                                       |

### Placement without sidebar

```
┌──────┬────────────────┬──────────────────────────────────────────────────────┐
│ Logo │                │ HEADER                                               │
│      │                │ [Breadcrumbs]                         [Page Actions] │
│      │                ├──────────────────────────────────────────────────────┤
│ Apps │                │ ITEM HEADER                                          │
│      │                │ [Title]                                              │
│      │     MODULE     ├──────────────────────────────────────────────────────┤
│ APP  │    SIDEBAR     │                                                      │
│ RAIL │                │ [Form Fields]                      [Helping Context] │
│      │                │                         ITEM                         │
│      │                │                                                      │
│      │                ├──────────────────────────────────────────────────────┤
│Alerts│                │ FORM FOOTER                                          │
│ User │                │ [Save]                            [Archive] [Delete] │
└──────┴────────────────┴──────────────────────────────────────────────────────┘
```

### Placement with Item Sidebar

```
┌──────┬────────────────┬────────────────────────────────────────────────────────────────┐
│ Logo │                │ HEADER                                                         │
│      │                │ [Breadcrumbs]                                   [Page Actions] │
│      │                ├────────────────────┬───────────────────────────────────────────┤
│ Apps │                │ ITEM SIDEBAR       │ ITEM HEADER                               │
│      │                │                    │ [Title]                                   │
│      │                │ [Item Context]     ├───────────────────────────────────────────┤
│      │     MODULE     │ Name, Status, ID   │                                           │
│ APP  │    SIDEBAR     │                    │ [Form Fields]           [Helping Context] │
│ RAIL │                │ [Item Sidebar Nav] │                    ITEM                   │
│      │                │                    │                                           │
│      │                │                    ├───────────────────────────────────────────┤
│Alerts│                │                    │ FORM FOOTER                               │
│ User │                │                    │ [Save]                 [Archive] [Delete] │
└──────┴────────────────┴────────────────────┴───────────────────────────────────────────┘
```

### Areas

| Area             | Position                                                                 | Contains                                                         |
| ---------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| App Rail         | Far left, full height, narrow, icon-only                                 | Same as on list pages                                            |
| Module Sidebar   | Right of the App Rail, full height                                       | Same as on list pages                                            |
| Header           | Top of the content area, across the Item Sidebar and the item            | Breadcrumbs (left), Page Actions (right), same as on list pages  |
| Item Sidebar     | Right of the Module Sidebar, below the Header, full height               | Item Context (top), Item Sidebar Nav (below)                     |
| Item Context     | Top of the Item Sidebar                                                  | Details that identify the item, such as its name, status or ID   |
| Item Sidebar Nav | Below the Item Context                                                   | The navigation entries of the item (see [Sidebar](#sidebar))     |
| Item Header      | Below the Header, above the Item                                         | Title of the item (left)                                         |
| Item             | Main body of the content area                                            | Form Fields (left), Helping Context (right)                      |
| Form Footer      | Bottom of the content area, below the Item                               | Save (left); Archive and Delete (right)                          |

The content area is everything right of the Module Sidebar: Header, Item Header, Item and Form Footer, plus the Item Sidebar when the item has related data. With the Item Sidebar, the Item Header, Item and Form Footer sit to its right.

### Layout rules

1. The App Rail, Module Sidebar and Header follow the [list page layout rules](list-pages.md#layout-rules). Only the content area changes.
2. Use the layout with the Item Sidebar only when an existing item has related data. Use the layout without sidebar in create mode, since the item does not exist yet, and for items with no related data, even in update mode.
3. The Item Context shows details that identify the item, such as its name, status or ID, so the user knows which item they are on while moving between its entries. Show only the details that make sense for the item.
4. The Item Sidebar Nav holds one entry per page of the item. Selecting an entry changes its route and replaces only the area right of the Item Sidebar; the Item Sidebar stays.
5. Form Fields hold the inputs of the item. Helping Context sits beside them and holds information that helps the user fill in or understand the form, such as hints, examples or related details. It holds no inputs.
6. Save, Archive and Delete act on the item and sit in the Form Footer, never in Page Actions.
7. When creating a new ITEM (route ending in `+`), the Form Footer shows only Save, since there is nothing to archive or delete yet.
8. The Item Header and Form Footer stay visible while the Item scrolls.

## Modes and Forms

An item has two modes:

| Mode   | Route                                               | What the user does                                  |
| ------ | --------------------------------------------------- | --------------------------------------------------- |
| Create | `+` in place of the ID (see [routes.md](routes.md)) | Creates a new row                                   |
| Update | The row's ID                                        | Reads, updates, archives or deletes an existing row |

### One form for both modes

1. By default a single form, component and route handles create and update. Use it when the form has few fields and the item has no related data.
2. If the create and update flows differ in a complex form, create a separate create component and route. It asks the user for the minimum data needed to create a new row. Once the row exists, the user continues on the item page in update mode, where the additional data operations are enabled.

### Items with related data

When the item has related data (rows of other tables that belong to it, such as a product's variants or orders), split it across the [Item Sidebar](#sidebar) in update mode:

1. Create a form for the item's own data only: the fields of its own row. It is the first entry of the Item Sidebar Nav (for example "About").
2. Create one Item Sidebar Nav entry for each set of related data. Each entry opens a related list with its own route.
3. Never put related data in the item's form.
   - **Why:** the form stays short, and each set of related data gets a full list page with search, filters and pagination.
4. In create mode, show only the item's own form, without the Item Sidebar, since the item does not exist yet. This applies to both `item/index.tsx` and `item/create.tsx`. The related data is added in update mode, once the row exists.

## Sidebar

When an ITEM has related data, its page gets the Item Sidebar (see [Layout](#layout)). Each entry is a display block, the item itself, or a related list. Display blocks go in the Item Context; the item itself and related lists are entries of the Item Sidebar Nav. Each entry that is a page has its own route (see [routes.md](routes.md)).

Example, a Product ITEM page:

| Sidebar entry | Type            | Area             |
| ------------- | --------------- | ---------------- |
| Product Photo | Display         | Item Context     |
| Product Name  | Display         | Item Context     |
| About         | Nav Item (ITEM) | Item Sidebar Nav |
| Variants      | Nav Item (LIST) | Item Sidebar Nav |
| Images        | Nav Item (LIST) | Item Sidebar Nav |
| Orders        | Nav Item (LIST) | Item Sidebar Nav |

A related LIST follows the same rules as any list page, and clicking one of its rows opens another ITEM page.

## Related

- [app.md](app.md)
- [nomenclature.md](nomenclature.md)
- [routes.md](routes.md)
- [list-pages.md](list-pages.md)
- [directory-structure.md](directory-structure.md)
