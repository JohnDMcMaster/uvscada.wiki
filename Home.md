Version 0.1 screenshot:

![screenshot](https://lh6.googleusercontent.com/_MJhykioAWqo/TXXIPXMbDyI/AAAAAAAAAYQ/L3Fx46rknkg/s144/UVNet_temperature_monitor__0.1.png")

Its crude, but maybe its that simple app you need.  What you'll need:
* root access
* smartctl
* Python
* PyQt4

Run python main.py and hopefully it will run.  Maybe curses would have been better, but I've been trying to learn more Qt.

If I can't parse the info out of smartctl, you'll get N/A.  While many hard drives can read this data no problem, some had to seek arond.  Maybe I can specify fewer parameters to query.  Additionally, hddtemp seems to be able to query temp for some devices (ex: the SSD in my laptop) that smartctl can't.  I don't know why, I didn't look into it.  I got lazy and didn't add support since my desktop, the computer I wanted this for, wasn't effected.