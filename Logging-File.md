# CodeMonkeys.Logging.File

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.Logging.File.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.Logging.File/)

The `CodeMonkeys.Logging.File` package contains the implementation to write log messages to a local file.

## Options
|Name|Type|Description|Default value|
|---|---|---|---|
|FileNamePrefix|string|||
|Extension|string|||
|MaxFileSize|int?|||
|MaxFilesToRetain|int?|||
|Directory|string|||

### How to set a option property
```csharp
FileLogService.Options.Extension = "log";
```