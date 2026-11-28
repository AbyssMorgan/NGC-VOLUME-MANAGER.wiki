# Volume Send Status

Sends volume status data to an HTTP endpoint.

## Interactive

Use menu option **V10**.

Select a volume, enter the destination URL, and send the status.

## CLI

```text
--volume-send-status <volume_id|auto> <url> [--json]
```

- `volume_id|auto` - volume ID, or `auto` to detect it.
- `url` - destination HTTP/HTTPS endpoint.
- `--json` - return the status in JSON where supported.

Example:

```text
--volume-send-status auto https://example.com/status
```