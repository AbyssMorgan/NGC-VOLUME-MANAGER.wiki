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

- Volume group (3–64 characters)
- Volume name (3–64 characters)
- Hash algorithm
- Device type
- Device technology
- Encryption level (Meta flag determine how much encryption algorithm is used via VeraCrypt example: AES(Twofish) is level 2)
- Reservation size
- Maximum allocation size

A `.Volume` directory is created on the selected disk and its `VolumeInfo.ini` file is initialized. Enter `#` during prompts to cancel.

SMB Network disks are supported.