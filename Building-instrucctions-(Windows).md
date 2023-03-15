## Prerequisites

- The instrucctions provided here are very barebones, you might need to scramble your way around it. Have patience.
- This guide asumes you know how to use Visual Studio.

## Select a compiler

To compile MonsterMod on Windows, you'll need [Visual Studio](https://visualstudio.microsoft.com/en/vs/older-downloads/). You can use any of the following versions:

- Visual Studio 2010 (untested)
- Visual Studio 2012 (untested)
- Visual Studio 2013
- Visual Studio 2015
- Visual Studio 2017

Older versions of Visual Studio will not be able to open the solution file, and newer versions do not contain the Windows XP toolset, necessary to make MonsterMod work on HLDS. 2012 and older versions cannot be found on the link above: If you choose to use an old version, you are on your own finding it.

Speaking of the toolset, **make sure you install the Windows XP toolset!** You might find it under the name of `Windows XP support for C++`. This is needed during the compilation process.

The `v141_xp` toolset is recommended (Visual Studio 2017), but older toolsets will also work fine, provided they contain the WinXP support.

## Building

Clone the repository, and in Visual Studio, open the solution file `monster_mm.sln` located in the `src/dlls` folder.

Set the active configuration to `Release`.

If using an older Visual Studio version, open the `monster_mm project` properties and select the appropiate toolset for your version (use 2015 compilers if you are using VS2015, etc.). Again, using the Windows XP toolset is mandatory. If a v***_xp toolset is available, use that one. If you do not have it, you must install it before compilation.

Build the project (or just press F6).

*The compilation process might throw a few warnings, they can be safely ignored. The warnings will be dealt with during Tier 5 milestone.*

The compiled binary will be located in the `Release` folder into the src/dlls folder. That is: `src/dlls/Release`. Your compiled binary is there with the name `monster_mm.dll`

## Clean & Rebuild

If you are making changes to the code, you can just compile again with no issues. But in rare occassions, not all changes will take effect. If this happens to you, run a `Clean` operation first, then do the build process.
