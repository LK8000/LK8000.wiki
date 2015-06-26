Using internal gps nmea generator for testing

First, update lkmenu with the one in the master branch.
In the first version of lkmenu, we were using WINE com ports for the socat redirection.
In Linux version, all is native and some changes are required.

lkmenu is creating /lk/ptycom1 /lk/ptycom2 /lk/ptycom3 and /lk/ptycom4 through socat.  
  
`# cd /home/user/gpsfeed`  
`# rm COM*`  
`# ln -s /lk/ptycom1 COM1`  
  
and for COM2 3 4..

From LK port configuration use devices called lkcom1 lkcom2 etc 
Use " egps " (gpsfeed) to send data to COM2 in order to have LK receive it on lkcom1 .









