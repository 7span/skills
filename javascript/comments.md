# Comments

How the comment rules of the `core` skill (`7span-core` plugin) are written in JavaScript and TypeScript, including Vue, React, Next, Nuxt and Node.

## Syntax

| Where                     | Single line   | Multiline                                 |
| ------------------------- | ------------- | ----------------------------------------- |
| JavaScript, TypeScript    | `// ...`      | `/* ... */`                               |
| JSX, TSX markup           | `{/* ... */}` | `{/* ... */}` spread over several lines   |
| Vue templates             | `<!-- ... -->` | `<!-- ... -->` spread over several lines |

## Examples

1. Use a multiline comment when the comment is longer than one line.

   ```ts
   // Bad
   // Orders placed before the cutoff ship the same day, otherwise they move to the next business day and the customer is told so in the confirmation email.

   // Good
   /*
    * Orders placed before the cutoff ship the same day, otherwise they
    * move to the next business day and the customer is told so in the
    * confirmation email.
    */
   ```

2. Do not explain the code. Write why a condition or block exists, or what it does in terms of the use case.

   ```ts
   // Bad: repeats the code
   // Check if the user is an admin and the plan is free
   if (user.role === "admin" && plan === "free") {
   }

   // Good: gives the use case
   // Admins on the free plan are the account owners who signed up
   // but never invited a team, so we show them the invite prompt.
   if (user.role === "admin" && plan === "free") {
   }
   ```

3. Do not describe a name that is already self-explanatory. Comment it only when it hides a unit, a format or a special value.

   ```ts
   // Bad
   // Total price of the cart
   const cartTotalPrice = getCartTotal();

   // Good: the name is enough, no comment
   const cartTotalPrice = getCartTotal();

   // Good: the unit is not in the name
   // Seconds, not milliseconds: the API rejects larger values.
   const timeout = 30;
   ```

4. Explain with an example wherever possible.

   ```ts
   /*
    * Strip the country code so the number matches what we store.
    * Example: "+91 98765 43210" -> "9876543210"
    */
   const localNumber = normalizePhone(rawNumber);
   ```
