# Security

## Purpose

Every model declares who can read and change it, so no record is reachable by accident.

## Rules

### Access Lines

1. Give every model an access line in `security/ir.model.access.csv`, including every `TransientModel` wizard.

    ```
    id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
    access_rental_order_user,rental.order user,model_rental_order,base.group_user,1,1,1,0
    access_rental_order_manager,rental.order manager,model_rental_order,module.group_rental_manager,1,1,1,1
    ```

2. Fill all four permission columns with `0` or `1`.
3. Give managers more permissions than users.
4. Name the line as in Access Lines in [naming.md](naming.md).

### Groups and Record Rules

1. Declare groups in `security/security.xml`, listed in the manifest before the access CSV.
2. Add an `ir.rule` for every company-scoped model and every model where users see only their own records.

### Access Checks in Code

1. Check groups with `self.env.user.has_group("module.group_x")`.
2. Check record access with `record.check_access("write")`, `record.has_access("write")` and `records._filtered_access("read")`. Do not call `check_access_rights()` and `check_access_rule()`.

### sudo()

1. Ask the user before you write `sudo()`.
2. When the user approves, add a one-line comment that says why the code needs it.
   - **Why:** `sudo()` skips every access line and record rule. A reviewer must see the reason.
