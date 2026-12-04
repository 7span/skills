# Models

## Purpose

Every model is built the same way, so a reader always knows where to find the fields, the computes and the business logic.

## Structure

File and class names follow [naming.md](naming.md).

```
module_name/
├── __init__.py
├── __manifest__.py
├── models/        # one model per file: rental.order → rental_order.py
├── views/         # model views and menus
├── wizard/        # wizard .py and its _views.xml side by side
├── security/      # security.xml, ir.model.access.csv
├── data/
├── report/
├── controllers/
├── static/src/
├── migrations/    # <version>/pre-migrate.py, post-migrate.py
└── tests/         # test_*.py
```

## Rules

### Model Class

1. Set `_description` on every new model. Set `_order` on every new model.
2. Write `_inherit` as a list, even for one parent: `_inherit = ["mail.thread"]`.
3. A company-scoped model sets `_check_company_auto = True` and `check_company=True` on its company-dependent Many2one fields.
4. Keep the class layout in this order:
   1. Private attributes (`_name`, `_description`, `_inherit`, `_order`)
   2. Default methods (`_default_*`)
   3. Field declarations
   4. `models.Constraint` and `models.Index`
   5. Compute, inverse and search methods, in field order
   6. Selection methods
   7. `@api.constrains` and `@api.onchange`
   8. CRUD overrides and `@api.ondelete`
   9. `action_*` methods
   10. Other business methods

### Fields

1. Write `string=` only when it differs from the auto-label. `rejection_reason` needs none; `total_accept_pct` needs `string="Total Accept %"`.
   - **Why:** pylint-odoo flags a `string=` that repeats the auto-label.
2. Set `ondelete=` explicitly on every Many2one.
3. Add `index=True` to fields you search, group by or order by.
4. Use `tracking=True`, never `track_visibility`.
5. Set `copy=False` on sequences, references and state fields.
6. Use `aggregator="sum"`, not `group_operator=`. `group_operator` is deprecated since 18.
7. Use a named precision for `digits=`: `digits="Product Price"`, not a tuple.
8. A stored compute lists every dependency in `@api.depends`.

### Constraints and Indexes

1. Declare SQL constraints and indexes as class attributes, not in `_sql_constraints`. Place them after the field declarations.

    ```py
    _serial_unique = models.Constraint("UNIQUE(serial_number)", "Serial number must be unique.")
    _name_idx = models.Index("(name)")
    ```

### Display Name

1. Do not write `name_get()`, and do not redeclare `display_name`. It exists on every model. Override its compute:

    ```py
    @api.depends("code", "name")
    def _compute_display_name(self):
        for rec in self:
            rec.display_name = f"[{rec.code}] {rec.name}" if rec.code else rec.name
    ```

2. For name search, set `_rec_names_search = ["name", "code"]`. When that is not enough, override `_search_display_name(self, operator, value)` and return a domain. Do not override `name_search()`.

### Grouped Reads

1. Do not call `read_group()`.
2. In backend code, call `_read_group()`. It returns a list of tuples, one per group, so rewrite the consumer when you replace `read_group()`:

    ```py
    for partner, total in self.env["sale.order"]._read_group(
        domain=[("state", "=", "sale")],
        groupby=["partner_id"],
        aggregates=["amount_total:sum"],
    ):
        ...  # partner is a res.partner record
    ```

3. In RPC methods and controllers that return grouped data, call `formatted_read_group()`.
   - **Why:** `_read_group()` results contain records, which cannot be serialized to JSON.

### Domains and Environment

1. Build domains with `from odoo.fields import Domain`. `odoo.osv` is deprecated since 19.0.

    ```py
    domain = Domain("state", "=", "sale") & Domain("company_id", "in", company_ids)
    domain = Domain.OR([domain_a, domain_b])
    ```

2. Use `self.env.cr`, `self.env.context` and `self.env.uid`. `self._cr`, `self._context` and `self._uid` are deprecated since 19.0.

### CRUD

1. Decorate `create` with `@api.model_create_multi`, never `@api.model`:

    ```py
    @api.model_create_multi
    def create(self, vals_list):
        for vals in vals_list:
            if vals.get("name", "New") == "New":
                vals["name"] = self.env["ir.sequence"].next_by_code("rental.order") or "New"
        return super().create(vals_list)
    ```

2. `create`, `write`, `unlink` and `copy` overrides call `super()`.
3. Block deletion with `@api.ondelete`, not an `unlink` override:

    ```py
    @api.ondelete(at_uninstall=False)
    def _unlink_except_confirmed(self):
        if any(rec.state == "confirmed" for rec in self):
            raise UserError(self.env._("Cannot delete a confirmed order."))
    ```

    - **Why:** `at_uninstall=False` lets the module uninstall cleanly. An `unlink` override blocks uninstalling too.

4. Write x2many values with `Command`, not tuples:

    ```py
    order.write({"line_ids": [Command.create({"product_id": product.id}), Command.unlink(old.id)]})
    ```

5. Loop with `for rec in self:` in every compute and constraint method. Do not call `write()` inside a compute.
6. Raise `UserError`, `ValidationError` or `AccessError`. Never raise `Warning`.
7. Mark public-named methods that must not be callable over RPC with `@api.private`. Methods whose names start with `_` are already private.

### Raw SQL

1. Use raw SQL only when the ORM cannot do the job. Add a one-line comment saying why.
2. Compose it with `odoo.tools.SQL`, never with string formatting.
   - **Why:** string formatting opens SQL injection.

### Performance

1. Batch with `mapped()`, `filtered()` and `sorted()`. Never call `search()`, `create()` or `browse()` per record inside a loop. Query once, then group in memory with `_read_group()` or `grouped()`.
2. A helper that runs its own `search()` is a query, not a field read. Call it once per record and reuse the result.
3. x2many reads hide archived records (`active_test=True`). If a relation is meant to point at archived records, read it through one helper next to the field:

    ```py
    def _merged_source_count(self):
        self.ensure_one()
        return len(self.with_context(active_test=False).merged_task_ids) or 1
    ```

### Imports

1. Import from the public API: `from odoo import api, fields, models` and `from odoo.exceptions import ...`. Do not import from `odoo.orm.*`.
2. Do not import `_` (see Translations in [code-style.md](code-style.md)).
