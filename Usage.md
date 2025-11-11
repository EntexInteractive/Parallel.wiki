# Configuration File
The main configuration file for Parallel. Used to specify global settings across the CLI and the background service.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| MaxConcurrentVaults | integer | The max allowed vaults for parallel synchronization. |
| MaxConcurrentProcesses | integer | The max allowed amount of parallel processes. |
| RetentionPeriod | integer | The amount of days to hold a file before it can be cleaned. |
| CleanDirectories | string | An array of directories to be defaulted when cleaned. |

# Vault Configuration
Used to configure per vault profiles.

# CLI Reference

## Clean
```
parallel clean [--path] [--days] [--recursive] [--verbose]
```
Cleans up the file system by removing old files. Only removes files outside of the `RetentionPeriod` in the main config file or by using the `--days` option.

| Parameter | Short hand | Type | Description |
| --------- | ---------- | ---- | ----------- |
| --path | -p | string | The path to clean. |
| --days | -d | integer | The amount of days to hang onto files.
| --recursive | -R | bool | If to include subdirectories. |
| --verbose | -v | bool | If to use verbose output. |

*Note: The days specified in the command cannot be lower than the RetentionPeriod in the main config.*

