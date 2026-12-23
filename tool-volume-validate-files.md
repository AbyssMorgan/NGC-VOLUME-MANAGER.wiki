# Volume Validate Files

Scans the folders listed in `folders.lst`, adds new files to the integrity database and verifies checksums of known files.

Run it after adding, changing or deleting files. Backup, copy and move read the file list from this database, so they do not see files that have not been validated yet.

## Interactive

Use menu option **V4**.

1. Select a volume, or enter `#` to cancel.
2. Answer `Do you want to perform a full verification (Y/N)`.

> **Note:** `N` does not cancel. It starts the standard validation.

| Mode | What is checked |
|---|---|
| Standard (`N`) | New files, changed files and files whose checksum is older than **Checksum deprecation days** |
| Full (`Y`) | All files |

## Corrupted files

If a file has not been modified but its checksum is different, the **Action on corrupted** setting decides what happens:

| Action | Behavior |
|---|---|
| `report` | Writes an error to the log |
| `update` | Accepts the current content and saves its new checksum |
| `trash` | Moves the file to `.Trash` |

The setting can be changed in [Volume Edit Config](tool-volume-edit-config).

## CLI

```text
--volume-validate-files <volume_id> [--validate-full]
```

- `volume_id` - ID of the volume to validate.
- `--validate-full` - perform a full validation instead of the standard validation.

Example:

```text
--volume-validate-files 5F03-9B4E-F005-8A1D-652F-13D6-1237-5A5B --validate-full
```
