# Constants

## Purpose

Keep static values in one place so they are never repeated across the application.

These rules apply to every technology. Where the constants live and how they are written is in the skill of each technology (`javascript`, `flutter`, `laravel`).

## Rules

1. Keep all static configuration in one dedicated place for constants.
   - **Why:** one place to look for and change a value, instead of searching the codebase.
2. Do not repeat a static value that is used more than once. Define it once in the constants and import it.
   - **Why:** a repeated value has to be changed in every copy, and the copies drift apart.
3. Put a constant that does not belong to any group in one generic constants file.
4. When several constants belong to the same group, give the group its own file named after it (for example, one file for icons).
   - **Why:** related values stay together and each file stays small.
