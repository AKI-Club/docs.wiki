# The Basics
If you have never hacked a video game before, this is where you'll want to start.

## Tools
You'll want to have the following items on hand for hacking any game:
- the game itself (for N64 games, the Z64 ROM format is preferred)
- an emulator ***with debugging capabilities***
- calculator that can do hex math
- a hex editor
- ROM format conversion tool (optional; only needed for the N64 games in case your copy of the game is not in Z64 format)

### Emulators
Some emulators are more focused on playing the games, versus debugging or developing them. In order to hack games, you will want a **debugging** emulator. While it is possible to hack games using an emulator without debugging tools, it requires external programs and is beyond the scope of this wiki.

External scripting support is preferable, but not required.

#### Recommended N64 Debugging Emulators
In the old days, Nemu was the only usable emulator with debugging features. Luckily, those days are over.
- [Project64](https://github.com/project64/project64) (has JavaScript support; see [docs](http://shygoo.net/pj64d/apidoc.php))
- [BizHawk](https://github.com/TASEmulators/BizHawk) (has Lua support; see [docs](https://tasvideos.org/Bizhawk/LuaFunctions))
- [MAME](https://mamedev.org/) (has Lua support; requires N64 system ROM files)
- [CEN64](https://github.com/n64dev/cen64) (requires N64 system ROM files)

While Mupen64Plus can be used, the core needs to be built with `DEBUGGER`, and the front-end you use needs to support the debugger in some way (for the console front-end, this is via the `--console` argument).

This wiki will assume the use of Project64, but the concepts should be adaptable to other emulators.

#### Recommended PlayStation 1 Debugging Emulators
- [PCSX-redux](https://github.com/grumpycoders/pcsx-redux) (Lua support; see [docs](https://pcsx-redux.consoledev.net/))

## Hexadecimal
Humans use a base 10 counting system, often referred to as "decimal". Computers don't use base 10 by default, they use base 2, a.k.a. "binary". Of course, if we were forced to write/edit everything in binary, it would take forever to get anything done. For a large amount of computers, the smallest "regular" data type consists of 8 bits, or 1 byte. Each group of 4 bits makes a "single" hex character, with values ranging from `0` to `F`. That is to say, counting goes from `0`-`9` first, then `0xA` to `0xF`, followed by `0x10` (decimal 16).

## Pointers
Pointers are variables that point to locations in memory. These locations can be used as-is, or have offsets added to them to reach a specific point.

(todo: more stuff for this doc)
