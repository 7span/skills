# Responses

## Purpose

Every endpoint returns the same JSON shapes, so the frontend handles all responses with the same code.

## Rules

### Response Shapes

1. Only controllers build responses. A service returns plain data or throws an error, and never touches `res`. 
2. Use these shapes:

| Endpoint        | Status | JSON                                                              |
| --------------- | ------ | ----------------------------------------------------------------- |
| List            | `200`  | `{ "data": [...], "meta": { "page": 1, "limit": 20, "total": 83 } }` |
| Detail          | `200`  | `{ "data": { "id": 1, "title": "..." } }`                         |
| Create          | `201`  | `{ "message": "Task created.", "data": { ... } }`                 |
| Update, action  | `200`  | `{ "message": "Task updated.", "data": { ... } }`                 |
| Delete          | `200`  | `{ "message": "Task deleted." }`                                  |
| Error           | `4xx`, `5xx` | `{ "message": "...", "errors": { ... } }`                   |

3. The payload key is always `data`, for one record and for a list. Do not name it after the resource (`task`, `tasks`).
   - **Why:** the frontend reads `data` for every endpoint, with no per-resource handling.
4. A list always returns `meta`, even when it returns every row.
5. Never return an array or a bare record at the top level of the body. Never return an empty body, except for `204`.
6. Write `message` as a short English sentence ending in a period.



### Errors

1. Services throw the custom error classes from `src/errors/`. Always pass a message, and pass the status code when it is not the default for that class:

    ```ts
    throw new NotFoundError("Task not found.");
    ```

2. `error-handler.middleware.ts` is the only place that turns an error into a response. Do not call `res.status(4xx).json()` in a controller or middleware to report an error.
3. Error responses have this shape. Validation errors use the same shape, keyed by field:

    ```json
    {
      "message": "Task not found.",
      "errors": {
        "message": ["Task not found."]
      }
    }
    ```

4. An unexpected error returns `500` with the message `Something went wrong.`. Log the real error with `lib/logger.ts` and never send the message or stack trace to the client.
