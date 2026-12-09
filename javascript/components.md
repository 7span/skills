# Components

How the component rules of the `core` skill (`7span-core` plugin) apply in React, Vue, Next, Nuxt and other JavaScript frontends.

## Where components live

1. Components used across different pages go in the global `components` folder.
2. Components used by one page only go in a local `components` folder inside that page's folder. Follow the framework's file and folder naming for local components.

## Example

```tsx
// Don't: flattened props
<User firstName={user.firstName} lastName={user.lastName} avatar={user.avatar} />

// Do: pass the typed object
<User user={user} />

// Atomic component: icon and label live inside, the page passes only the URL
<AddButton to="/products/create" />
```
