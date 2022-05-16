The information and examples in this section primarily concerns Project64 v2.4 and later, but it should be adaptable to any emulator with these capabilities.

## Memory Searching
If you want to find a value and don't know where it's at, you'll need to search for it.

First, you'll want to enable the debugger via Options &rarr; Settings &rarr; Advanced &rarr; Enable Debugger. This enables the Debugger menu, which contains the Memory Search, among other things.

Once the debugger is enabled, you can access the memory search via Debugger &rarr; Memory &rarr; Search...

![image of Project64's Memory Search dialog](https://user-images.githubusercontent.com/626035/168662808-bb5e78ce-39e8-41b6-aaff-f131603039b8.png)

This may look confusing, but you only need to focus on the top right portion of the dialog to begin.

Unless you have a good reason to search in decimal, it is recommended to check the "Hex" box. This allows for hex value display, which is normally what you want when hacking.

The text box next to the "Hex" box is the value search. If you already know the value you want, you can place it in here. However, if you don't know the value, leave it blank.

"Scan type" is the next option, containing the following settings on an initial search:
- Exact value &ndash; If you know the value you're searching for, use this option.
- Unknown initial value &ndash; If you *don't* know the value you're searching for, use this option.
- Greater than... &ndash; The value you're looking for is greater than a certain known value.
- Less than... &ndash; The value you're looking for is less than a certain known value.
- JAL to... &ndash; Search for a `jal` command to the specified location.

After a search has started, more options can appear based on the Value type:
- Changed value &ndash; The value has changed since the last search.
- Unchanged value &ndash; The value has not changed since the last search. Useful for getting rid of addresses you don't need.
- Increased value &ndash; The value has increased since the last search.
- Decreased value &ndash; The value has decreased since the last search.

"Value type" can be confusing for non-programmers, so here's a quick explanation of each setting:
- `int8` &ndash; 1 byte
- `int16` &ndash; 2 bytes
- `int32` &ndash; 4 bytes
- `int64` &ndash; 8 bytes
- `float` &ndash; floating point value (4 bytes)
- `double` &ndash; double-precision value (8 bytes)
- `string` &ndash; text

The "Unsigned" checkbox is useful if you know the value has no reason to go into the negatives.

Ignore the Address Range area unless you have a good reason to modify it.

Once you've keyed in your settings, press the Search button to start the search. Results will appear to the left of the settings, though you'll want to find a way to cull the entries once you've begun. The "Unchanged value" setting is good for this.

From there, it's just a matter of honing in on what you want.

## Breakpoints
A breakpoint stops code execution upon certain events. There are three main breakpoint types:
- Read &ndash; Program breaks on reading a memory location.
- Write &ndash; Program breaks on writing a memory location.
- Execute &ndash; Program breaks when a code location is about to run.

(more todo)