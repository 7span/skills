# Comments

## Purpose

Keep code comments useful. A comment carries what the code cannot say by itself: the reasoning behind it and the use case it serves.

These rules apply to every technology. The comment syntax and examples are in the skill of each technology (`javascript`, `flutter`, `laravel`, `html`, `css`).

## Rules

1. Use a multiline comment when the comment is longer than one line.
   - **Why:** one long line forces horizontal scrolling and is hard to review in diffs.
2. Do not explain the code. Write why a condition or block exists, or what it does in terms of the use case.
   - **Why:** the code already says what it does; it never says why it is there.
3. Do not describe a variable, function or parameter whose name is already self-explanatory. Comment a name only when it hides something the name cannot carry, such as a unit, a format or a special value.
   - **Why:** the comment adds noise and goes stale when the name changes.
4. Explain with an example wherever possible: one concrete input and its output.
   - **Why:** one concrete input and output makes a rule easier to understand than a general description.
