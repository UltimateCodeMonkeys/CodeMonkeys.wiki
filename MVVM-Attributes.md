# DependsOn
This attributes indicates that a certain property should raise a `PropertyChanged` event when some other property did raise this event.
Common scenarios are read-only calculated values like the age of a person.
In the following example, a `PropertyChanged` event for `Age` will always occur when `DateOfBirth` has changed.
```csharp
public DateTime DateOfBirth
{
    get => GetValue<DateTime>();
    set => SetValue(value);
}

[DependsOn(nameof(DateOfBirth))]
public int Age =>
    DateTime.Now.Year - DateOfBirth.Year;
```
  
  
# SupressNotifyPropertyChanged
If you want to use the convinient methods `GetValue<T>` and `SetValue<T>` for properties, but for some reason there should be no `PropertyChanged` event, this attribute will come to the rescue.
It is possible to tag certain properties or whole classes, you can even supress the event for a whole class but allow it for some properties.
The following examples will demonstrate each scenario.
```csharp
// Supress PropertyChanged for a single property
public class SomeModel
{
    public string Name
    {
        get => GetValue<string>();
        set => SetValue(value);
    }

    [SupressNotifyPropertyChanged]
    public string Supressed
    {
        get => GetValue<string>();
        set => SetValue(value);
    }
}

// Supress PropertyChanged for whole class
[SupressNotifyPropertyChanged]
public class SupressedClass
{
    // no property will raise a PropertyChanged event
}

// Supress PropertyChanged for whole class but exclude one special property
[SupressNotifyPropertyChanged]
public class SupressedClass
{
    // this won't raise PropertyChanged
    public int SupressedId
    {
        get => GetValue<int>();
        set => SetValue(value);
    }

    // this won't raise PropertyChanged
    public string SupressedName
    {
        get => GetValue<string>();
        set => SetValue(value);
    }

    // this will raise PropertyChanged
    [SupressNotifyPropertyChanged(Supress=false)]
    public string SpecialProperty
    {
        get => GetValue<string>();
        set => SetValue(value);
    }
}
```
  
  
# IsRelevantForCommand
# DontAffectIsDirty
