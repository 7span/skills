# Code Style

## Purpose

Python and JS rules for Odoo modules that the formatter does not fix on its own.

## Rules

### Python

1. Write Python 3.10 syntax: `super()` without arguments, `X | None` instead of `Optional[X]`, f-strings for plain strings.
2. Keep lines at 100 characters or fewer and use double quotes.
3. Order imports: stdlib, third-party, `odoo`, `odoo.addons`, then local relative imports, with a blank line between groups. Import same-module code relatively: `from . import x`.
4. Never name a variable `l`, `I` or `O`: write `lambda line: line.qty`.
5. Pass `strict=` to every `zip()`.
6. Do not use mutable default arguments: `vals=None`, not `vals={}`.
7. Do not write bare `except:` or `except Exception: pass`.
8. Do not use `eval()`. Use `ast.literal_eval` or `safe_eval` when you must evaluate input.

### Comments

1. Follow the [comments](../conventions/comments.md) convention. JS and XML (`<!-- -->`) comments follow it as written.
2. In Python, write a comment longer than one line as consecutive `#` lines. Python has no `/* */`. Do not use a triple-quoted string as a comment.
   - **Why:** outside a docstring position, a triple-quoted string is a string expression, and pylint flags it as a pointless statement.

    ```py
    # Native merge keys on product and location only, so two rental moves
    # for the same product would collapse into one and drop the rental
    # line reference of the move that is removed.
    return super()._prepare_merge_moves_distinct_fields() + [...]
    ```

3. Docstrings follow the same rules: give the use case or the reason, never repeat the method name. Leave out the docstring when the name is enough.
4. A field's `help=` text is user-facing UI text, not a comment. Write it for the user.

### Logging

1. Do not use `print()`. Log with `_logger = logging.getLogger(__name__)`.
2. Pass log arguments separately, and never translate a log message: `_logger.info("Processing order %s", order.name)`.

### Translations

1. Write every translation call as `self.env._(...)`. Never use bare `_()`.
2. Pass arguments to the call, not after it. Use named placeholders when there are two or more.
3. Do not put an f-string, a `%` operator or `.format()` inside or after a translation call.
4. Do not call `self.env._()` at module level; it needs an environment.

    ```py
    # Good
    raise UserError(self.env._("Only a draft order can be cancelled."))
    raise UserError(self.env._("Cannot delete order %s.", order.name))
    raise UserError(
        self.env._("Order %(name)s cancelled by %(user)s.", name=order.name, user=self.env.user.name)
    )

    # Bad
    raise UserError(_("Order cancelled."))                     # bare _()
    raise UserError(self.env._("Order %s.") % order.name)      # % after the call
    raise UserError(self.env._(f"Order {order.name}."))        # f-string inside
    raise UserError(self.env._("%s by %s.", name, user))       # two positional args
    ```

5. When you convert an old file, replace each `_()` with `self.env._()`, move `%` arguments into named kwargs, and remove `_` from the `from odoo import` line.

### JavaScript

1. Sort named imports by the specifier name, not the module path.
2. Add every module a JS file imports from to `depends` in the manifest.

### OWL Components

1. Follow the [components](../conventions/components.md) convention for when to create a component and how it takes props. Pass the record, not its fields: `<RentalCard record="props.record"/>`.
2. Before you create a component, check whether `@web` already has one, such as `Dropdown`, `Pager` or `CheckBox`, and reuse it.
3. Put each component in its own folder, with its files side by side: `static/src/components/rental_card/rental_card.js`, `rental_card.xml` and `rental_card.scss`. A component used by only one field, view or action lives in that feature's folder: `static/src/views/rental_kanban/`.
   - **Why:** Odoo has no pages, so the convention's page-folder layout does not apply.
4. Name the template `<module>.<ComponentName>`: `t-name="rental_management.RentalCard"`.
5. Load the files through the manifest's `assets` key: `"assets": {"web.assets_backend": ["rental_management/static/src/**/*"]}`.
   - **Why:** a file that is in no asset bundle never loads.
6. An atomic button that opens a screen takes an action XML ID, not a URL, and opens it with `this.action.doAction(...)`.
   - **Why:** backend navigation in Odoo runs through actions, not routes.

### Tests

1. Use `TransactionCase` with `@tagged("post_install", "-at_install")`.
2. Put records that several tests share in `setUpClass`. Create a record that one test needs inside that test. Never rely on demo data.
3. Assert the specific exception: `ValidationError`, `UserError` or `AccessError`. Never `assertRaises(Exception)`.
4. Use `Form` from `odoo.tests` when the test must trigger onchanges.

    ```py
    @tagged("post_install", "-at_install")
    class TestRentalOrder(TransactionCase):
        @classmethod
        def setUpClass(cls):
            super().setUpClass()
            cls.partner = cls.env["res.partner"].create({"name": "Test Customer"})

        def test_duplicate_asset_rejected(self):
            with self.assertRaises(ValidationError):
                ...
    ```

### Quality Checks

1. If the project has `.pre-commit-config.yaml`, run `pre-commit run --files <changed files>` before you finish and fix every error.
2. Never disable a hook, lower a check or add `# noqa` or `# pylint: disable` to pass it.
3. pylint-odoo codes change between releases. Check the version pinned in `.pre-commit-config.yaml` before you quote a code.
