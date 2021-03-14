As the name suggests, the ViewModelFactory is used to create ViewModel instances.  
For this purpose it provides a number of registration methods, which are presented on this page.  
Internally, the factory uses the `IDependencyContainer` interface to register types, create instances and resolve dependencies.  
That's why an instance of this type must be passed to the `ViewModelFactory` via the `Configure` method before it can be used:
```
IDependencyContainer container;
ILogService log;

// providing an ILogService instance is optional
ViewModelFactory.Configure(
    container,
    log);
```