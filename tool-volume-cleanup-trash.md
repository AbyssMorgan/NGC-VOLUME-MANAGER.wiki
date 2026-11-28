# Volume Cleanup Trash

Removes old files from the volume trash directory.

## Interactive

Use menu option **V12**.

Select a volume and enter the retention period in days.

## CLI

```text
--volume-cleanup-trash <volume_id|auto> [days] [--json]
```

- `volume_id|auto` - volume ID or `auto` for automatic detection.
- `days` - minimum file age before removal. The configured value may be used when omitted.
- `--json` - output the result as JSON.

Example:

```text
--volume-cleanup-trash auto 30
```