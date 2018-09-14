If you think you found a bug or want to suggest something for a future release, please [submit an issue](https://github.com/klayveR/xenontrade/issues).

# Planned
- Show an indicator if correct variant could not be retrieved from poe.ninja
- Add link on an entry that leads to the search on poe.trade and other trade sites
- Add always-on-top as an option in the settings menu
- Seperate thresholds for items/rare items

# Known bugs
- When a gem variant could not be found, it gets data for a completely different variant instead of defaulting to level 20

### Linux only
- On at least one window manager the application moves when it should only be resized downwards
  - _Should be fixed in 0.1.0, awaiting feedback_

### Windows only
- When both `Always focus Path of Exile` and `Automatically minimize` are enabled, the app can sometimes flicker in and out a couple times before finally staying in place on some configurations
- Updating poe.ninja or XenonTrade fail with the error `socket hang up`