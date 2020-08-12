# CodeMonkeys.Logging

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.Logging.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.Logging/)

The `CodeMonkeys.Logging` package provides a variety of different logging features and components. It is heavily inspired by the ASP.Core logging mechanisms.  
  
**For advanced use cases it is recommend to use a dedicated 3rd party logging framework.**

* [Getting started](#getting-started)
  * [Setup the factory](#setup-the-factory)
  * [Create a log service](#create-a-log-service)
  * [Use it](#use-it)
* [Configuration](#configuration)
* [Log levels](#log-levels)

## Getting started

### Setup the factory

### Create a log service

### Use it

## Configuration

## Log levels

### Trace
Trace level is used for information that's valuable only to a developer debugging an issue. Because these messages may contain sensitive application data we recommend to to __disable this level in production.__

Example:  
``` 
SecretApi: { Name: "example", key: "exampleKey" }
```

### Debug
Debug level is used for information that has short-term usefulness during development and debugging. We recommend to __disable this level in production__ due to high volume of logs.

Example:
```csharp
LogService.Debug($"ENTER {method}");
...
LogService.Debug($"LEAVE {method}");
```

### Info
Info level is used for tracking the general flow of the application.

Example:
```csharp
LogService.Info($"Read configuration file at path: {path}");
```

### Warning
The warning level is used for abnormal or unexpected events in the application flow. This can include errors or other conditions that don't cause the application to stop, but which may need to be investigated. Handled exceptions are a common place to use this level.

Example:
```csharp
LogService.Warning($"FileNotFoundException for file example.txt");
```

### Error
The error level is used for errors and exceptions that cannot be handled. These messages indicate a failure in the current activity, not an application-wide failure.

### Critical
This level is used for failures that require immediate attention.

<br>

## Getting started

### Creating a `LogService` instance
A instance of the `LogService` can be created through the static LogServiceFactory.

Example:
```csharp
var service = LogServiceFactory.Create<ExampleClass, ConsoleProvider>()

service.Debug("Hello CodeMonkeys!");
```