Here are frequently asked questions about Preferences:

## Is it possible to save DateTime values?
Since each platform does not handle this natively there is no direct API in Preferences to do get and set DateTime. However, you can simply save the `Ticks` of the DateTime (recommended to use the Universal Time) as a long:

```
public DateTime SavedDateTime
{
    get => new DateTime(Preferences.Get(LastFavoriteTimeKey, DateTime.UtcNow.Ticks, DateTimeKind.Utc)); 
    set => Preferences.Set(LastFavoriteTimeKey, value.ToUniversalTime().Ticks); 
}
```