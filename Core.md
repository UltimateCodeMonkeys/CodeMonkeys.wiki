# CodeMonkeys.Core

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.Core.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.Core/)

The `CodeMonkeys.Core` package mostly contains interfaces and helper classes which are used by the other framework packages.

## Activator
Instead of the `System.Activator` class we are using an lambda expression based Activator class for instantiating objects on runtime. The Activator is used by the `CodeMonkeys.Navigation.*` and the `CodeMonkeys.DependencyInjection` package.

**Sample:**
```csharp
// strongly typed return value
Activator.CreateInstance<MyType>(
    "arg1", 
    "arg2");

// object (untyped) return value
Activator.CreateInstance(
    typeof(MyType), 
    "arg1", 
    "arg2");
```

**Important:** 
* Always pass the correct constructor parameters - count, order, type!
* The activator is able to create a instance with a public or an internal constructor only!

## Guards

### Argument

### Property

## TaskHelper
The `TaskHelper` is internally used to call the async `InitializeAsync` method of types which implement the `IViewModel` interface. It offers different overloads to work with it.
