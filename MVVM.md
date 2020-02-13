# Overview
In this package you will find the default MVVM implementations like `PropertyChanged` and some "convenience implementations" to make your life a little easier.

# `BindingBase`
The [`BindingBase`](https://github.com/UltimateCodeMonkeys/CodeMonkeysMVVM/blob/develop/src/MVVM/PropertyChanged/BindingBase/BindingBase.cs) is our default `INotifyPropertyChanged` implementation.

* implementation of `INofityPropertyChanged`
* convenient methods `GetValue` and `SetValue` to easily declare a property and use `INotifyPropertyChanged`
* `INotifyPropertyChanged` for nested classes
* `INotifyPropertyChanged` for dependent properties (e.g. update message for `Age` property when `DateOfBirth` has changed)
* controlling the `INotifyPropertyChanged` events via attributes (see below)
* automatically updating `ICommand.CanExecute` if there is any `ICommand` in the class

## How to create a property
```csharp
public class Model
{
    // simple property with PropertyChanged support
    public string Name
    {
        get => GetValue<string>();
        set => SetValue(value);
    }

    // add custom PropertyChanged handler
    public DateTime DateOfBirth
    {
        get => GetValue<DateTime>();
        set => SetValue(value, OnDateOfBirthChanged);
    }
    private void OnDateOfBirthChanged (object sender, PropertyChangedEventArgs eventArgs) { ... }

    // add custom PropertyChanged handler
    // and custom PropertyChanging handler
    public Guid Id
    {
        get => GetValue<Guid>();
        set => SetValue(value, OnIdChanged, OnIdChanging);
    }
    private void OnIdChanged (object sender, PropertyChangedEventArgs eventArgs) { ... }
    private void OnIdChanging (object sender, PropertyChangingEventArgs eventArgs) { ... }

    // add custom PropertyChanged action
    public string Url
    {
        get => GetValue<string>();
        set => SetValue(value, (url) => 
            {
                if (!url.EndsWith('/'))
                    url += "/";
            });
    }
    private void OnDateOfBirthChanged (object sender, PropertyChangedEventArgs eventArgs) { ... }
}
```

* how to set up a property
* custom events and how to use them

# Working with ViewModels
* choosing the right interface
* initialization
* factory
* commands

# Working with the `ModelBase`
* track changes and commit/undo

# Attributes
* overview and examples