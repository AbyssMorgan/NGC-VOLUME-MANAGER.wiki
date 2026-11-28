# Volume Data Move

Moves data from one registered volume to another.

## Interactive

Use menu option **V7**.

1. Select the source volume.
2. Select the destination volume.
3. Choose whether to use custom `include.lst` and `exclude.lst` files.
4. Confirm the operation.

## CLI

```text
--volume-data-move <source_volume_id> <destination_volume_id> [--include <file>] [--exclude <file>] 
```

- `--include <file>` — use a custom include-list file.
- `--exclude <file>` — use a custom exclude-list file.

Example:

```text
--volume-data-move 5F03-9B4E-F005-8A1D-652F-13D6-1237-5A5B 49F0-BAD2-9968-7C62-3341-8217-8BFD-75D8
```