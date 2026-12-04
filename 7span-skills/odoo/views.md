# Views

## Purpose

Views, templates and data files use the same syntax everywhere, so they keep working across upgrades and other modules can extend them safely.

## Rules

### Syntax

1. Use `<list>`, not `<tree>`. Set `view_mode="list,form"` on actions.
2. Use `<chatter/>` in forms.
3. Do not use `attrs=` or `states=`. Write conditions as Python expressions: `invisible="state == 'draft'"`, `readonly=`, `required=`. Use `column_invisible=` to hide a list column.
4. Name view, action and menu records as in XML IDs in [naming.md](naming.md). Do not write the module prefix when you define a record. Write it when you reference a record from another module: `inherit_id="sale.view_order_form"`.

### Inheritance

1. Anchor `xpath` and field selectors on stable attributes: `//field[@name='partner_id']`, not a position index such as `//group[2]`.
   - **Why:** position indexes break when another module adds a node before yours.
2. Prefer `position="after"`, `"before"`, `"inside"` or `"attributes"` over `position="replace"`.
   - **Why:** a replaced node disappears for every other module that inherits it.

### QWeb

1. Use `t-out`. `t-esc` logs a deprecation warning in 19.0 and still compiles, so never write it in new code. Do not use `t-raw`.
2. For trusted HTML, wrap the value in `Markup` in Python or `markup()` from `@odoo/owl` in JS.

### Data Files

1. Put `noupdate="1"` on `<odoo>`. Do not wrap records in a `<data>` node.
2. Nest `<data noupdate="1">` only when one file mixes updatable and non-updatable records.

### Styling

1. Do not hard-code colors. Use Bootstrap classes.
2. Write `groups=` as `module.group_x`.
