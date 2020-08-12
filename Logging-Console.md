# CodeMonkeys.Logging.Console

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.Logging.Console.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.Logging.Console/)

The `CodeMonkeys.Logging.Console` package contains the implementation to write log messages to the system console.

## Options

|Name|Type|Description|Default value|
|---|---|---|---|
|ColorizeOutput|bool|Flag which indicates if the console output should be colorized depending on the log level.|true|

Sample:
```csharp
ConsoleLogService.Options.ColorizeOutput = false;
```
