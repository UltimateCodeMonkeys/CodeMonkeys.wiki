# CodeMonkeys.Logging.Console

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.Logging.Console.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.Logging.Console/)

The `CodeMonkeys.Logging.Console` package contains the implementation to write log messages to the system console.

## Options

|Name|Type|Description|Default value|
|---|---|---|---|
|ColorizeOutput|bool|Flag which indicates if the console output should be colorized depending on the log level.|true|

### How to set a option property
```csharp
ConsoleLogService.Options.ColorizeOutput = false;
```

### Default look:
![CodeMonkeys.Logging.Console.DefaultLook](https://user-images.githubusercontent.com/6391022/90037785-e1e7ff80-dcc4-11ea-927d-b817a58af071.png)
