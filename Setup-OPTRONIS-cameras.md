The following OPTRONIS cameras are supported:
* [Cyclone-25-150-M](https://optronis.com/produkte/cyclone-25-150/)
* [Cyclone-1HS-3500-M](https://optronis.com/produkte/cyclone-1hs-3500/)
* [Cyclone-2-2000-M](https://optronis.com/produkte/cyclone-2-2000/)

They need to be connected via a PCIe frame grabber to a PC [(Euresys Coaxlink Quad CXP-12)](https://www.euresys.com/de/Products/Frame-Grabbers/Coaxlink-series/Coaxlink-Quad-CXP-12). The PC must have a PCIe 3.0 (Gen 3) x8 slot.

The cameras require the [image acquisition toolbox from Mathworks](https://de.mathworks.com/products/image-acquisition.html). This is included in many Matlab licenses from universities.

Furthermore, you need to install the EGRABBER FOR COAXLINK from Euresys. Get the latest release from their website (at the time of writing, the latest release is egrabber-win10-x86_64-23.08.0.17.exe):

[https://www.euresys.com/de/Support/Download-area?Series=e1bb72b9-60d9-4d17-aa17-daef9c856322&lang=de-DE](https://www.euresys.com/de/Support/Download-area?Series=e1bb72b9-60d9-4d17-aa17-daef9c856322&lang=de-DE)

Then, you need to install the [Image Acquisition Toolbox Support Package for GenICam Interface](https://de.mathworks.com/matlabcentral/fileexchange/45180-image-acquisition-toolbox-support-package-for-genicam-interface?s_tid=srchtitle).

The OPTRONIS cameras need to be configured to default to external trigger. The framegrabber firmware needs to be "1-camera". **If you bought your camera and framegrabber from OPTOLUTION, then this is already done.**

Connect the camera to the framegrabber using the four coaxial cables. 

When this is finished, start PIVlab with the camera plugged in, select the suitable configuration ("PIVlab LD-PS + OPTRONIS). The exact camera model will be detected automatically.
Then just start your PIV analyses!