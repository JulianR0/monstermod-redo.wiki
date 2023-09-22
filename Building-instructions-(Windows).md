## Prerequisites

- This guide assumes you know how to use Visual Studio.

## Select a compiler

To compile MonsterMod on Windows, you'll need Visual Studio. The **MINIMUM** version that can open the solution file is **Visual Studio 2010**. You can use your preferred version, including newer installs such as Visual Studio 2019. VS2022 should work as well, but it hasn't been tested.

Visual Studio 2008 and older (you can go all the way back to Visual C++ 6.0) can also be used to compile a working binary if you need to use an older program, but these old versions cannot open the repository's solution file. Only use these versions if you are willing to recreate the solution file from scratch.

Download and install Visual Studio if you haven't already, then come back here. You need the C++ development tools.

## Building

Clone the repository.

We will compile the latest stable version. If you want to take an early look at the newest development work, clone the `tier5` branch.

In Visual Studio, open the solution file `monster_mm.sln` located in the `src/dlls` folder.

Set the active configuration to `Release`, then `Build` the project.

Build the project.

*The compilation process might throw a few warnings, they can be safely ignored.*

The compiled binary will be located in the `Release` folder into the src/dlls folder. That is: `src/dlls/Release`. Your compiled binary is there with the name `monster_mm.dll`

## Clean & Rebuild

If you are making changes to the code, you can just compile again with no issues. But in rare occasions, not all changes will take effect. If this happens to you, run a `Clean` operation first, then do the build process.