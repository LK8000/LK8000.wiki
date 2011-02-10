# Linux
This page describes the steps to setup a development environment on Ubuntu for LK8000. For other linux distributions these steps are similar.
## Cross compiler
LK8000 needs a cross compiler called arm-mingw32ce in order to compile the PNA version of LK8000.

* go to [[http://cegcc.sourceforge.net/]] and download the older version (0.55) of cegcc (mandriva-cegcc-mingw32ce-0.55.tar.gz)
* extract the tarball to the root of your disk, the package installs in the /opt/mingw32ce folder
* add /opt/mingwce32/bin to your PATH setting
* download this patched [shlobj.h](http://dingetje.homeip.net/downloads/shlobj.h) and overwrite the existing file in /opt/mingw32ce/arm-mingw32ce/include
* test the installation by running the makeall script for LK8000, this should result in a PNA binary



