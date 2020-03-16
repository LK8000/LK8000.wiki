
Download source
``` console
cd ~/tmp
wget http://freefr.dl.sourceforge.net/project/geographiclib/distrib/GeographicLib-1.50.1.tar.gz
tar xzf GeographicLib-1.50.1.tar.gz 
```
install for linux toolchain
``` console
cd ~/tmp
mkdir GeographicLib-build-lx
cd GeographicLib-build-lx
../GeographicLib-1.50.1/configure
sudo make install
```
Finally, you must update the library index, with  ldconfig . You are done.
install for PC toolchain 
``` console
cd ~/tmp
mkdir GeographicLib-build-pc
cd GeographicLib-build-pc
../GeographicLib-1.50.1/configure --host=i686-w64-mingw32 --prefix=/usr/i686-w64-mingw32
sudo make install
``` 
On Android GeographicLib is automatically downloaded and compiled by CMake