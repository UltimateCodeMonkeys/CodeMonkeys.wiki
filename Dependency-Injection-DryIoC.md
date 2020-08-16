# CodeMonkeys.DependencyInjection.DryIoC

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.DependencyInjection.DryIoC.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.DependencyInjection.DryIoC/)

The `CodeMonkeys.DependencyInjection.DryIoC` package is our framework abstraction for the widely known [DryIoc](https://github.com/dadhi/DryIoc) dependency injection container.

## How to work with it?

Using the abstraction is easy. You just need to call the factory method `CreateInstance` to get a container instance. Like this:

```csharp
using CodeMonkeys.DependencyInjection.DryIoC;

// Will return a instance which uses DryIoc internally
var container = DryFactory.CreateInstance();

// Will return a instance which uses DryIoc internally and writes log messages with the given logger
var logger = LogServiceFactory.Instance.Create(nameof(Program));
var container2 = DryFactory.CreateInstance(logger );
```

**Important:** 
By default, we disable the use of `System.Reflection.Emit` because on iOS it will not work. The linker is striping the entire namespace when building.

You can control this behavior with the optional parameter `allowReflectionEmit`:
```
CreateInstance(
    bool allowReflectionEmit = false)

CreateInstance(
    ILogService logService, 
    bool allowReflectionEmit = false)
```
