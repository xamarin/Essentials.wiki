Here are some common questions about the Preferences API:

## Is it possible to leverage data binding with preference?

When you developing with Xamarin.Forms you may want to use [data binding](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/data-bindings-to-mvvm) with a preference. For example you may have a switch that is bound to a boolean:

```xml
<Switch IsToggled="{Binding IsActive, Mode=TwoWay}"/>
```

In your ViewModel you could write a property that uses the Preferences API to get, set, and raise a property notification:

```csharp
const string ActiveKey = "is_active_key";

public bool IsActive
{
    get => Preferences.Get(ActiveKey , false);
    set
    {
        if (IsActive == value)
            return;

         Preferences.Set(ActiveKey , value);
         OnPropertyChanged(nameof(IsActive));
    }
}
```