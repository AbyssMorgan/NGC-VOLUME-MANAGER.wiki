# CLI Syntax

NGC Volume Manager can be run as a command-line program on Windows, Linux, and macOS.

## Global commands

```text
--interactive
--help
--<tool-command> [arguments]
```

- `--interactive` - start the interactive menu.
- `--help` - print registered CLI commands and argument syntax.
- `--json` - request JSON output where supported.

Arguments containing spaces should be quoted according to the operating system shell.

## JSON output

The global `--json` switch is detected in addition to tool-specific `[--json]` arguments. Tools that support JSON return structured JSON instead of formatted console tables.

## Commands

### General

| Command | Arguments |
|---|---|
| `--abort-operation` | `<operation_type\|all> <operation_name\|all> [--json]` |
| `--get-operations-list` | `[--json]` |

### Volumes

| Command | Arguments |
|---|---|
| `--volume-update-meta` | none |
| `--volume-validate-files` | `<volume_id> [--validate-full]` |
| `--volume-check-duplicates` | `<volume_id>` |
| `--volume-data-copy` | `<source_volume_id> <destination_volume_id> [--include <file>] [--exclude <file>]` |
| `--volume-data-move` | `<source_volume_id> <destination_volume_id> [--include <file>] [--exclude <file>]` |
| `--volume-get-list` | `[--json]` |
| `--volume-get-path` | `<volume_id> [--json]` |
| `--volume-identify` | `<path> [--json]` |
| `--volume-send-status` | `<volume_id\|auto> <url> [--json]` |
| `--volume-statistic` | `<volume_id> [--json]` |
| `--volume-statistic-offline` | `<volume_id> [--json]` |
| `--volume-cleanup-trash` | `<volume_id\|auto> [days] [--json]` |

### Backups

| Command | Arguments |
|---|---|
| `--backup-get-list` | `[--json]` |
| `--backup-make` | `<backup_name>` |
| `--backup-send-status` | `<backup_name\|auto> <url>` |
| `--backup-compact` | `<backup_name>` |
| `--backup-statistic` | `<backup_name> [--json]` |

## Argument notation

- `<value>` - required value.
- `[value]` - optional value.
- `a\|b` - alternative value.
- `--option value` - named option followed by its value.

Use `--help` to print the commands registered by the active build.