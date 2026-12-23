# Volume Send Status

Sends volume status data to an HTTP endpoint.

## Interactive

Use menu option **V10** and enter the destination URL.

The status of **all connected registered volumes** is sent. There is no volume selection. To send the status of a single volume, use the CLI command with its volume ID.

## Data sent

A separate request is sent for each volume. It includes:

- volume ID, name, group and registration date,
- computer name, device model and serial number, type, technology and encryption level,
- disk size, free space, trash size, number and total size of files,
- volume settings, including the cURL callback URL,
- date and status of the last validation.

> **Note:** Use an HTTPS address that you trust.

## CLI

```text
--volume-send-status <volume_id|auto> <url> [--json]
```

- `volume_id` - send the status of one volume.
- `auto` - send the status of **all** connected registered volumes. Not supported together with `--json`.
- `url` - destination HTTP/HTTPS endpoint.
- `--json` - output the result as JSON.

Example:

```text
--volume-send-status auto https://example.com/status
```
