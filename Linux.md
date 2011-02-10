# Linux
This page describes the steps to setup a development environment on Ubuntu for LK8000. For other linux distributions these steps are similar.
## Cross compiler
LK8000 needs a cross compiler called arm-mingw32ce in order to compile the PNA version of LK8000.

### Using pre-compiled binary distribution
* go to [[http://cegcc.sourceforge.net/]] and download the older version (0.55) of cegcc (mandriva-cegcc-mingw32ce-0.55.tar.gz)
* extract the tarball to the root of your disk, the package installs in the /opt/mingw32ce folder
* add /opt/mingwce32/bin to your PATH setting
* download this patched [shlobj.h](http://dingetje.homeip.net/downloads/shlobj.h) and overwrite the existing file in /opt/mingw32ce/arm-mingw32ce/include
* test the installation by running the makeall script for LK8000, this should result in a PNA binary

### Building mingw32ce from sources
Since you may have problems running pre-compiled binary because of incompatible library dependencies, it can be necessary to compile mingw32ce yourself.

* checkout cegcc to some directory on the disk  
`svn checkout https://cegcc.svn.sourceforge.net/svnroot/cegcc/tags/cegcc-0.55 cegcc-0.55`  
Version 0.55 is currently used by most developers, but also trunk@1449 works fine (although it generates 2 times larger executable)
* make build directory  
`mkdir  build`
* build mingw32ce (it will be installed into /opt/mingw32ce-0.55)  
`../src/scripts/build-mingw32ce.sh --prefix=/opt/mingw32ce-0.55`
* add /opt/mingw32ce-0.55/bin to your PATH setting

#### Correcting shlobj.h
In shlobj.h is incorrect declaration of SHGetSpecialFolderPath(). Replace `/opt/mingw32ce-0.55/arm-mingw32ce/include/shlobj.h` with patched [shlobj.h](http://dingetje.homeip.net/downloads/shlobj.h).

## Building LK8000



