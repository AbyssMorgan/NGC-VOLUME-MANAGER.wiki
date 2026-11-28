# Volume Statistic (Offline)

Displays volume statistics without requiring the volume to be currently mounted or available.

## Interactive

Use menu option **V9**.

## CLI

```text
--volume-statistic-offline <volume_id> [--json]
```

- `volume_id` - ID of the registered volume.
- `--json` - output the result as JSON.

Example:

```text
--volume-statistic-offline 5F03-9B4E-F005-8A1D-652F-13D6-1237-5A5B --json
```