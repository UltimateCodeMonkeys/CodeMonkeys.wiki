# Intro


# Setup

Logging can be enabled calling `ViewModelNavigationService.SetupLogging(myLogServiceInstance)`.
  
An `IDependencyContainer` has to be registered in order to use the NavigationService.
The `IDependencyContainer` is used to create the ViewModel instances.

  
# Registration

You can either pass an `INavigationRegistration` instance or register ViewModels and Views using generic methods from the `ViewModelNavigationServiceExtensions`
  
  
## Using the `INavigationRegistration` class
  
```csharp
public interface INavigationRegistration
{
    Type ViewModelType { get; }
    Type ViewType { get; }

    bool ResolveViewUsingDependencyInjection { get; set; }

    bool PreCreateInstance { get; set; }


    Func<bool> Condition { get; set; }
}
```
  
First, you create your `NavigationRegistration` instance containing the values you want to register, e.g.:
```csharp
var registration = new NavigationRegistration(
    typeof(IMainViewModel),
    typeof(MainView));
```
Afterwards, you just pass this instance into the navigation service, calling  
`public void Register(INavigationRegistration registrationInfo)`:
```csharp
navigationService.Register(registration);
```

You can also use the generic registration method.
This method creates a default INavigationRegistration (don't use DI, don't pre-create, no condition), but you can use the extension methods afterwards.  
```csharp
public INavigationRegistration Register<TViewModel, TView>()  
    where TViewModel : IViewModel  
    where TView : class
```

```csharp
navigationService.Register<IMainViewModel, MainView>();
```
To add a specific condition:
```csharp
navigationService.Register<LocationViewModel, LocationView>()
    .WithCondition(() => service.IsGpsAvailable);
```
  
  
## Using the extension methods

The extension methods provide registration functionality in fluent style:

* Registering ViewModel to View  
`navigationService.Register<MainViewModel, MainView>();`
* Registering ViewModel to specific views for phone, tablet, desktop  
`navigationService.Register<MainViewModel, MainViewPhone, MainViewTablet>();`  
`navigationService.Register<MainViewModel, MainViewPhone, MainViewTablet, MainViewDesktop>()`  
* Making a registration platform specific
`navigationService.Register<MainViewModel, MainView>().OnPlatform(DevicePlatforms.Android);`    

Some fluent example:
```csharp
navigationService.Register<MainViewModel, MainView>()
    .OnPlatform(DevicePlatforms.Android)
    .OnPlatform(DevicePlatforms.iOS)
    .WithCondition(() => true);
```  

# Navigating
When you want to navigate from one ViewModel to another, you just have to resolve the `INavigationService` instance in your ViewModel and call one of the two methods below:  
`public virtual async Task ShowAsync<TDestinationViewModel>()`  
`public virtual async Task ShowAsync<TDestinationViewModel, TModel>(TModel model)`  

Example
```csharp
public class LoginViewModel
{
    private readonly INavigationService _navigationService;
    private readonly ILoginService _loginService;

    public string UserName { get; set; }
    public string Password { get; set; }

    public ICommand LoginCommand => new AsyncCommand(LoginAsync);

    public LoginViewModel(
        INavigationService navigationService,
        ILoginService loginService)
    {
        _navigationService = navigationService;
        _loginService = loginService;
    }
    
    private async Task LoginAsync()
    {
        if (_loginService.TryLoginAsync(
            UserName,
            Password,
            out LoginResult loginResult)
        {
            await _navigationService.ShowAsync<MainViewModel, User>(
                loginResult.User);
        }

        // some error handling        
    }
}
```