Here is some information about using the Chronos cameras in PIVlab. I have tested the Chronos 1.4, but not the 2.1. The Chronos 2.1 should work too.
# Chronos limitations
Unfortunately, there are some limitations of the Chronos, and it is also pretty hard to get support from the manufacturers.
* Firmware 0.5.1 seems most stable and doesn't skip frames in the middle of a recording
* Click "Setup" in PIVlab Image acquisition panel and enter the IP address of the chronos like this: 192.168.254.100
* The resolutions entered here must be accepted by the camera. Not every resolution is accepted by the Chronos. e.g. 1280x1024 is ok, and 1280x720 is ok.
* Data transfer from Chronos RAM to SD card or SMB shared drive is slow.
* Tiff raw is the recommended file format although it is slow to save. 
* H264 is much faster, but gives worse results.
* Stripes in image? Cover lens. Go to "Util" -> "Factory" -> "Black calibrate all resolutions" on the Chronos touchscreen
* Still stripes? Set camera to desired resolution, then goto main screen -> "Black cal" on the Chronos touchscreen
# General tips
* I am using a VONETS VAP11s mini router connected to the Chronos. Then I can connect to the WiFi network of the Vonets and access the Chronos wirelessly.
* Use PIVlab to toggle between live image preview or PIV capture mode.
* In many cases, I am not enabling the "save" checkbox in the "Capture PIV images" panel in PIVlab. As soon as you click "Start" in the "Capture PIV images" panel, the chronos will capture images synced to the laser and will save them to the RAM ringbuffer. You can stop the recording by pressing "Abort" in PIVlab.
* You might then use the Chronos Webinterface to save data to SD or SSD of the camera. This webinterface seems pretty handy to review, select and save the desired frames.
* You can of ourse also use the touchscreen of the camera to review, select and save the desired frames.
