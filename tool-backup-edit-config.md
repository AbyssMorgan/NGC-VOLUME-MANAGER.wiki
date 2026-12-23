# Backup Edit Config

Creates and edits backup profiles stored as `.ini` files in the backup configuration directory.

## Interactive

Use menu option **B1**.

### Profile selection

The editor lists existing profiles with numeric IDs.

- A profile marked `[Hidden]` is hidden from normal profile selection menus.
- A profile marked `[Invalid]` does not pass backup-configuration validation.
- Enter `+` to create a new profile.
- Enter `-` to delete a profile.
- Enter `#` to leave the profile editor.

### Creating a profile

1. Enter a backup name containing **3–64 characters**.
2. The name must not match an existing backup configuration filename.
3. The editor creates `<backup name>.ini`.
4. Source and destination lists are initially empty and are marked `None (Required)` until configured.

## Profile settings

| ID | Setting | Accepted value / behavior | Notes |
|---|---|---|---|
| `01` | Backup name | Text, 3–64 characters and unique among profile filenames | Renames the `.ini` file and reloads the profile. Windows filename comparison is case-insensitive. |
| `02` | cURL callback | Valid URL or empty value | Empty value disables callback delivery. |
| `03` | Mirror mode | `Y` / `N` | See [Mirror mode](#mirror-mode). Default: `Y`. |
| `04` | Clear empty folders | `Y` / `N` | Removes empty folders from destination volumes at the end of the backup. Default: `Y`. |
| `05` | Clear unknown files | `Y` / `N` | Moves files that are not recorded in the destination integrity database to `.Trash`. Only folders listed in the destination `folders.lst` are checked. Default: `Y`. |
| `06` | Hide in selection | `Y` / `N` | Hides the profile from normal selection lists while retaining direct access by name. |
| `07` | Pause before copy new elements | `Y` / `N` | Interactive mode only. The pause happens **after** files have already been moved to `.Trash`. Default: `N`. |
| `08` | Max allocation size | Byte size; `0` means the whole disk space | Limits the destination allocation available to the backup operation. |

### Mirror mode

| Value | How files are matched | Effect |
|---|---|---|
| `Y` | Checksum and path | Every source path is kept, including several copies of the same content. A renamed file is copied again and the old one is moved to `.Trash`. |
| `N` | Checksum only | Files with identical content are backed up **once**. A file renamed on the source is renamed on the destination without copying. |

Both modes move files that no longer exist on the source to `.Trash`. See [Backup Make](tool-backup-make).

## Source and destination volume lists

| ID | Setting | Accepted value / behavior |
|---|---|---|
| `F1` | Sources | Add or remove registered volume IDs. Each source is displayed with its cached name and online/offline status. |
| `F2` | Destinations | Add or remove registered volume IDs. Each destination is displayed with its cached name and online/offline status. |

### Volume-list submenu

Each source or destination list has the following actions:

| Action | Behavior |
|---|---|
| `1` | Opens volume selection and adds the selected registered volume ID. The editor excludes volumes already unsuitable for the relevant backup combination. |
| `2` | Lists configured volumes by numeric ID and removes the selected volume ID. |
| `#` | Returns to the backup profile editor. |

An online volume is labeled with its mounted path. An unavailable or unmounted volume is labeled `[Offline]`.

## Stored configuration keys

| Key | Purpose |
|---|---|
| `NGC_VM_BACKUP_NAME` | Profile name and `.ini` filename. |
| `NGC_VM_CURL_CALLBACK` | Optional callback URL. |
| `NGC_VM_MIRROR_MODE` | Mirror mode toggle. |
| `NGC_VM_CLEAR_EMPTY_FOLDERS` | Empty-folder cleanup toggle. |
| `NGC_VM_CLEAR_UNKNOWN_FILES` | Unknown-file cleanup toggle. |
| `NGC_VM_HIDE_IN_SELECTION` | Profile visibility toggle. |
| `NGC_VM_PAUSE_BEFORE_COPY_NEW_ELEMENTS` | Pre-copy pause toggle. |
| `NGC_VM_MAX_ALLOCATION_SIZE` | Maximum destination allocation size. |
| `NGC_VM_SOURCE` | Semicolon-separated source volume IDs. |
| `NGC_VM_DESTINATION` | Semicolon-separated destination volume IDs. |

## Save and exit behavior

- Enter `#` at the **Config ID** prompt to save changed backup settings and return to profile selection.
- Enter `#` while creating a profile or renaming it to cancel the prompt flow.
- Renaming a profile saves it, renames the file, reloads the configuration, and pauses for confirmation before returning to the editor.
- Source and destination changes remain in the in-memory profile until the editor saves them or is exited through `#`.

## CLI

This tool is available only in interactive mode.
