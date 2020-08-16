# CodeMonkeys.DependencyInjection.Ninject

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.DependencyInjection.Ninject.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.DependencyInjection.Ninject/)

The `CodeMonkeys.DependencyInjection.Ninject` package is our framework abstraction for the widely known [DryIoc](https://github.com/dadhi/DryIoc) container.

## How to work with it?

Using the abstraction is easy. You just need to call the factory method `CreateInstance` to get a container instance. Like this:

```csharp
// Will return a instance which uses DryIoc internally
var container = DryFactory.CreateInstance();

// Will return a instance which uses DryIoc internally and writes log messages with the given logger
var logger = LogServiceFactory.Instance.Create(nameof(Program));
var container2 = DryFactory.CreateInstance(logger );
```

Important: 
