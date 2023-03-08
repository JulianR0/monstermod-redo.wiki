## Prerequisites

- This guide asumes you know your way around a terminal.

- This guide asumes you know how to setup and use Virtual Machines.
  - The instructions provided in this page are for VirtualBox but any virtualization software will work provided you know how to move the compiled binary from the VM back into your local PC.

## Installing Lubuntu 13.10

*This example uses Lubuntu 13.10 due to it's low hardware requirements, making it less stressful on your PC. But you are free to use any other distro of your choice, so long that **you are sure** that contains g++4.8 in their repositories.*

The official page of Ubuntu does not contain an archive of old releases for the Lubuntu flavour, so we will use a mirror.

[Download a 13.10 ISO from here.](https://phillw.net/isos/lubuntu/saucy/) It's recommended that you use the `i386` architecture.

Proceed to install the distro to your VM.

## Fetching from archived repositories

Before we are able to get the dependencies, we need to update the system's packages. However, since this version of Lubuntu is EOL (End of Life), updating via normal means will not work.

Ubuntu has an archive of all repositories used in older releases. We just need to use them. To access the archived repositories, open a terminal, and edit the following file with nano:

`sudo nano /etc/apt/sources.list`

The only thing you need to do there is to replace all links with `http://old-releases.ubuntu.com/ubuntu/`. Here is how it should look like:

```
deb http://old-releases.ubuntu.com/ubuntu/ saucy main restricted
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy main restricted

deb http://old-releases.ubuntu.com/ubuntu/ saucy-updates main restricted
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy-updates main restricted

deb http://old-releases.ubuntu.com/ubuntu/ saucy universe
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy universe
deb http://old-releases.ubuntu.com/ubuntu/ saucy-updates main universe
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy-updates main universe

deb http://old-releases.ubuntu.com/ubuntu/ saucy multiverse
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy multiverse
deb http://old-releases.ubuntu.com/ubuntu/ saucy-updates main multiverse
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy-updates main multiverse

deb http://old-releases.ubuntu.com/ubuntu/ saucy-backports main restricted universe multiverse
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy-backports main restricted universe multiverse

deb http://old-releases.ubuntu.com/ubuntu/ saucy-security main restricted
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy-security main restricted
deb http://old-releases.ubuntu.com/ubuntu/ saucy-security universe
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy-security universe
deb http://old-releases.ubuntu.com/ubuntu/ saucy-security multiverse
deb-src http://old-releases.ubuntu.com/ubuntu/ saucy-security multiverse
```

We can now update the system.
```
sudo apt-get update
sudo apt-get upgrade
```

## Dependencies

Now that the system is ready to use `apt-get`, we can now get the packages needed for building:

`sudo apt-get install git make g++`

Because we are using the i386 architecture, we don't install `g++-multilib`. But if you installed a 64-bit version of Lubuntu 13.10, then you should install `g++-multilib` as well.

## Cloning and Compiling

From here we do the same steps for cloning and compilation such like if it were done on any modern machine:

```
git clone https://github.com/JulianR0/monstermod-redo.git
cd monstermod-redo
git checkout tier4
cd src/dlls
make
```

Once again, use the tier4 branch.

Assuming no errors, the compiled binary will be in the src/dlls folder under the name of `monster_mm_i386.so`.

## Copying the file from the VM to local PC.

We did all of this under a virtual machine, now we need to find a way to copy our compiled binary back into our local PC in order to use it.

### Guest Additions

Install the VirtualBox Guest Additions. If packages/dependencies are missing, add them first then run the installer again.

Create a shared folder to anywhere you want to copy the compiled binary to. Make it automount and permanent, reboot the machine.

Now all you do is to copy the built plugin into the shared folder. Yay! MonsterMod is ready to be used.

#### error mounting: access denied

Add yourself to the `vboxsf` group:

`sudo usermod -G vboxsf -a [USERNAME]`

Replace [USERNAME] with your user then reboot the machine.

If for some reason fails, go manual: mount and copy as `root`.

### Alternate Method

If you cannot install Guest Additions, or you cannot make the shared folder work, there is a workaround.

Turn off the machine and create a new, very small, 4MB disk. Attach it to the VM and turn it ON.

Format the 4MB disk as FAT, then copy the compiled binary there.

On your local PC, extract the disk contents using 7-Zip. Yes, you can extract `.vdi` files with it.

Windows? Easy enough with the 7-Zip File Manager.

Linux? In a terminal, `cd` to where the disk is located then: `7z e ./DISKNAME.vdi -o./DESTINATION`. Replace DISKNAME with the name of the created disk, and DESTINATION with the folder name where you'll like to put the extracted file. **Create the folder if it doesn't exist!**

It's... messy... but at least it does the job: You now have the compiled binary and can start using it.