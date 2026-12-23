# Volume Cleanup Trash

Permanently deletes old files from the `.Trash` folder of a volume.

> **Warning:** Deleted files cannot be restored by the program.

## Interactive

Use menu option **V12**.

Enter the retention period in days. The cleanup covers **all connected registered volumes** and does not offer volume selection.

- Enter `0` to delete nothing.
- Enter `#` to cancel.
- Confirm startup with `Y`. Answer `N` to cancel and return to the tool menu.

To clean a single volume, use the CLI command with its volume ID.

## CLI

```text
--volume-cleanup-trash <volume_id|auto> [days] [--json]
```

- `volume_id` - clean one volume.
- `auto` - clean **all** connected registered volumes. Not supported together with `--json`.
- `days` - minimum age of a trash folder before removal. When omitted, each volume uses its own **Trash clean after days** setting.
- `--json` - output the result as JSON.

Examples:

```text
--volume-cleanup-trash 5F03-9B4E-F005-8A1D-652F-13D6-1237-5A5B 30
--volume-cleanup-trash auto 30
```
