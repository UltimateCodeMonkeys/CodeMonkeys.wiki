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