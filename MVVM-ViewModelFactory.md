As the name suggests, the ViewModelFactory is used to create ViewModel instances.  
For this purpose it provides a number of registration methods, which are presented on this page.  
Internally, the factory uses the `IDependencyContainer` interface to register types, create instances and resolve dependencies.  
That's why an instance of this type must be passed to the `ViewModelFactory` via the `Configure` method before it can be used:
```csharp
IDependencyContainer container;
ILogService log;

// providing an ILogService instance is optional
ViewModelFactory.Configure(
    container,
    log);
```
  
# Registering
There are two methods to register ViewModel types in the factory:
1. `Register<TInterface, TImplementation>`  
    Use this method if you have an interface for your ViewModel type and want to resolve it later using the interface.  
    `TInterface` must implement `CodeMonkeys.MVVM.IViewModel`, `TImplementation` must implement `TInterface`
  
2. `Register<TImplementation> where TImplementation : class, IViewModel`  
    With this method you can just register a ViewModel type without having to create interfaces.  
    `TImplementation` must implement `CodeMonkeys.MVVM.IViewModel`
  
```csharp
ViewModelFactory.Register<IMainViewModel, MainViewModel>();
ViewModelFactory.Register<LoginViewModel>();
ViewModelFactory.Register<UserProfileViewModel>();
```
