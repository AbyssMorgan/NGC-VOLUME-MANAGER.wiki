# Volume Register

Registers a folder or storage volume with NGC Volume Manager.

## Interactive

Use menu option **V1**.

Enter a disk or folder path, then provide config.

When you use folder you can have only one folder level, and you can't combine folder + same disk.

Example:
```
A:\
X:\Volume 1
X:\Volume 2
```

The program asks for these values in order:

| Prompt | Accepted value |
|---|---|
| Volume group | 3–64 characters |
| Volume name | 3–64 characters |
| Hash algorithm | Selected by number. All volumes used in one backup, copy or move must use the same algorithm. |
| Device type | `Internal`, `External` or `File` |
| Device technology | `M.2`, `SSD`, `HDD` or `FLASH` |
| Device encryption | `None` or `LEVEL 1`–`LEVEL 3`. Informational only: the number of encryption algorithms used in VeraCrypt, for example AES(Twofish) is level 2. |
| Reservation size | Space to keep free, greater than zero, for example `10 GiB` |
| Minimum database size | Size, for example `100 MiB`. A warning is logged when the integrity database grows above it. |
| Checksum deprecation days | Number of days after which a checksum is verified again |
| Action on corrupted | `report`, `update` or `trash`. See [Volume Validate Files](tool-volume-validate-files). |
| Trash clean after | Days, `0` disables automatic cleanup |
| Follow symlinks | `Y` / `N` |
| Is original | `Y` / `N` |

Maximum allocation size is not asked here. It is set to `0` (whole disk) and can be changed in [Volume Edit Config](tool-volume-edit-config).

At the end the program offers to edit `folders.lst`. Select at least one folder: only folders on this list are validated and backed up.

A `.Volume` directory is created on the selected disk and its `VolumeInfo.ini` file is initialized. Enter `#` to cancel. The `Y` / `N` prompts do not accept `#`.

SMB Network disks are supported.
