

cd ~/tmp
wget http://freefr.dl.sourceforge.net/project/geographiclib/distrib/GeographicLib-1.46.tar.gz
tar xzf GeographicLib-1.46.tar.gz 

install for linux toolchain


cd ~/tmp
mkdir GeographicLib-build-lx
cd GeographicLib-build-lx
../GeographicLib-1.46/configure
make
sudo make install

Finally, you must update the library index, with  ldconfig . You are done.

install for PC toolchain 

cd ~/tmp
mkdir GeographicLib-build-pc
cd GeographicLib-build-pc
../GeographicLib-1.46/configure --host=i686-w64-mingw32 --prefix=/usr/i686-w64-mingw32
make
sudo make install

install for Android toolchain
On Android GeographicLib is automatically downloaded and compiled by CMake