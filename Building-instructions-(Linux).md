## Prerequisites

- This guide asumes you know your way around a terminal.

- You must have access to `sudo`, or access to the `root` account. This is only needed to install the dependencies.

- You must have access to the root folder of your HLDS install.
  - If you do not have access to this folder, you are forced to compile under g++ 4.8. The compiled binaries in the [Releases](https://github.com/JulianR0/monstermod-redo/releases) section are built under this version to help you avoid this headache, but if you must compile it yourself: See [No access to HLDS root folder?](#no-access-to-hlds-root-folder).

## Dependencies

To compile a local copy of MonsterMod, we must first install all tools and dependencies needed for this process.

The method to do this differs from distro to distro:

### Ubuntu/Debian

`sudo apt install git make g++ g++-multilib`

### Fedora/CentOS/RHEL

`sudo dnf install git make gcc-c++ glibc-devel.i686 libgcc.i686 libstdc++-devel.i686`

### openSUSE

`sudo zypper install git make gcc-c++ gcc-c++-32bit`

### Arch Linux

`sudo pacman -S git make gcc lib32-gcc-libs`

## Cloning and Compiling

Once we got all packages installed, we can proceed to clone the repository and to compile it ourselves. To do this:

```
git clone https://github.com/JulianR0/monstermod-redo.git
cd monstermod-redo
cd src/dlls
make
```

This will clone and compile the latest stable version. If you want to take an early look at the newest development work, do `git checkout tier5` **after** `cd monstermod-redo` then proceed to compile as normal.

Assuming no errors, the compiled binary will be in the src/dlls folder under the name of `monster_mm_i386.so`.

## fatal error: bits/c++config.h: No such file or directory

On a Fedora/CentOS/RHEL-based distro, this error may appear even if all dependencies are installed (Happens in a LiveCD of Fedora 36, for example). To fix this, run the following commands:

```
cd /usr/include/c++/XX
sudo mkdir x86_64-redhat-linux
cd x86_64-redhat-linux
sudo ln -s ../i686-redhat-linux 32
```

Replace XX with your **major** version of g++. Use `g++ --version` to check yours. For example: `12.2.1`. Major version is 12, so the folder should be called "12". Older g++ packages might include the minor version in the folder name. If unsure, simply go to `/usr/include/c++` then do `ls` to check how the folder is named, go there.

Compilation should now go smoothly, but if it doesn't, please file an issue.

## CXXABI_X.X.X or GLIBCXX_X.X.X not found

HLDS comes with it's own `libstdc++` library, which is quite outdated. Basically, any compilation done on a g++ version that is greater than 4.8 will not work on the outdated library, and the plugin will fail to load, citing the error above.

The easiest way to fix this is to get rid of this old library and use the one provided by the distro. Simply rename (or delete) the `libstdc++.so.6` file located in the root folder of your HLDS install, and you're good to go.

## No access to HLDS root folder?

If you can't access the install folder of your HLDS server, that is, the folder where the `hlds_linux` executable is, then you'll have to compile MonsterMod under a VERY OLD g++ version, and that version is **4.8**.

It is highly unlikely that such old version is available in your package manager. So you'll have to snatch an older linux distribution containing it, and do the compilation there. Easier said than done in certain scenarios, so a separate page dedicated to this process is available here: [Building for GCC 4.8](https://github.com/JulianR0/monstermod-redo/wiki/Building-for-GCC-4.8)

## Clean & Rebuild

If you are making changes to the code, you can just compile again with no issues. But in rare occassions, not all changes will take effect. If this happens to you, just run `make clean` then `make` again, and it should be good.