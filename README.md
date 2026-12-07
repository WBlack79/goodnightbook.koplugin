# SimpleUI KOReader Closing Book Message Patch

Replace the plain **"Closing book…"** notice in KOReader with themed messages
that rotate in order every time you close a book. Twelve book-series themes
are included:

> *Mischief Managed.* · *Camp Half-Blood Lights Out.* · *Leaping Back to Foxfire Tomorrow.*

> **Requires the [SimpleUI plugin](https://github.com/doctorhetfield-cmd/simpleui.koplugin).**
> This patch only works with the notice that SimpleUI draws. It was built and
> tested against SimpleUI and will not change KOReader's stock behavior on
> its own.

## Themes

Each release includes one file per theme.

| # | Series | File |
|---|--------|------|
| 1 | Harry Potter | `2-closing-messages-harry-potter.lua` |
| 2 | Percy Jackson & the Olympians | `2-closing-messages-percy-jackson.lua` |
| 3 | Diary of a Wimpy Kid | `2-closing-messages-wimpy-kid.lua` |
| 4 | Warriors | `2-closing-messages-warriors.lua` |
| 5 | The Baby-Sitters Club | `2-closing-messages-baby-sitters-club.lua` |
| 6 | A Series of Unfortunate Events | `2-closing-messages-unfortunate-events.lua` |
| 7 | Redwall | `2-closing-messages-redwall.lua` |
| 8 | The Mysterious Benedict Society | `2-closing-messages-benedict-society.lua` |
| 9 | The Penderwicks | `2-closing-messages-penderwicks.lua` |
| 10 | The Last Kids on Earth | `2-closing-messages-last-kids.lua` |
| 11 | Keeper of the Lost Cities | `2-closing-messages-keeper.lua` |
| 12 | Artemis Fowl | `2-closing-messages-artemis-fowl.lua` |
| 13 | Lord of the Rings Trilogy | `2-closing-messages-lord-of-the-rings.lua` |
| 14 | A Game of Thrones series | `2-closing-messages-game-of-thrones.lua` |
| 15 | Discworld Series | `2-closing-messages-discworld.lua` |
| 16 | Dungeon Crawler Carl series | `2-closing-messages-dungeon-crawler-carl.lua` |
| 17 | The Hitchhiker's Guide to the Galaxy series | `2-closing-messages-hitchhikers-guide.lua` |

**Only one theme file can be installed at a time.** To use more than one
series, see [Combining themes](#combining-themes).

## Requirements

- The latest version of KOReader
- The **SimpleUI** plugin, v3.1.1 or later, installed and enabled
- In SimpleUI's Home Screen settings, **Closing Book Notice** turned on
  (set to *Always*, or *Gesture only* if you close books with a gesture)
- SimpleUI's option to show the book cover when closing turned **off**,
  since the cover replaces the notice

Tested on: a Kindle Paperwhite with the latest KOReader and SimpleUI v3.1.1.

## Installation

1. Download the theme you want from the **Releases** page.
2. Connect your e-reader and open the KOReader folder.
3. Create a folder named `patches` inside `koreader/` if it doesn't exist.
4. Copy **one** theme file into `koreader/patches/`.
5. Restart KOReader.
6. Open a book and close it. You should see a message from your theme.

## Switching themes

Delete the current theme file from `koreader/patches/`, copy in a different
one, and restart KOReader.

## Combining themes

Only one patch file can run at a time, because two files wrapping the same
notice would conflict. To get messages from several series, merge their
message lists into a single new file:

1. Open one theme file in a plain text editor (Notepad, Notepad++, VS Code,
   TextEdit in plain-text mode). Don't use Word or other word processors.
   This will be your base file.
2. Find the message list near the top of the file. It looks like this:

   ```lua
   local MESSAGES = {
       "Mischief Managed.",
       "Until the Next Term at Hogwarts.",
   }
   ```

3. Open a second theme file and copy the message lines inside its
   `MESSAGES` list. Copy only the lines between `local MESSAGES = {` and the
   closing `}`.
4. Paste them into the base file's list, just above its closing `}`. Each
   message must be in double quotes and end with a comma:

   ```lua
   local MESSAGES = {
       -- Harry Potter
       "Mischief Managed.",
       "Until the Next Term at Hogwarts.",
       -- Percy Jackson
       "Camp Half-Blood Lights Out.",
       "Seaweed Brain Is Logging Off.",
   }
   ```

   Lines starting with `--` are comments and are ignored, so you can use
   them to label each section.
5. Repeat steps 3 and 4 for every other theme you want to include.
6. Use **Save As** and name the new file `2-closing-messages-custom.lua`
   (any name works as long as it starts with `2-` and ends in `.lua`).
   - In Windows Notepad, set "Save as type" to *All files* so it doesn't
     add `.txt`.
   - If you can't see file extensions in Windows, turn on
     *View → Show → File name extensions* in File Explorer to check.
7. In `koreader/patches/`, **remove every other `closing-messages` file** and
   keep only your combined file.
8. Restart KOReader.

Messages play in the order they appear in the list. To mix series instead of
playing one after another, interleave the lines when you paste them.

If a message contains a double quote, write it as `\"`. Apostrophes are fine.

### About the saved position

The patch remembers which message is next, so the sequence continues across
restarts. This position is shared by all theme files, so right after you
switch themes or combine files, the first message you see may not be the
first one in the list. That's harmless. To restart from the top, close
KOReader and delete the `rotating_close_msg_idx` line from
`koreader/settings.reader.lua`.

## Settings

Open your theme file in a text editor. Near the top is:

```lua
local EXTRA_SECONDS = 1
```

`EXTRA_SECONDS` is how many seconds the message stays on screen after
SimpleUI would normally dismiss it. **The default is 1 second.** Raise it
for a longer display, or set it to `0` to keep SimpleUI's own timing.

To change the wording, edit the `MESSAGES` list. Keep each message inside
quotes and end each line with a comma.

## How it works

- SimpleUI shows the notice through `UI.Notify.sticky`. The patch waits for
  SimpleUI to load, then swaps the text of the "Closing book…" notice and
  leaves SimpleUI's own timing alone.
- Just before SimpleUI dismisses the notice, a matching toast is shown so the
  message lingers briefly over the Home Screen without flickering.
- No SimpleUI files are edited, so updating or removing the plugin never
  leaves anything behind. Delete the patch file and restart to go back to
  "Closing book…".

## Troubleshooting

**I still see "Closing book…"**
- Check that the file is in `koreader/patches/` and ends in `.lua`
  (not `.lua.txt`).
- Check that SimpleUI's Closing Book Notice is on and the cover-on-close
  option is off.
- Make sure only one `closing-messages` file is in the `patches` folder.
- Restart KOReader after copying the file.

**KOReader acts strangely after I combined themes**
A missing comma or quote in the `MESSAGES` list is the usual cause. Check that
every line is `"Like this.",` and that the list ends with `}`.

**The message disappears too quickly**
Raise `EXTRA_SECONDS`. Tapping the screen dismisses the toast early.

**The message blinks**
A faint e-ink refresh as the notice hands off is normal. If you see a
blank frame, please open an issue.

## Compatibility

This patch hooks internal SimpleUI functions (`Notify.sticky` and
`Notify.close`). A SimpleUI update that renames them could stop it working.
Please open an issue with your SimpleUI version if that happens.

## Disclaimer

Fan-made and unofficial. This project is not affiliated with or endorsed by
the authors, publishers, or rights holders of any series listed above. All
series names belong to their respective owners. The messages are original
text written for this project.

## Credits

Written by Walter Black, working with [Claude](https://claude.ai).

## License

[AGPL-3.0](LICENSE), the same license as KOReader.
