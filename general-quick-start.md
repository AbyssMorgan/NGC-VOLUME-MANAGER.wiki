# Quick Start

This guide creates a first backup from one disk to another. [Install the program](general-install) before you start.

> **Warning:** Try it on test folders first. The backup makes the destination match the source: files that are not on the source are moved to `.Trash` on the destination. Do not use a destination that contains your only copy of any data.

## 1. Prepare the disks

Create the same top-level folders on both disks, for example `Photos` and `Documents`. Files placed directly in the root of a disk are not included.

On Linux/MacOS, volumes are searched in `/media` and `/mnt` by default. Other locations can be added in [Edit Config](tool-general-edit-config), option `U2`.

## 2. Register both disks

Start the program without arguments and use **V1** ([Volume Register](tool-volume-register)) once for the source and once for the destination.

- Select the **same hash algorithm** for both disks.
- For **Action on corrupted**, `report` is the safest choice because it does not change any files.
- For **Trash clean after**, `0` keeps trashed files until you delete them.
- When asked about `folders.lst`, answer `Y`, add the folders from step 1 and enter `$` to save.

## 3. Validate the source

Use **V4** ([Volume Validate Files](tool-volume-validate-files)) and select the source disk. The first run calculates a checksum for every file, so it can take a long time.

## 4. Create a backup profile

Use **B1** ([Backup Edit Config](tool-backup-edit-config)).

1. Enter `+` and type a name, for example `Photos`.
2. Enter `F1`, then `1`, and select the source disk.
3. Enter `F2`, then `1`, and select the destination disk.
4. Check that source and destination are not swapped.
5. Enter `#` to save.

## 5. Make the backup

Use **B2** ([Backup Make](tool-backup-make)) and select the profile. The backup starts immediately. When it finishes, check the summary for errors.

## Next backups

Always validate the source first, then make the backup:

1. **V4** - Volume Validate Files on the source
2. **B2** - Backup Make

The same from the command line on Linux:

```bash
./NGC-VOLUME-MANAGER-v2.8.2-PHP-8.6.ngcp --volume-validate-files <source_volume_id>
./NGC-VOLUME-MANAGER-v2.8.2-PHP-8.6.ngcp --backup-make Photos
```

Use `--volume-get-list` to find the volume ID.
