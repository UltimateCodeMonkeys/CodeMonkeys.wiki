# CodeMonkeys.Dialogs

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.Dialogs.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.Dialogs/)

The `CodeMonkeys.Dialogs` package contains the interfaces and abstractions for the platform specific `CodeMonkeys.Dialogs.*` packages.

## Options
Every log service implementation has a static `Options` property with which you can control the behavior of it. Please refer to the corresponding wiki page to see the log service specific options.

The `DialogOptions` class has the following properties:
|Name|Type|Description|Default value|
|---|---|---|---|
|DefaultCloseLabel|string|All log messages below this level are ignored.|"OK"|
|DefaultConfirmLabel|string|The timestamp format used for the log messages.|"OK"|
|DefaultDeclineLabel|string|All log messages below this level are ignored.|"Cancel"|

### How to set a option property