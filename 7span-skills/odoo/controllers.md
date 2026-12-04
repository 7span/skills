# Controllers

## Purpose

Every route declares its type, authentication and methods, so its exposure is clear from one line.

## Rules

### Routes

1. Set `type=`, `auth=` and `methods=` on every route.

    ```py
    @http.route("/rental/status/<int:order_id>", type="jsonrpc", auth="user", methods=["POST"])
    def rental_status(self, order_id):
        order = request.env["rental.order"].browse(order_id).exists()
        order.check_access("read")
        return {"state": order.state}
    ```

2. Use `type="jsonrpc"` for JSON routes. `type="json"` is a deprecated alias since 19.0.
3. Set `csrf=False` only for a real external caller, such as a payment webhook, with a one-line comment naming it.
4. Check record access before you return data: `check_access()` or a domain filtered by the user. `auth="user"` alone does not check the record.
5. Keep business logic in model methods. The controller reads the request, calls the model and returns the result.
6. Do not write raw SQL in a controller. Do not use `sudo()` unless the user approves it (see [security.md](security.md)).
7. Return grouped data with `formatted_read_group()`, not `_read_group()` (see Grouped Reads in [models.md](models.md)).
