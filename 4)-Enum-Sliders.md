This utility helps when you have `enum` types in settings.

## Listing_Standard.AddLabeledSlider<T>
- Label
- enum Value (by ref)

```
        public override void DoSettingsWindowContents(Rect inRect)
        {
            Listing_Standard listing = new Listing_Standard();
            listing.Begin(inRect);
            listing.AddLabeledSlider<FirewatcherChieftainness>("FireWatcher Chieftainness", ref settings.chieftainness);
            listing.End();
            settings.Write();
        }
```