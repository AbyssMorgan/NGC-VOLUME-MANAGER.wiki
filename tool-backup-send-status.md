# Backup Send Status

Sends backup status data to an HTTP endpoint.

## Interactive

Use menu option **B5**.

Select a backup profile and enter a destination URL.

## CLI

```text
--backup-send-status <backup_name|auto> <url>
```

- `backup_name|auto` — profile name or `auto` for automatic selection.
- `url` — destination HTTP/HTTPS endpoint.

Example:

```text
--backup-send-status Photos https://example.com/status
```