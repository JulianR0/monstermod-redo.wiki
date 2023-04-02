## Prerequisites

- This guide assumes you know how to use Visual Studio.

## Select a compiler

To compile MonsterMod on Windows, you'll need Visual Studio. You can use any of the following versions:

- Visual Studio 2010
- Visual Studio 2012
- Visual Studio 2013
- Visual Studio 2015
- Visual Studio 2017

**DO NOT** use Visual Studio 2019 or 2022, as they do not contain the Windows XP toolset, necessary to make MonsterMod work on HLDS.

Visual Studio 2008 and older (you can go all the way back to Visual C++ 6.0) can also be used to compile a working binary, but these old versions cannot open the repository's solution file. Only use these versions if you are willing to recreate the solution file from scratch.

Download links cannot be provided as Microsoft removed the community versions of Visual Studio 2015 and 2017 from their websites. You must acquire it on our own.

As a reminder, **make sure you install the Windows XP toolset!** You might find it under the name of `Windows XP support for C++`. This is needed during the compilation process.

## Building

Clone the repository.

It is **HIGHLY** recommended that you compile from the latest commit of the tier4 branch, as it contains the latest bugfixes and features.

Now, in Visual Studio, open the solution file `monster_mm.sln` located in the `src/dlls` folder.

Set the active configuration to `Release`.

If using Visual Studio 2015 or older, open the `monster_mm project` properties and select the appropriate `Platform Toolset` for all configurations. (use 2015 compilers if you are using VS2015, etc.) **Usage of the Windows XP toolset is mandatory.**

**Quick Reference**

VS Version|Toolset
----------|-------
2017      |v141_xp or v140_xp
2015      |v130_xp
2013      |v120_xp
2012      |v110_xp
2010      |v100 or v90

Build the project.

*The compilation process might throw a few warnings, they can be safely ignored.*

The compiled binary will be located in the `Release` folder into the src/dlls folder. That is: `src/dlls/Release`. Your compiled binary is there with the name `monster_mm.dll`

## Clean & Rebuild

If you are making changes to the code, you can just compile again with no issues. But in rare occasions, not all changes will take effect. If this happens to you, run a `Clean` operation first, then do the build process.
