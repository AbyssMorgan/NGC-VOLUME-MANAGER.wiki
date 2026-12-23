# Backup Send Status

Sends backup status data to an HTTP endpoint.

## Interactive

Use menu option **B5** and enter the destination URL.

The status of **all valid backup profiles** is sent, including hidden ones. There is no profile selection. To send the status of a single profile, use the CLI command with its name.

## Data sent

A separate request is sent for each profile. It includes:

- date, computer name and user name of the last backup,
- number and size of files that could not be copied, allocated or moved to trash,
- volume IDs and summary sizes of the source and destination.

> **Note:** Use an HTTPS address that you trust.

## CLI

```text
--backup-send-status <backup_name|auto> <url>
```

- `backup_name` - send the status of one profile.
- `auto` - send the status of **all** valid profiles.
- `url` - destination HTTP/HTTPS endpoint.

Example:

```text
--backup-send-status Photos https://example.com/status
```
