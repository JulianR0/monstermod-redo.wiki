## Prerequisites

- This guide assumes you know how to use Visual Studio.

## Select a compiler

To compile MonsterMod on Windows, you'll need Visual Studio 2010 or newer. You can use your preferred version, including newer installs such as Visual Studio 2019. VS2022 should work as well, but it hasn't been tested.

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

## Alternate compilation method

**Advanced users only. This assumes you know your way around a terminal.**

Downloading and/or opening a whole IDE just for a compilation is overkill for machines that don't have many resources or are old/slow. Luckily, it is possible to manually compile the solution using the Build Tools and the command prompt of Visual Studio.

You can download and install a minimal Visual Studio that only contains the necessary tools for compilation, this is known as the Visual Studio Build Tools. Get this. Remember that you need the C++ development tools. If you already have downloaded/installed the full IDE, skip this step.

Open the Visual Studio Command Prompt and navigate to the folder containing the solution file, that is `src/dlls`.

Type in the following command:

`msbuild monster_mm.sln /t:Build /p:Configuration=Release;PlatformToolset=vXXX`

Replace XXX with the toolset of your version of Visual Studio. For example, if you are compiling under VS2017, the toolset is `v141`. Here is a list to help you:

- Visual Studio 2010 = `v100`
- Visual Studio 2012 = `v110`
- Visual Studio 2013 = `v120`
- Visual Studio 2015 = `v140`
- Visual Studio 2017 = `v141`
- Visual Studio 2019 = `v142`
- Visual Studio 2022 = `v143`

If no errors occur, the compiled binary will be in the same folder as stated in the previous "Building" section.