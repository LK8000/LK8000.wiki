# Windows
To setup a development environment on Windows there are a number of options.

## Virtual PC with Linux
* Download and install [VMWare Player](http://www.vmware.com/products/player/)
* Download one of the pre-build Linux VMWare appliances (i.e. Ubuntu Desktop) from the [VMWare Virtual Appliances Marketplace](http://www.vmware.com/appliances/).
* Boot the appliance in the VMWare Player
* Follow the [[Linux]] steps inside the Virtual PC.

## Cygwin
Cygwin creates a *NIX like environment on Windows.
TBW
 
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

