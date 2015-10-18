UVNet SCADA (uvscada) is a collection of data acquisition and processing utilities.  Notable projects include:
* cnc_microscope: microscope image acquisition software used to capture many of the high res images on siliconpr0n.org
* gxs700: Dexis/Gendex open source USB dental x-ray sensor driver
* bpm: BP Microsystems open source USB universal device programmer driver
* ezlaze: Electro Scientific Industries (ESI) / New Wave Research (NWR) ezlaze open source RS-232 driver
* Prologix USB-GPIB adapter driver
* CAMAC: misc Computer Automated Measurement And Control (CAMAC) drivers.  In particular GPIB support for the LeCroy 6010 Magic Controller (GPIB to CAMAC bridge)
* HP / Agilent / Keysight E36 series power supply RS-232 and GPIB drivers
* Digital Loggers Incorporated (DLI) Web Power Switch 7 (WPS7) driver
* MYGeiger2 USB Geiger counter driver

Most of these are Python with select portions in C

There are also various snippets of half finished projects.  Some of these are half finished because they eventually made their way into the Linux kernel (ex: MU800).  I'm going to explore some non-kernel frameworks to contribute to instead, maybe gphoto2

To my knowledge, nobody else is using these so I haven't made much of an effort to provide documentation etc.  If you are interested in using some of this, shoot me a line and I'll clean things up