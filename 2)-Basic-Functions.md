The bulk of settings helper is simply a wrapper for RimWorld's `Listing_Standard`. Here we will describe those wrapper methods and give example of how to use them.


## Listing_Standard.AddLabeledCheckbox
- Label
- bool Value (by ref)

```cs
class SeasonalWeatherMod : Mod
{
    ...

    public override void DoSettingsWindowContents(Rect inRect)
    {
        Listing_Standard listing_Standard = new Listing_Standard();
        listing_Standard.Begin(inRect);
        listing_Standard.AddLabeledCheckbox("EnableEarthquakesLabel".Translate() + ": ", ref settings.enableEarthquakes);
        listing_Standard.AddLabeledCheckbox("EnableWildfiresLabel".Translate() + ": ", ref settings.enableWildfires);
        listing_Standard.End();
        settings.Write();
    }
}
```
Example from: [SeasonalWeather's ModSettings](https://github.com/AaronCRobinson/SeasonalWeather/blob/master/Source/SeasonalWeather/ModSettings.cs)


For the full details on this please refer to: [SettingsHelper.cs](https://github.com/AaronCRobinson/SettingsHelper/blob/master/Source/SettingsHelper/SettingsHelper.cs)

