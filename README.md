# Goodnight Book

A [KOReader](https://koreader.rocks) plugin that replaces the plain **"Closing book…"** notice with rotating goodnight messages themed on your favorite book series.

> *Mischief Managed.* · *Camp Half-Blood Lights Out.* · *Winter Is Coming, Time to Get Under the Covers.* · *Don't Panic, Just Turn Off the Reading Light.*

Pick one series or mix as many as you like, choose how they rotate, and set how long each message stays on screen. Seventeen series are included, with 50 messages each.

> **Requires the [SimpleUI plugin](https://github.com/doctorhetfield-cmd/simpleui.koplugin).**
> Goodnight Book works through the "Closing book…" notice that SimpleUI draws. It does not change KOReader's stock behavior on its own.

## Features

- 17 book-series themes, 850 messages in total
- Choose any combination of series from a checklist in the menu
- Three rotation modes: **Interleaved**, **One Series at a Time**, and **Shuffle**
- Adjustable display time, from SimpleUI's own timing up to 5 seconds
- **Preview Next Message** to test your setup without closing a book
- Built-in **Check For Update**
- Your series, rotation mode, and place in each series are saved between restarts and survive updates
- No SimpleUI files are edited. Disable or remove the plugin and everything goes back to normal

## Series included

| | | |
|---|---|---|
| Artemis Fowl | The Baby-Sitters Club | Diary of a Wimpy Kid |
| Discworld | Dungeon Crawler Carl | A Game of Thrones |
| Harry Potter | The Hitchhiker's Guide to the Galaxy | Keeper of the Lost Cities |
| The Last Kids on Earth | The Lord of the Rings | The Mysterious Benedict Society |
| The Penderwicks | Percy Jackson & the Olympians | Redwall |
| A Series of Unfortunate Events | Warriors | |

## Requirements

- The latest version of KOReader
- The **SimpleUI** plugin ([v3.1.1](https://github.com/doctorhetfield-cmd/simpleui.koplugin) was used for development), installed and enabled
- In SimpleUI's Home Screen settings, **Closing Book Notice** turned on (set to *Always*, or *Gesture only* if you close books with a gesture)
- SimpleUI's option to show the book cover when closing turned **off**, because the cover replaces the notice

## Installation

1. Download `goodnightbook.koplugin.zip` from the [Releases](https://github.com/WBlack79/goodnightbook.koplugin/releases) page and extract it. You get a folder named `goodnightbook.koplugin`.
2. Connect your e-reader and open the `koreader` folder.
3. Copy the **`goodnightbook.koplugin` folder** into `koreader/plugins/`.
4. Restart KOReader.

The folder must sit directly inside `plugins/`. If your extraction tool creates a folder inside a folder, move the inner `goodnightbook.koplugin` up so the path is `koreader/plugins/goodnightbook.koplugin/main.lua`.

If you previously used any standalone "closing messages" patch files from `koreader/patches/`, delete them first. A patch and this plugin would both try to change the same notice.

## Getting started

Goodnight Book is **off by default**. After installing:

1. Open the main menu and go to **Tools → Goodnight Book**.
2. Open **Series** and tick the series you want.
3. Turn on **Enable Goodnight Book**.
4. Close a book. You should see a message from your series.

Not sure it's working? Tap **Preview Next Message** to see what comes next.

## Menu guide

Everything is under **Tools → Goodnight Book**:

| Item | What it does |
|---|---|
| **Enable Goodnight Book** | The on/off switch. Turning it off keeps all your choices and brings back SimpleUI's plain "Closing book…". |
| **Series** | A checklist of every series, with **Select All** and **Select None** at the top. The menu line shows how many are selected. |
| **Rotation** | How messages are chosen when more than one series is ticked. See below. |
| **Display Time** | How long the message stays on screen. See below. |
| **Preview Next Message** | Shows the message that will appear next, without using it up. |
| **SimpleUI: Connected** | A status line. It reads **Not detected** if SimpleUI isn't installed or enabled. Tap it for details. |
| **Check For Update** | Looks for a newer release on GitHub. |
| **About** | Version, GitHub link, and license. |

If you enable the plugin without ticking any series, it does nothing and the normal notice keeps showing.

### Rotation modes

- **Interleaved** (default): one message from each selected series in turn. With Harry Potter, Redwall, and Discworld ticked, you get one from each, then back to Harry Potter, and so on.
- **One Series at a Time**: all 50 messages from one series in order, then the next series, and so on.
- **Shuffle**: random order across every message in your selected series, with no repeats until all of them have been shown.

Each series remembers its own place. Adding or removing a series later doesn't make you lose your spot in the others. Messages within a series always play in order, and a series starts over after its last message.

### Display Time

Choose **0, 1, 2, 3, or 5** seconds. This is how long the message stays on screen after SimpleUI would normally have dismissed it. The default is **1 second**. **0** keeps SimpleUI's own timing. Tapping the screen dismisses the message early.

## Updating

Connect to Wi-Fi and open **Tools → Goodnight Book → Check For Update**. If a newer release is available, you can read the release notes and install it from the same screen, then restart KOReader. Your settings are kept.

You can also update manually by replacing the `goodnightbook.koplugin` folder with the one from a new release.

## Troubleshooting

**Goodnight Book isn't in the Tools menu**
- Check that the path is `koreader/plugins/goodnightbook.koplugin/main.lua`, with no extra folder level.
- Restart KOReader after copying the folder.

**I still see "Closing book…"**
- Make sure **Enable Goodnight Book** is ticked and at least one series is selected. The Series line should not say "none selected".
- Check that SimpleUI's **Closing Book Notice** is on and its show-cover-on-close option is off.
- Look at the **SimpleUI** status line. If it says **Not detected**, install and enable SimpleUI and restart.

**The message disappears too quickly**
Raise **Display Time**. Tapping the screen dismisses the message early.

**The message blinks**
A faint e-ink refresh as the notice hands off is normal. If you see a blank frame, please open an issue.

## How it works

SimpleUI shows the "Closing book…" notice through a function in its core module. Goodnight Book waits for SimpleUI to load, then wraps that function so the text is swapped for the next goodnight message. Just before SimpleUI dismisses the notice, an identical message is shown for the extra display time, so it lingers over the Home Screen without flickering. Each series lives in a small data file in the plugin's `themes/` folder, so adding or fixing messages never touches the code.

## Compatibility

The plugin hooks two internal SimpleUI functions (`Notify.sticky` and `Notify.close`). A SimpleUI update that renames them could stop Goodnight Book from working, and the status line would show **Not detected**. If that happens, please open an issue and include your SimpleUI version.

## Planned

- Custom themes: drop in your own series file

## Disclaimer

Fan-made and unofficial. This project is not affiliated with or endorsed by the authors, publishers, or rights holders of any series listed above. All series names belong to their respective owners. The messages are original text written for this project.

## Credits

Written by Walter Black, working with [Claude](https://claude.ai).

## License

[AGPL-3.0](LICENSE), the same license as KOReader.
