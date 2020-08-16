# CodeMonkeys.DependencyInjection.Ninject

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.DependencyInjection.Ninject.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.DependencyInjection.Ninject/)

The `CodeMonkeys.DependencyInjection.Ninject` package is our framework abstraction for the widely known [Ninject](https://github.com/ninject/Ninject) dependency injection container.

## How to work with it?

Using the abstraction is easy. You just need to call the factory method `CreateInstance` to get a container instance. Like this:

```csharp
using CodeMonkeys.DependencyInjection.Ninject;

// Will return a instance which uses DryIoc internally
var container = NinjectFactory.CreateInstance();

// Will return a instance which uses DryIoc internally and writes log messages with the given logger
var logger = LogServiceFactory.Instance.Create(nameof(Program));
var container2 = NinjectFactory.CreateInstance(logger );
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
