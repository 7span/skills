---
name: odoo
description: "7Span Odoo 19 module rules: manifest and version bumps, models, fields and ORM, views and QWeb, security, controllers, Python code style, translations, tests and naming. Use when building, reviewing or refactoring an Odoo 19 module."
---

# Odoo

How to build Odoo 19 modules: the structure and implementation choices that stay the same across projects. Read the file that matches the task.

Where existing project code differs from these rules, follow the rules in the code you write or change. Do not refactor other code unless the user asks.

Version labels such as "since 19.0" appear only where they were checked against Odoo 19.0. Do not describe an older deprecation as new in 19.

| Topic       | File                               | Use when                                                                                              |
| ----------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Models      | [models.md](models.md)             | Adding or changing models, fields, computes, constraints, CRUD overrides, domains or grouped reads    |
| Views       | [views.md](views.md)               | Writing views, actions, menus, QWeb templates, reports or data XML                                    |
| Security    | [security.md](security.md)         | Adding groups, access lines, record rules, access checks or `sudo()`                                  |
| Controllers | [controllers.md](controllers.md)   | Adding or changing HTTP or JSON routes                                                                |
| Code style  | [code-style.md](code-style.md)     | Writing any Python or JS: lint, comments, logging, translations, OWL components, tests, pre-commit    |
| Naming      | [naming.md](naming.md)             | Naming modules, models, files, fields, methods, XML IDs, groups or access lines                       |

## Manifest

Every module change touches the manifest, so these rules always apply.

```py
{
    "name": "Rental Management",
    "version": "19.0.1.0.0",
    "summary": "Short one-line summary",
    "author": "7Span",
    "license": "LGPL-3",
    "depends": ["base_import", "stock"],
    "data": [
        "security/security.xml",
        "security/ir.model.access.csv",
        "views/rental_order_views.xml",
        "wizard/rental_return_wizard_views.xml",
        "views/menus.xml",
    ],
    "installable": True,
}
```

1. The version has five parts: `19.0.x.y.z`.
2. `author` is exactly `"7Span"`. `license` is present: `LGPL-3`, `AGPL-3` or `OPL-1`.
3. Do not add `description` or `active` keys.
   - **Why:** pylint-odoo's manifest checks reject them.
4. `depends` lists every module the code uses, including every module a JS file imports from: `@base_import/...` needs `"base_import"`.
5. `data` order: security groups, access CSV, record rules, views and actions, menus.
6. Never make install logic or tests depend on demo data.
   - **Why:** Odoo 19.0 no longer loads demo data by default.

## Version Bump

Any change inside a module needs a manifest version bump, however small: a string, a label, a field name, a view attribute, a test. Check this before you finish any task that edits module files.

For each module you changed:

1. List its uncommitted changes, staged, unstaged and untracked: `git status --porcelain -- <module_path>/`. No output means no change; stop.
2. Read the committed version: `git show HEAD:<module_path>/__manifest__.py`. If this fails, the module is new: use `19.0.1.0.0` and stop.
3. Compare the working-tree `version` with the committed one:
   - **Same:** bump it, using the table below.
   - **Already higher:** it was bumped earlier in this change set. Do not bump again, unless the changes now need a higher level. A patch bump exists and you added a field: raise it to a minor bump.
   - **Lower:** stop and tell the user. Never decrease a version.

| Change                                                          | Bump                   | From `19.0.1.2.3` |
| --------------------------------------------------------------- | ---------------------- | ----------------- |
| Fix, string, label, rename, view tweak, test, small logic change | `z`                    | `19.0.1.2.4`      |
| New field, model, view, menu, report or feature                 | `y`, reset `z`         | `19.0.1.3.0`      |
| Breaking change or data migration                               | `x`, reset `y` and `z` | `19.0.2.0.0`      |

4. Bump each changed module separately. A change that touches three modules bumps three manifests.
5. A migration script goes in a folder named after the new version: `migrations/19.0.2.0.0/post-migrate.py`.
6. If git is not available, ask the user for the committed version. Do not guess.
7. Change the manifest only. Do not commit unless the user asks.

## New Module Checklist

Build a new module in this order.

1. `__manifest__.py` with version `19.0.1.0.0`.
2. Models, one per file, imported in `models/__init__.py` ([models.md](models.md)).
3. Security groups in `security/security.xml` ([security.md](security.md)).
4. Access lines in `security/ir.model.access.csv` for every model, including wizards.
5. Record rules, if the model is company-scoped or has an owner.
6. List, form and search views ([views.md](views.md)).
7. Action and menu.
8. Wizards and their views in `wizard/`.
9. Data files (sequences, crons) with `noupdate="1"`.
10. Every XML and CSV file added to `data` in the manifest, in the order above.

## Before You Finish

- [ ] Manifest version bumped for every changed module, compared with the committed version.
- [ ] No `_sql_constraints`, `name_get`, `read_group`, `odoo.osv`, `self._cr`, `attrs`, `states`, `<tree>` or `t-esc`.
- [ ] No bare `_()`, `print()`, `eval()`, or `sudo()` the user did not approve.
- [ ] Every new model has an access line, and every compute and constraint method loops over `self`.
- [ ] Pre-commit passes on the changed files ([code-style.md](code-style.md)).

## Overrides

### Conventions Skill

These rules override the [conventions](../conventions/SKILL.md) skill for Odoo modules:

1. Module folders, subfolders and files use `snake_case`, not `kebab-case`: `rental_management/`, `models/rental_order.py`, `views/rental_order_views.xml`, `static/src/components/rental_card/rental_card.js`.
   - **Why:** a module folder is a Python package, and Python cannot import a name that contains a hyphen. Odoo also maps model `rental.order` to `rental_order.py`.
2. Keep the file names Odoo requires exactly as they are: `__init__.py`, `__manifest__.py`, `ir.model.access.csv`, `static/description/icon.png`.
3. Do not create a `constants` folder. Put each static value where Odoo expects it:
   - Fixed choices: `fields.Selection` on the field.
   - Settings an admin can change: `res.config.settings`, stored in `ir.config_parameter`.
   - Other values: an `UPPER_CASE` constant at the top of the file that uses it. When several files use it, put it in `const.py` at the module root, as core payment modules do.

   The conventions rule against repeating a static value still applies.
4. Use Odoo's bundled icons, not Iconify: `<i class="fa fa-check"/>` or `<i class="oi oi-arrow-right"/>`.
   - **Why:** Odoo's asset bundler does not load npm packages, so an `@iconify/vue` or `@iconify/react` import fails.
5. Python comments differ from the comments convention's multiline rule (see Comments in [code-style.md](code-style.md)).
6. OWL components follow the components convention for reuse and props, but not its folder layout (see OWL Components in [code-style.md](code-style.md)).
