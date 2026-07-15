# plutosdr-m2k-drivers-Windows on ARM

Original Project pages: https://github.com/analogdevicesinc/scopy

Original Driver Source: https://github.com/analogdevicesinc/scopy/tree/main/ci/windows/drivers

Supported Hardware
* ADALM-PLUTO
* ADALM-2000
* Generic IIO/Serial Console device using VID_0456&PID_B671

Release History
* v0.1
  * Started porting the driver for Windows on ARM. Added ARM64-related sections to the INF files, and removed the syntax for copying co-installer files (WdfCoInstaller01011.dll, WinUSBCoInstaller2.dll) and performing registry registration for pluto-dfu.inf and pluto-usbd.inf. Vibe coding is included and driver re-signing and testing are required.

The .cat files does not changed yet, So it should re-sign using Inf2Cat tool and need to test on windows safety mode. Normally Windows does not allow install unsigned driver, therefore we also need test sign file during driver test.
