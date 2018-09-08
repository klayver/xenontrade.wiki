If you think you found a bug or want to suggest something for a future release, please [submit an issue](https://github.com/klayveR/xenontrade/issues).

# Planned for next release
- ✅ Clean up parts of the design and design css/html
  - ✅ Make text a little easier to read
  - ✅ Overhaul settings menu ([Preview](https://i.imgur.com/KqAG5hd.png))
- ✅ Remove the trend button and show trend by default in a non-intrusive way ([Preview](https://i.imgur.com/uxzy38l.png))
- ✅ Limit the height of the window and add a scroll bar ([Preview](https://i.imgur.com/LVpvsTh.png), _maximum height is exaggerated_)
- Show an indicator if correct variant could not be retrieved from poe.ninja
- Add link on an entry that leads to the search on poe.trade and other trade sites
- ✅ Get rid of the focus-window.exe dependency
- ✅ Add a close all button
- ✅ Ability to click on the timeout of an entry to stop the auto close countdown
- ✅ Rework item variant detection to make detecting items like Atziri's Splendour easier
- ✅ Fix a bug that crashes the window listener which stops the auto-minimize feature and keeps the window minimized
- ✅ Force the app to keep its position after a resize
- ✅ Detect Vaal gems correctly
- ✅ Settings functionality
  - ✅ Disable/enable options for most of the settings
  - ✅ Auto close threshold: Don't auto close an entry when the item is worth more than x Chaos Orbs
  - ✅ Set window height limit

# Known bugs
- After switching to Path of Exile, the app steals focus from Path of Exile for a short time
- When a gem variant could not be found, it gets data for a completely different variant instead of defaulting to level 20

### Linux only
- On at least one window manager the application moves when it should only be resized downwards

### Windows only
- When the app has no entries, the height of the window is somehow set incorrectly, which causes some empty unused space below the menu bar
  - Update: Unfortunately a [limitation by Windows](https://github.com/electron/electron/issues/7539), therefore unfixable 