# Volume Validate Files

Validates files stored on a registered volume.

## Interactive

Use menu option **V4**.

Select a volume and confirm or cancel the validation operation.

## CLI

```text
--volume-validate-files <volume_id> [--validate-full]
```

- `volume_id` — ID of the volume to validate.
- `--validate-full` — perform a full validation instead of the standard validation.

Example:

```text
--volume-validate-files 5F03-9B4E-F005-8A1D-652F-13D6-1237-5A5B --validate-full
```