# Windows
To set up a development environment on Windows, there are a number of options.

## Virtual PC with Linux
* Download and install [VMWare Player](http://www.vmware.com/products/player/)
* Download one of the pre-build Linux VMWare appliances (i.e. Ubuntu Desktop) from the [VMWare Virtual Appliances Marketplace](http://www.vmware.com/appliances/).
* Boot the appliance in the VMWare Player
* Follow the [[Linux]] steps inside the Virtual PC.

## Windows Subsystem for Linux / WSL2
Though it's not yet possible to natively run Linux GUI apps under Windows (though it's announced for the end of 2020), you can run a command-line Ubuntu via Windows Subsystem for Linux (WSL2) that boots in seconds vs. a traditional Virtual Machine. 

If WSL2 isn't installed there are many tutorials online, basically it entails adding the feature to Windows (Control Panel / Programs / Programs and Features / Turn Windows features on or off / Enable Windows subsystem for Linux), and next installing Ubuntu from the Windows Store (additionally you may also want to install the enhanced Windows Terminal from the Windows Store too)

Once WSL2 is setup, open your new Ubuntu terminal and follow the [[Linux]] steps.

Don't forget to [[Install-GeographicLib--(v6.1-and-later)]]

Also install MinGW: 
```
sudo apt install mingw-w64
```

Build for PC, from the root of the LK8000 project with:
```
make TARGET=PC
```
Note: if you want a shorter build time, add a -j16 (or whatever number of threads you want to assign to it) to the make command. 

You have setup the environment to build for other targets too, though [[Android]] requires further steps. 


## Cygwin_X86
Cygwin creates a *NIX-like environment on Windows.

* Download and set up [Cygwin](http://www.cygwin.com/) with at least the following packages and there dependencies:
    * make
    * mingw64-i686-gcc-g++
    * zip
    * gdb (version 9.2-1)
    * wget

* install GeographicLib from source using script available in source:
 ```shell
./Scripts/install-mingw-w64-depends.sh
 ```

* `make TARGET=PC distrib` should result in an 'PC-install.zip'.


## MinGW (deprecated)
* Install [MinGW](http://www.mingw.org/), make sure to install the C++ compiler and the MinGW Developer toolkit.
* Start a MinGW shell.
* Download the LK8000 sources.
* Edit the LK8000 Makefile as follows:

```
ifeq ($(CONFIG_PC),y)
#TCPATH		:=i386-mingw32-
TCPATH	:=
```

and:

```
ifeq ($(CONFIG_PC),y)
#LDLIBS		:= -lmingw32 -lcomctl32 -lkernel32 -luser32 -lgdi32 -ladvapi32 -lwinmm -lmsimg32 -lstdc++
LDLIBS := -Wl,-Bstatic -lstdc++  -lmingw32 -lcomctl32 -lkernel32 -luser32 -lgdi32 -ladvapi32 -lwinmm -lmsimg32
```

This last change may not required anymore. If you still need to do this change, and if you're using LiveTracker then also add `-lwsock32`.

* Build LK8000-PC.exe with:

```
make TARGET=PC
```

**Notes:** 

* With this setup, it's only possible to compile the PC version of LK8000.
* The resulting executable is slightly larger (~10%) than the released version.

