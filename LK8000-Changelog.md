### LK8000 5.3 changelog

**All Plataforms**
- Save Runtime parameters on exit (LK8000 Setup > System Setup > 22 System > Save Runtime)
- Removed Font edit setup page
- "Credits" (Info 2/3 > Credits)
- Portrait mode: Infopages 2.x, 3.x and 4.x with two lines per element
- Fixed 604.plr and SZD 50 polars
- AutoZoom : use Optimized point when Task is PG Optimized Task
- Add FLARM buttons for TRACKING option
- Add RMZ airspace zone Radio Mandatory Zone
- Fixed $PTAS1 NMEA sentences parsing : baro alt can be negative on low and with high atmospheric pressure
- New icon, resized for better layout on all screen resolutions
- Screen orientation, save OS orientation on startup and restore it on shutdown
- Update battery info only at 0.5Hz
- Fixed Airspace AG token to be ignored
- Permanent LONGSNAIL, no more in options
- New Font size options for Map Overlays, Waypoints, Info pages and bottom bar (System Setup > 12 Fonts)

- added new switchable optimizer mode "start on leg" (Display 2/3 -> Optimizer Mode or Analysis page)
- added radio control suppport driver for KRT2 (Config1/3 -> Radio)
- added generic radio control driver PVCOM (NMEA splitter via arduino in progress)
- improved FAI sectors (open second sector in 25/45% threshold transition)

**Linux**
- Full Screen Option
- Fixed Linux TTY port initialize
- Linux Kernel Version in RUNTIME.log

**Kobo**
- Notification alarms for GoFly Instruments V4
- Use DejaVu font instead of Vera
- Removed Sound file from KoboRoot.tgz
- Removed Battery test in Sim & Testbench mode

**WinCE/Windows Mobile 2002/2003**

**PC**
- Fix RxThread Hang in Win32 platform