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
When you want to navigate from one ViewModel to another, there are different approaches on how to achieve this goal.  
The first and obvious one is that you just use the NavigationService's methods:  
`public virtual async Task ShowAsync<TDestinationViewModel>()`  
`public virtual async Task ShowAsync<TDestinationViewModel, TModel>(TModel model)`  
  
In addition, you can also use the `ViewModelBase` from the `CodeMonkeys.MVVM.ViewModels.Navigation` namespace which provide methods to show another ViewModel or close the current one.
Of course they are just using the NavigationService aswell, but in my opinion it's just a little bit more convinient.

Example using the NavigationService:
```csharp
public class LoginViewModel
{
    private readonly IViewModelNavigationService _navigationService;
    private readonly ILoginService _loginService;

    public string UserName { get; set; }
    public string Password { get; set; }

    public ICommand LoginCommand => new AsyncCommand(LoginAsync);

    public LoginViewModel(
        IViewModelNavigationService navigationService,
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
            await _navigationService.ShowAsync<IMainViewModel>(
                loginResult.User);
        }

        // some error handling        
    }
}
```
  
  
Example using the `CodeMonkeys.MVVM.ViewModels.Navigation` ViewModelBase:
```csharp
public class LoginViewModel :
    CodeMonkeys.MVVM.ViewModels.Navigation.ViewModelBase
{
    private readonly ILoginService _loginService;

    public string UserName { get; set; }
    public string Password { get; set; }

    public ICommand LoginCommand => new AsyncCommand(LoginAsync);

    public LoginViewModel(ILoginService loginService)
    {
        _loginService = loginService;
    }
    
    private async Task LoginAsync()
    {
        if (_loginService.TryLoginAsync(
            UserName,
            Password,
            out LoginResult loginResult)
        {
            await ShowAsync<IMainViewModel>(
                loginResult.User);
        }

        // some error handling        
    }
}
```