# Backup Make

Makes the destination volumes match the source volumes of a backup profile.

> **Warning:** This is a synchronization, not an archive. Files that are no longer recorded on the source are moved to `.Trash` on the destination.

## Before you start

- Run [Volume Validate Files](tool-volume-validate-files) on every source volume. The backup reads the file list from the integrity database, so new files that have not been validated are not backed up.
- All source and destination volumes must use the same hash algorithm.
- Check **Trash clean after days** on the destination volumes. Old trash is deleted permanently at the start of each backup when this value is greater than `0`.

## What happens

1. File lists are loaded from the source and destination databases, and old destination trash is cleaned.
2. Destination files that are missing from the source lists are moved to `.Trash`.
3. If **Clear unknown files** is enabled (default), files that are not in the destination database are moved to `.Trash`.
4. If **Mirror mode** is disabled, files renamed on the source are renamed on the destination.
5. If **Pause before copy new elements** is enabled, the program waits for a key press (interactive mode only).
6. New files are copied and verified by checksum. The first destination volume with enough space is used. If a file still exists at the target path (for example an unknown file while **Clear unknown files** is disabled), it is deleted permanently, not moved to `.Trash`.
7. If **Clear empty folders** is enabled (default), empty folders are removed from the destination.

Trashed files are stored on the same destination volume in `.Trash/<date and time>/` with their original path. To restore a file, copy it back from there before the trash is cleaned.

The options are described in [Backup Edit Config](tool-backup-edit-config).

## Interactive

Use menu option **B2** and select a backup profile. Confirm startup with `Y`. Answer `N` to cancel and return to the tool menu. Enter `#` instead of a profile to cancel.

## CLI

```text
--backup-make <backup_name>
```

`backup_name` is the name of an existing backup profile.

Example:

```text
--backup-make Photos
```
