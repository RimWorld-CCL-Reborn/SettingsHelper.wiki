This utility helps when you have `enum` types in settings.

## Listing_Standard.AddLabeledSlider<T>
- Label
- enum Value (by ref)

```cs
        ...

        public override void DoSettingsWindowContents(Rect inRect)
        {
            Listing_Standard listing = new Listing_Standard();
            listing.Begin(inRect);
            listing.AddLabeledSlider<FirewatcherChieftainness>("FireWatcher Chieftainness", ref settings.chieftainness);
            listing.End();
            settings.Write();
        }
```
Example from: [NoFirewatcher's ModSettings](https://github.com/AaronCRobinson/NoFirewatcher/blob/master/Source/NoFirewatcher/ModSettings.cs)


