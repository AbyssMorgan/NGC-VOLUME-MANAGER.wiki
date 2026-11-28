# Abort Operation

Stops active Volume Manager operations.

## Interactive

Use menu option **G1**.

The tool asks for the operation type and name or allows `all` values to abort matching operations.

## CLI

```text
--abort-operation <operation_type|all> <operation_name|all> [--json]
```

- `operation_type` — operation category, or `all`.
- `operation_name` — operation name, or `all`.
- `--json` — output the result as JSON.

Example:

```text
--abort-operation all all
```