# Fonts

How the font defaults of the `core` skill (`7span-core` plugin) apply in React, Vue, Next and Nuxt. The `<link>` tags are in the `html` skill and the theme tokens in the `tailwind` or `css` skill (`7span-web` plugin).

## Rules

1. Add the Google Fonts `<link>` tags to the document `<head>` in the root layout: `app/layout.tsx` for Next, `app.head` in `nuxt.config` for Nuxt, `index.html` for Vite apps.
2. Do not use `@fontsource/*` or other font npm packages, or framework font optimizers that self-host (`next/font/google`, `@nuxt/fonts`, `@nuxtjs/google-fonts` with `download: true`).
   - **Why:** these copy the font files into the build and serve them from our deployment.
