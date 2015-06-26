Using internal gps nmea generator for testing

First, update lkmenu with the one in the master branch.
In the first version of lkmenu, we were using WINE com ports for the socat redirection.
In Linux version, all is native and some changes are required.

lkmenu is creating /lk/ptycom1 /lk/ptycom2 /lk/ptycom3 and /lk/ptycom4 through socat.
LK will access these pseudo devices through /dev .
You need to create a symbolic link (existing even if no real object is existing) for each pseudo device.
# cd /dev
# ln -s /lk/ptycom1 lkcom1 
and also for 2 3 and 4.
From LK port configuration use devices called lkcom1 lkcom2 etc 
Use " egps " to send data to /dev/lkcom2 in order to have LK receive it on /dev/lkcom1 .








