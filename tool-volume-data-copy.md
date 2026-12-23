# Volume Data Copy

Copies data from one registered volume to another.

The file list comes from the source integrity database. Run [Volume Validate Files](tool-volume-validate-files) on the source first, otherwise new files are skipped.

## Interactive

Use menu option **V6**.

1. Select the source volume.
2. Select the destination volume.
3. Choose whether to use custom `include.lst` and `exclude.lst` files. If you answer `N`, the lists from the source `.Volume` folder are used when they exist.
4. Confirm startup with `Y`. Answer `N` to cancel and return to the tool menu.

> **Note:** The operation does not start until the confirmation is accepted.

## Behavior

- Both volumes must use the same hash algorithm.
- Every copied file is verified by checksum.
- Files that already exist on the destination are not overwritten. They are reported as errors.

## CLI

```text
--volume-data-copy <source_volume_id> <destination_volume_id> [--include <file>] [--exclude <file>]
```

- `--include <file>` - use a custom include-list file.
- `--exclude <file>` - use a custom exclude-list file.

Example:

```text
--volume-data-copy 5F03-9B4E-F005-8A1D-652F-13D6-1237-5A5B 49F0-BAD2-9968-7C62-3341-8217-8BFD-75D8 --exclude C:\lists\exclude.lst
```
