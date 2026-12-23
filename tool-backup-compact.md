# Backup Compact

Compacts a backup destination by moving data to first free volume.

## Interactive

Use menu option **B3** and select a backup profile. Confirm startup with `Y`. Answer `N` to cancel and return to the tool menu.

## CLI

```text
--backup-compact <backup_name>
```

`backup_name` is the name of an existing backup profile.

Example:

```text
--backup-compact Photos
```