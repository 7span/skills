# Naming

## Purpose

Names that tell the reader the type and role of a thing without opening it.

## Rules

### Models and Files

| Thing                 | Rule                                     | Example                                     |
| --------------------- | ---------------------------------------- | ------------------------------------------- |
| Model `_name`         | Dotted, lowercase                        | `rental.order`, `rental.order.line`         |
| Model class           | PascalCase of `_name`                    | `RentalOrder`                               |
| Model file            | `_name` with dots as underscores         | `models/rental_order.py`                    |
| View file             | `{model}_views.xml`                      | `views/rental_order_views.xml`              |
| Wizard files          | `.py` and `_views.xml` side by side      | `wizard/rental_return_wizard.py`, `wizard/rental_return_wizard_views.xml` |
| Test file             | `test_{subject}.py`                      | `tests/test_rental_order.py`                |
| OWL component folder and files | `snake_case`, one folder per component | `static/src/components/rental_card/rental_card.js` |
| OWL component class   | PascalCase                               | `RentalCard`                                |
| OWL template          | `{module}.{ComponentName}`               | `rental_management.RentalCard`              |

### Fields

| Field     | Rule              | Example                         |
| --------- | ----------------- | ------------------------------- |
| Many2one  | `_id` suffix      | `partner_id`                    |
| One2many, Many2many | `_ids` suffix | `line_ids`, `tag_ids`     |
| Count     | `_count` suffix   | `delivery_count`                |

### Methods

| Method               | Name                         | Example                       |
| -------------------- | ---------------------------- | ----------------------------- |
| Compute              | `_compute_{field}`           | `_compute_amount_total`       |
| Inverse              | `_inverse_{field}`           | `_inverse_amount_total`       |
| Search               | `_search_{field}`            | `_search_amount_total`        |
| Default              | `_default_{field}`           | `_default_company_id`         |
| Selection            | `_selection_{field}`         | `_selection_state`            |
| Constraint           | `_check_{rule}`              | `_check_dates`                |
| Onchange             | `_onchange_{field}`          | `_onchange_partner_id`        |
| Delete guard         | `_unlink_except_{reason}`    | `_unlink_except_confirmed`    |
| Button action        | `action_{verb}`              | `action_confirm`              |

The compute, inverse and search names match the field's `compute=`, `inverse=` and `search=` values exactly.

### XML IDs

| Record          | ID                                         | Example                                      |
| --------------- | ------------------------------------------ | -------------------------------------------- |
| Form view       | `{model}_view_form`                        | `rental_order_view_form`                     |
| List view       | `{model}_view_list`                        | `rental_order_view_list`                     |
| Search view     | `{model}_view_search`                      | `rental_order_view_search`                   |
| Inherited view  | `{model}_view_{type}_inherit_{module}`     | `sale_order_view_form_inherit_rental`        |
| Action          | `{model}_action`                           | `rental_order_action`                        |
| Menu            | `{model}_menu`                             | `rental_order_menu`                          |
| Wizard view     | `{wizard}_view_form`                       | `rental_return_wizard_view_form`             |
| Group           | `group_{name}`                             | `group_rental_manager`                       |
| Record rule     | `{model}_rule_{scope}`                     | `rental_order_rule_company`                  |

`{model}` is `_name` with dots as underscores.

### Access Lines

| Column        | Rule                                  | Example                       |
| ------------- | ------------------------------------- | ----------------------------- |
| `id`          | `access_{model}_{role}`               | `access_rental_order_user`    |
| `model_id:id` | `model_{model}`                       | `model_rental_order`          |
