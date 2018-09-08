If you think you found a bug or want to suggest something for a future release, please [submit an issue](https://github.com/klayveR/xenontrade/issues).

# Planned for next release
- Show an indicator if correct variant could not be retrieved from poe.ninja
- Add link on an entry that leads to the search on poe.trade and other trade sites

# Known bugs
- After switching to Path of Exile, the app steals focus from Path of Exile for a short time
- When a gem variant could not be found, it gets data for a completely different variant instead of defaulting to level 20

### Linux only
- On at least one window manager the application moves when it should only be resized downwards
  - _Should be fixed in 0.1.0, awaiting feedback_

### Windows only
- When the app has no entries, the height of the window is set incorrectly, which causes some empty unused space below the menu bar
  - _Unfortunately a [limitation by Windows](https://github.com/electron/electron/issues/7539), therefore unfixable for the current design. I'll think about solutions on how to solve this._
- Some parts of the UI may look slightly misaligned