Welcome to the Farmtronics wiki!

## Getting Started

1. Download the mod zip file from the [Releases](https://github.com/JoeStrout/Farmtronics/releases) page (or from [NexusMods](https://www.nexusmods.com/stardewvalley/mods/10634/)), and install it in the [usual way](https://stardewvalleywiki.com/Modding:Player_Guide/Getting_Started#Find_your_game_folder).
2. To use the **Farmtronics Home Computer**:
  - Activate the TV in your house.
  - Select the bottom-most option, *Farmtronics Home Computer*.
  - Type code at the prompt.  See https://miniscript.org for documentation on the language (and in particular, be sure to keep the [Quick Reference](https://miniscript.org/files/MiniScript-QuickRef.pdf) handy).
  - Also be sure to try the `help` command, and read through the various topics there.
  - To break out of a running program, press Control-C.  (Except for the `edit` command; see [[Editor]] for details on that.)
  - Press **Esc** at the prompt, or click the [x] button to exit.
3. To obtain and use a **bot**:
  - On the Home Computer, use the `toDo` command to see the tasks you still need to complete.  Complete them.
  - Check your mail the next day (after completing all tasks).  You should have a letter with a Bot included.  (Once you have read this letter, you can purchase additional bots at Pierre's shop.)
  - Place the bot down in any empty spot on the map.
  - Right-click a bot to access its computer console.
  - Type code at the prompt.  This is the same code as on the Home Computer, but allows for some additional commands, like `bot.position`, `bot.ahead`, `bot.left`, `bot.right`, `bot.forward`, `bot.inventory`, `bot.currentToolIndex` (which can be assigned to), and `bot.useTool`.

## Auto-Start

Both the Home Computer and any bots on your farm (not inside a chest or your inventory) will automatically start at the start of each day.  If you have a script called exactly `startup.ms` in the root directory, this script will automatically run.  You may use this to make your bots get to work on their own.

Note that `startup.ms`, like all other files on the `/usr` disk, is shared among all bots and the Home Computer.  So you will probably want to write your startup script so that it checks if `bot == null`, and bails out (perhaps with [`exit`](https://miniscript.org/wiki/Exit)) in this case.

## Code Examples

* [[Bot Code Examples]]
* [[Farm Code Examples]]
* [[General MiniScript Examples|MiniScript Examples]]

## Getting Help

* [MiniScript Discord server](https://discord.gg/7s6zajx)
* [MiniScript forums](https://forums.miniscript.org/)