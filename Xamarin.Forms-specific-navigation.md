# Platform specific registrations 
ˋˋˋcsharp 
var registration = new RegistrationInfo<MainViewModel, MainViewAndroid>()
{
    Platform = DevicePlatforms.Android
};
  
ˋˋˋcsharp 
navigationService.Register<MainViewModel, MainViewAndroid()
    .OnPlatform(DevicePlatforms.Android);
ˋˋˋ

* Registering ViewModel to specific views for phone, tablet, desktop  
`navigationService.Register<MainViewModel, MainViewPhone, MainViewTablet>();`  
`navigationService.Register<MainViewModel, MainViewPhone, MainViewTablet, 
MainViewDesktop>()`  