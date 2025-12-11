# Configuration File
The main configuration file for Parallel. Used to specify global settings across the CLI and the background service.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| MaxConcurrentVaults | integer | Maximum number of vaults that can sync in parallel. |
| MaxConcurrentProcesses | integer | Maximum number of parallel processes per vault. |
| MaxConcurrentTransfers | integer | Maximum number of parallel file transfers per vault. |
| RetentionPeriod | integer | Number of days to retain a file before it can be cleaned. |
| CleanDirectories | string | Array of directories to be cleaned by default. |

> **Note:** `MaxConcurrentProcesses` and `MaxConcurrentTransfers` are **per vault**, not global.

# Vault Configuration
Used to configure per vault profiles.