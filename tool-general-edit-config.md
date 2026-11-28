# Edit Config

Edits the global NGC Volume Manager configuration. This editor modifies `config.ini` and saves changes when `#` is entered to leave the editor.

## Interactive

Use menu option **G2**. The editor displays the current values, prompts for a configuration ID, and reloads the menu after each change.

- Enter `#` in a setting prompt or at the **Config ID** prompt to save pending changes and exit.
- Pressing `#` in the Linux volume-search-folder submenu returns to the folder actions menu, not the complete configuration editor.

## Configuration reference

| ID | Setting | Accepted value / editor behavior | Default / special value |
|---|---|---|---|
| `01` | Logs folder | Select or enter an existing directory. The directory is used for event and error log files. | Platform-dependent; defaults to the application's local log location. |
| `02` | Volume info folder | Select or enter a directory for cached and registered volume information. | `PATH_VOLUME_INFO` defaults to `<app data>/VolumeInfo`. |
| `03` | Write buffer size | Enter a byte size from **4 KiB** to **8 MiB**. Values outside the range are rejected with `Value must be in range`. | **64 KiB**. |
| `04` | HTTP version | Select one numeric HTTP option: `0` = HTTP 1.0, `1` = HTTP 1.1, `2` = HTTP 2.0. HTTP 3.0 is reserved in the dictionary and currently not enabled. | HTTP 1.1. |
| `05` | Logs clean after days | Enter an integer number of days. | `0` disables automatic log cleanup. |
| `T1` | Logs events | Confirm `Y` or `N` to enable or disable event logging. | Enabled. |
| `T2` | Logs errors | Confirm `Y` or `N` to enable or disable error logging. | Enabled. |
| `T3` | Open events log | Confirm `Y` or `N` to open the event log after an interactive operation finishes. | Disabled. |
| `T4` | Open errors log | Confirm `Y` or `N` to open the error log after an interactive operation finishes. | Enabled. |

## Linux-only settings

| ID | Setting | Accepted value / editor behavior | Special value |
|---|---|---|---|
| `U1` | Open file binary | Enter a binary/file-opener executable path. If the path does not exist, the setting is cleared. | `None` / unset. |
| `U2` | Volume search folders | Manage a semicolon-separated list of directories used when discovering volumes. Actions: `1` adds a folder, `2` removes a listed folder, `#` returns to the config editor. | No folders means volume search uses no configured folders. Default search folders are `/media` and `/mnt`. |

### `U2` volume-search folder operations

| Action | Behavior |
|---|---|
| `1` | Prompts for a folder and appends it to `VOLUME_INFO_SEARCH_FOLDERS`. |
| `2` | Lists every configured folder by numeric index and removes the selected entry. |
| `#` | Stops editing the folder list and returns to the folder-actions loop; enter `#` there or at **Config ID** to exit the editor. |

When the last search folder is removed, `VOLUME_INFO_SEARCH_FOLDERS` is set to `null`.

## Platform-specific defaults

| Platform | Data folder | Log folder | Volume search folders |
|---|---|---|---|
| Windows | `%LOCALAPPDATA%\NGC-VOLUME-MANAGER\Data` | `%LOCALAPPDATA%\NGC-VOLUME-MANAGER\Logs` | Configured by the editor; no fixed default search-folder list. |
| Linux | `$HOME/.config/NGC-VOLUME-MANAGER/Data` | `$HOME/.local/share/NGC-VOLUME-MANAGER` | `/media;/mnt` |
| macOS | `$HOME/Library/Application Support/NGC-VOLUME-MANAGER/Data` | `$HOME/Library/Logs/NGC-VOLUME-MANAGER` | `/media;/mnt` |

## CLI

This tool is available only in interactive mode.