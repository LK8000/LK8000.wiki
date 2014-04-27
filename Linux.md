# Linux
This page describes the steps to setup a development environment on Ubuntu for LK8000. For other Linux distributions these steps are similar.

## Cross compiler
LK8000 needs a cross compiler called arm-mingw32ce in order to compile the PNA and Pocket PC versions of LK8000.

### Using pre-compiled binary distribution
1. Go to [[http://cegcc.sourceforge.net/]] and download the older version (0.55) of cegcc (mandriva-cegcc-mingw32ce-0.55.tar.gz).
1. Extract the tarball to the root of your disk, the package installs in the /opt/mingw32ce folder.
1. Add /opt/mingwce32/bin to your PATH setting.
1. Download this patched [shlobj.h](https://gist.github.com/820689) and overwrite the existing file in /opt/mingw32ce/arm-mingw32ce/include.
1. Test the installation by running the makeall script for LK8000, this should result in a PNA binary.

### Building mingw32ce from sources
Since you may have problems running pre-compiled binary because of incompatible library dependencies, it can be necessary to compile mingw32ce yourself.

1. Checkout cegcc to some directory on the disk  
`svn checkout https://svn.code.sf.net/p/cegcc/code/tags/cegcc-0.55 cegcc-0.55`
  
Version 0.55 is currently used by most developers, but also trunk@1449 works fine (although it generates 2 times larger executable)
1. Make build directory  
`mkdir  build`
1. Build mingw32ce (it will be installed into /opt/mingw32ce-0.55)  
`../src/scripts/build-mingw32ce.sh --prefix=/opt/mingw32ce-0.55`
1. Add /opt/mingw32ce-0.55/bin to your PATH setting.

#### Correcting shlobj.h
In shlobj.h is incorrect declaration of SHGetSpecialFolderPath(). Replace `/opt/mingw32ce-0.55/arm-mingw32ce/include/shlobj.h` with patched [shlobj.h](https://gist.github.com/820689).

## MinGW compiler
In order to compile the PC version of LK8000 the mingw32 (Minimalist GNU for Windows) package needs to be installed.
This package is usually available as an add-on package for most modern Linux distributions, but of course it's also possible to build from sources.

On the latest Debian 64 bit install the package gcc-mingw32:  `sudo apt-get install gcc-mingw32`

Otherwise if gcc-mingw32 is not available install: mingw32: `apt-get install mingw32`
But in this second case it is required to make the following changes in the Makefile of LK8000:
```basemake
ifeq ($(CONFIG_PC),y)
TCPATH :=i586-mingw32msvc-
```

But, if you prefer to don't modify the makefile, in order to keep it equal to the one in the repository, it is possible to make links to your MinGW compiler tools with the following commands:
```
cd /usr/bin
sudo ln -s -T i586-mingw32msvc-gcc i686-w64-mingw32-gcc
sudo ln -s -T i586-mingw32msvc-ar i686-w64-mingw32-ar
sudo ln -s -T i586-mingw32msvc-g++ i686-w64-mingw32-g++
sudo ln -s -T i586-mingw32msvc-size i686-w64-mingw32-size
sudo ln -s -T i586-mingw32msvc-strip i686-w64-mingw32-strip
sudo ln -s -T i586-mingw32msvc-windres i686-w64-mingw32-windres

```

## Compiling
From the root folder of LK8000 project to build the PC version of the exe file:
```
make TARGET=PC
```

Otherwise to build the PNA version:
```
make TARGET=PNA
```

### Other necessary tools
In order to compile it is necessary to install also xsltproc: `sudo apt-get install xsltproc`

### Speed-up compile process
It is possible to build in parallel the objects using the option J (jobs) of make:
```
make -j 4 TARGET=PC
```
Where 4 is the number of cores/processors present on your machine.