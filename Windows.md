# Windows
To setup a development environment on Windows there are a number of options.

## Virtual PC with Linux
* Download and install [VMWare Player](http://www.vmware.com/products/player/)
* Download one of the pre-build Linux VMWare appliances (i.e. Ubuntu Desktop) from the [VMWare Virtual Appliances Marketplace](http://www.vmware.com/appliances/).
* Boot the appliance in the VMWare Player
* Follow the [[Linux]] steps inside the Virtual PC.

## Cygwin
Cygwin creates a *NIX like environment on Windows.

* Download and setup [cygwin](http://www.cygwin.com/) with at least the following modules:
    * binutils
    * includes
    * gcc bootstrap
    * newlib
    * dll preliminary, not thread-capable
    * CE libraries
    * gcc, g++ complete build
    * dll complete
    * additional libraries (threads support, C++ DLLs)
    * gdb
    * the debugging stub

* download the CeGcc cross compiler for PocketPC version 0.55 tarball using [http://cegcc.svn.sourceforge.net/viewvc/cegcc/tags/cegcc-0.55/?view=tar](http://cegcc.svn.sourceforge.net/viewvc/cegcc/tags/cegcc-0.55/?view=tar)
* start a cygwin shell and go to the folder where the tarball has been downloaded
* extract tarball with `tar -zxvf cegcc-cegcc-0.55.tar.gz`
* issue next commands: 
```
cd cegcc-0.55/src
mkdir build
cd build
 ../scripts/build-mingw32ce.sh
```
* wait...
* wait some more...
* the build script should eventually complete successfully and build the cross compiler in `/opt/mingw32ce/`
* exit the cygwin shell
* Add `/opt/mingw32ce/bin` to your PATH setting by editing `C:\cygwin\etc\profile`
* start cygwin shell again (`printenv PATH` should show modified PATH)
* Modify the LK8000 Makefile to link statically against libstdc++ like so:
```
LDLIBS := -Wl,-Bstatic -lstdc++  -Wl,-Bdynamic -lcommctrl
```
* make TARGET=PNA should result in an LK8000-PNA.exe

## MinGW
* Install [MinGW](http://www.mingw.org/), make sure to install the C++ compiler and the MinGW Developer toolkit
* Start a MinGW shell
* Download the LK8000 sources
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

* Build LK8000-PC.exe with:

```
make TARGET=PC
```

**Notes:** 

* With this setup it's only possible to compile the PC version of LK8000.
* The resulting executable is slightly larger (~10%) then the released version.

