# Volume Edit Config

Edits configuration and file-selection data for a registered volume.

## Interactive

Use menu option **V2**.

1. Select a registered volume.
2. The editor displays the volume information, volume settings, and contents of `.Volume/folders.lst`, `.Volume/include.lst`, and `.Volume/exclude.lst`.
3. Enter a configuration ID to change a setting.
4. Enter `#` to return from the volume editor or finish the selected volume configuration.

Before editing, the tool opens the volume integrity database and updates volume information from `VolumeInfo.ini`.

## Volume and device settings

| ID | Setting | Accepted value / behavior | Notes |
|---|---|---|---|
| `[??]` / read-only | Volume ID | Displayed only | Generated volume identifier. |
| `[??]` / read-only | Volume register date | Displayed only | Original registration timestamp. |
| `V1` | Volume group | Text, 3–64 characters | Updates `VolumeInfo.ini` and the local volume-name cache. |
| `V2` | Volume name | Text, 3–64 characters | Updates `VolumeInfo.ini` and the local volume-name cache. |
| `D1` | Device computer name | Text, 3–64 characters | Computer associated with the device metadata. |
| `D2` | Device model | Text, 3–64 characters | Device model description. |
| `D3` | Device serial | Text, 3–64 characters | Device serial number or identifier. |
| `D4` | Device technology | `M.2`, `SSD`, `HDD`, or `FLASH` | Selected by numeric option. |
| `D5` | Device type | `Internal`, `External`, or `File` | Selected by numeric option. |
| `D6` | Device encryption | `None`, `LEVEL 1`, `LEVEL 2`, or `LEVEL 3` | Selected by numeric option. |
| `D7` | Device hash algorithm | SHA3-224/256/384/512, SHA224/256/384/512, SHA512/224/256, Whirlpool, or MD5 | Selected by numeric option. |

## Operation and integrity settings

| ID | Setting | Accepted value / behavior | Notes |
|---|---|---|---|
| `C1` | Action on corrupted | `report`, `update`, or `trash` | Determines how a corrupted file is handled. |
| `C2` | cURL callback | Valid URL or empty value to disable | Stored in volume configuration and integrity metadata. |
| `C3` | Data order | `ASC` or `DESC` | Controls ascending or descending database result ordering. |
| `C4` | Data order by | `id`, `path`, `checksum`, `mime_type`, `size`, `modification_date`, or `validation_date` | Selects the database field used for ordering. |
| `C5` | Checksum deprecation days | Integer number of days | Controls when a checksum is considered deprecated. |
| `S1` | Minimum database size | Byte size | Used to warn that the database may be too large for efficient operation. |
| `S2` | Reservation size | Byte size | Prevents the configured amount of space from being used for allocation. |
| `S3` | Max allocation size | Byte size; `0` means whole disk space | Limits space available for copy or backup allocation. |
| `T1` | Trash clean after days | Integer; `0` disables cleanup | Used by trash cleanup operations. |
| `T2` | Follow symlinks | `Y` / `N` | Determines whether symlinks are followed during operations. |
| `T3` | Is original | `Y` / `N` | Marks the volume as an original data source. |
| `T4` | Windows path restriction | `Y` / `N` | Enables Windows path restrictions during operations. |
| `T5` | Update validation date on copy | `Y` / `N` | Updates validation metadata when files are copied. |

## File-selection lists

| ID / label | File | Required / optional | Editor behavior |
|---|---|---|---|
| `F1` | `.Volume/folders.lst` | Required | Toggles top-level folders included by the volume. Enter `$` to save and return, or `#` to discard and return. |
| `[??]` | `.Volume/include.lst` | Optional | Displayed only in this editor; custom include files are supplied when running copy/move operations. |
| `[??]` | `.Volume/exclude.lst` | Optional | Displayed only in this editor; custom exclude files are supplied when running copy/move operations. |

### `folders.lst` editor behavior

- The editor merges the volume's top-level folders with folders already present in `folders.lst`.
- `.Volume` is excluded from the selectable list.
- `ON LIST` identifies folders already included.
- `NOT USED` identifies folders not currently included.
- `INVALID FOLDER` is shown for invalid paths or file paths instead of folders.
- Entering `$` writes selected top-level folder names to `.Volume/folders.lst`, one name per line.
- Entering `#` closes the folders editor without saving its pending folder selections.
- When confirming removal or addition, enter `Y` or `N`.

## CLI

This tool is available only in interactive mode.