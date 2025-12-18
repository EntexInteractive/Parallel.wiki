# Vaults

A **Vault** is a storage target managed by Parallel for sending and receiving files. Vaults can be local or remote, and multiple vaults can be active at the same time. The number of vaults is limited by the `MaxConcurrentVaults` property in the main [configuration](https://github.com/TheGuitarleader/Parallel/wiki/Configuration#configuration-file).

### What Can Be a Vault?
Parallel supports a wide range of storage backends as vaults, including:
- External drives (USB, Thunderbolt, etc.)
- Network-attached storage (NAS)
- Remote servers accessed via SSH
- S3-compatible object storage (e.g. Storj, Wasabi)

### Concurrency and Performance
Parallel transfers files concurrently to maximize throughput. Concurrency is bounded to avoid overwhelming disk or network resources and works consistently across supported platforms. By default, it is limited by the system's core count, but can be changed with the `MaxConcurrentProcesses` property in the main [configuration](https://github.com/TheGuitarleader/Parallel/wiki/Configuration#configuration-file).

Actual performance depends on factors such as:
- Core count
- Drive speed
- File system formatting
- Network bandwidth and latency
- Other system and environmental factors

### File System Considerations
Choosing the correct file system ensures Parallel can achieve maximum throughput and avoid file system-specific limitations.

Recommended file systems by platform:
- Windows: **NTFS**
- Linux: **ext4**
- macOS: **APFS**

### Cross-Platform Data Movement
If your workflow involves moving data between different operating systems, the following approaches are recommended to avoid file system compatibility issues and provide predictable behavior.

Preferred approaches:
- S3-compatible object storage
- SSH-based vaults

If an external drive must be shared between operating systems, it is **highly recommended** to format the drive as **exFAT**, which is supported by Windows, Linux, and macOS. Note that exFAT may offer lower performance and fewer guarantees than native file systems.

### What to Avoid
- Using non-native file systems for long-term, high-throughput vaults
- Relying on SMB or shared network folders for cross-platform workflows where performance or correctness matters

# Workflows

# Housekeeping

## Directory Cleaning Guide
It is worth noting that while Parallel is designed to exclusively delete files older than the specified retention period, you should exercise caution regarding the data being removed and its potential impact on your system. Below is a list of directories I've found that are worth cleaning regularly and can be cleaned safely.

### Windows System
```
C:\Users\%USERPROFILE%\AppData\Local\Temp
C:\Users\%USERPROFILE%\AppData\Local\CrashDumps
C:\Windows\Temp
```

### Developer Tools
#### JetBrains
```
C:\Users\%USERPROFILE%\AppData\Local\JetBrains\*\caches
C:\Users\%USERPROFILE%\AppData\Local\JetBrains\*\index
C:\Users\%USERPROFILE%\AppData\Local\JetBrains\*\log
C:\Users\%USERPROFILE%\AppData\Local\JetBrains\*\tmp
```

#### Visual Studio
```
C:\Users\%USERPROFILE%\AppData\Local\Microsoft\VSCommon
C:\Users\%USERPROFILE%\AppData\Local\Microsoft\VisualStudio\Packages
C:\Users\%USERPROFILE%\AppData\Local\Microsoft\VisualStudio\*\ComponentModelCache
```

#### Visual Studio Code
```
C:\Users\%USERPROFILE%\AppData\Roaming\Code\Cache
C:\Users\%USERPROFILE%\AppData\Roaming\Code\CachedData
```

#### npm, pnpm, and yarn
```
C:\Users\%USERPROFILE%\AppData\Local\npm-cache
C:\Users\%USERPROFILE%\AppData\Local\pnpm-store
C:\Users\%USERPROFILE%\AppData\Local\Yarn\Cache
```

### Browser Caches
#### Chrome
```
C:\Users\%USERPROFILE%\AppData\Local\Google\Chrome\User Data\Default\Cache
C:\Users\%USERPROFILE%\AppData\Local\Google\Chrome\User Data\Default\Code Cache
C:\Users\%USERPROFILE%\AppData\Local\Google\Chrome\User Data\Default\GPUCache
```

#### Edge
```
C:\Users\%USERPROFILE%\AppData\Local\Microsoft\Edge\User Data\Default\Cache
```

### GPU Shader Caches
#### NVIDIA
```
C:\Users\%USERPROFILE%\AppData\Local\NVIDIA\DXCache
C:\Users\%USERPROFILE%\AppData\Local\NVIDIA\GLCache
C:\ProgramData\NVIDIA Corporation\Downloader
```

#### AMD
```
C:\Users\%USERPROFILE%\AppData\Local\AMD\DXCache
```