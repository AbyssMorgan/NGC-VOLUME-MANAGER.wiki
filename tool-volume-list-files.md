# Volume List Files

Scans the folders configured in `folders.lst` and writes a selected list of files to an output file.

The tool uses the volume include and exclude lists from `.Volume/include.lst` and `.Volume/exclude.lst`. It does not modify the integrity database.

## Interactive

Use menu option **V13**.

1. Select a volume, or enter `#` to cancel.
2. Select the output file. If it already exists, confirm whether it should be overwritten. Answering `N` lets you select another output file.
3. Answer `Y` or `N` for each list:
   - `List included files`
   - `List excluded files`
   - `List invalid files`

At least one list must be selected.

## Output format

```text
Action;File size;Path
INCLUDE;15448;"/media/data/test1.txt"
EXCLUDE;10000;"/media/data/test2.txt"
INVALID;10000;"/media/ data/test3.txt"
```

- `INCLUDE` - the file passed the include and exclude filters and is valid for the configured Windows path restrictions.
- `EXCLUDE` - the file was excluded by `include.lst` or `exclude.lst`.
- `INVALID` - the file passed the include and exclude filters but failed Windows path validation.

## CLI

```text
--volume-list-files <volume_id> <output_file> [--include] [--exclude] [--invalid]
```

- `volume_id` - ID of the volume to scan.
- `output_file` - destination file. The parent directory is created when it does not exist.
- `--include` - include `INCLUDE` rows in the output.
- `--exclude` - include `EXCLUDE` rows in the output.
- `--invalid` - include `INVALID` rows in the output.

At least one of `--include`, `--exclude` or `--invalid` is required.

Example:

```text
--volume-list-files 5F03-9B4E-F005-8A1D-652F-13D6-1237-5A5B C:\reports\volume-files.txt --include --exclude --invalid
```
