---
name: react
description: "React and Next.js rules for 7Span web projects: when to use hooks, Server and Client Components in the Next.js App Router. Use when writing or reviewing React or Next.js code."
---

# React

These rules apply to both React and Next.js projects.

## Hooks

Don't add hooks blindly to "improve performance". Add one only when there is a real problem it solves, such as a slow page or a component that re-renders more than it should. If the problem is not there, use plain JavaScript.

1. `useMemo`: use when a heavy calculation runs on every render and makes the page slow.
2. `useCallback`: use when a function passed to a `React.memo` child makes that child re-render every time.
3. `useReducer`: use when one state holds many related values updated in different ways, and `useState` has become hard to follow.

## Components

1. Use functional components, each with a single responsibility.
2. Avoid prop drilling through more than 2 levels. Use context or the existing shared-state solution of the project instead.

## Next.js

1. Check the Next.js version and whether the project uses the App Router or the Pages Router before making changes.
2. In the App Router, use Server Components by default. Add `"use client"` only to a component that needs browser interactivity or client-side hooks.
3. Keep `"use client"` on the smallest component that needs it, not on the whole page.
4. Use the built-in Next.js features for images, data fetching, caching and revalidation instead of custom ones.
