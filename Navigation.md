# Intro


# Setup

Enable logging  
`ViewModelNavigationService.SetupLogging(myLogServiceInstance)`
  
DI container necessary to resolve ViewModel instances  

  
# Registration

You can either use the `NavigationRegistration` class or register ViewModels and Views using generic methods from the `ViewModelNavigationServiceExtensions`
  
  
## Using the `NavigationRegistration` class
  
```csharp
public class NavigationRegistration :
    INavigationRegistration
{
    public virtual Type ViewModelInterfaceType { get; internal set; }
    public virtual Type ViewType { get; internal set; }

    public bool PreCreateInstance { get; set; } = true;

    public DevicePlatforms Platform { get; set; } = DevicePlatforms.All;
}
```
  
First, you create your `NavigationRegistration` instance containing the values you want to register, e.g.:
```csharp
var registration = new NavigationRegistration
{
    ViewModelInterfaceType = typeof(IMainViewModel),
    ViewType = typeof(MainView),
    Platform = DevicePlatforms.Android | DevicePlatforms.iOS
};
```
Afterwards, you just pass this instance into the navigation service, calling  
`public void Register(INavigationRegistration registrationInfo)`:
```csharp
navigationService.Register(registration);
```

You can also use the generic registration method.
This method just provides basic registration logic (all platforms, always pre-create views), but you can use the extension methods afterwards.  
```csharp
public INavigationRegistration Register<TViewModel, TView>()  
    where TViewModel : IViewModel  
    where TView : class
```

```csharp
navigationService.Register<IMainViewModel, MainView>();
```

E.g. only for Android:
```csharp
navigationService.Register<IMainViewModel, MainView>()
    .OnPlatform(DevicePlatforms.Android);
```
  
  
## Using the extension methods

The extension methods provide registration functionality in fluent style:

* Registering ViewModel to View  
`navigationService.Register<IMainViewModel, MainView>(preCreateInstance: false);`
* Registering ViewModel to specific views for phone, tablet, desktop  
`navigationService.Register<IMainViewModel, MainViewPhone, MainViewTablet>();`  
`navigationService.Register<IMainViewModel, MainViewPhone, MainViewTablet, MainViewDesktop>()`  
* Making a registration platform specific
`navigationService.Register<IMainViewModel, MainView>().OnPlatform(DevicePlatforms.Android);`  
* Enabling or disabling view pre-creation
`navigationService.Register<IMainViewModel, MainView>().OnPlatform(DevicePlatforms.Android);`  
* Setting the main page  
`navigationService.SetRoot<IMainViewModel>(mainViewModelInstance);`  

Some fluent example:
```csharp
navigationService.Register<IMainViewModel, MainView>()
    .OnPlatform(DevicePlatforms.Android)
    .OnPlatform(DevicePlatforms.iOS)
    .Prebuild();
```  

# Navigating

