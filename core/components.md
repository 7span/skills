# Components

## Purpose

Decide when to create components (widgets in Flutter), where they live and how they take their inputs, so the same UI is never built twice.

These rules apply to every UI technology. The folder names, syntax and examples are in the skill of each technology (`javascript`, `flutter`).

## Rules

1. Always create a component for any visual representation of UI that is repeated across the app.
   - **Why:** one change then updates every place the UI appears, and the UI cannot drift apart.
2. If a component is used across different pages, place it in the app's shared components folder.
3. If a component is used only by one page, place it in a local components folder beside that page.
   - **Why:** the shared folder holds only what is really shared, and a page's own pieces are found next to the page.
4. Do not flatten inputs when they belong to a specific type. If a `User` type exists and a `User` component is created, pass the `user` object instead of `firstName`, `lastName` and so on.
   - **Why:** it prevents declaring the same inputs again in every component that shows the type.
5. Create atomic components for specific elements repeated across pages. If a "+ Add" button appears on multiple pages, create an `AddButton` component with its icon and label defined inside it. Accept only the overrides, in this case the page to open.
   - **Why:** the icon and label stay identical everywhere, and each page passes only what differs.
