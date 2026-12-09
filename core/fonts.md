# Fonts

## Purpose

Use fonts consistently in every project and keep font files out of our codebase and our hosting.

These rules apply to every technology. The setup is in the skill of each technology (`html`, `css`, `tailwind`, `javascript`, `flutter`).

## Defaults

1. Always use [Google Fonts](https://fonts.google.com/) unless asked otherwise.
2. By default use `Google Sans Flex` for display and body fonts.
3. By default use `Google Sans Code` for monospace fonts.

## Rules

1. Always serve fonts from Google's servers (`fonts.googleapis.com` / `fonts.gstatic.com`). Never import the font files into the codebase by any means: no downloaded files, no font packages that bundle the files, no tools that self-host them.
   - **Why:** fonts should be served from Google's CDN instead of our deployments on Vercel or AWS or our app bundles, which reduces our bandwidth usage and bundle size.
2. Load only the families and weights the project uses.
   - **Why:** every extra family or weight is another download for the user.
3. Set the fonts once, as theme values, not on individual elements.
   - **Why:** changing the font later is then a one-line change.
