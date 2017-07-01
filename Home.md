##Welcome to the sailfish-bacon-images wiki

### Installation
Latest version see https://github.com/wdehoog/sailfish-bacon-images/releases

The sailfish-bacon image needs to be installed together with a Cyanogenmod image. To fully support camera and video this needs to be cm-12.1-YOG7D-sf-20170218-bacon.zip. See wiki page [Custom CM12.1 image](https://github.com/wdehoog/sailfish-bacon-images/wiki/Custom-CM-12.1-image).

A great place for finding tips and howtos oncluding installation: https://sailfish-for-opo.tchncs.de/. 

### Sensors
For sensors (GPS, Rotation, etc.) to work you will need to replace the file sensors.qcom on your phone.
See [this post](https://forums.oneplus.net/threads/sailfish-os-for-oneplus-one.279537/page-111#post-15246653) from yacuken where he offers a download for a fixed sensors_fw.  
Since flashing the zip might not work with MultiROM you can:  
`devel-su mv sensors.qcom /system/bin/sensors.qcom`  
`devel-su chmod 755 /system/bin/sensors.qcom`  
and reboot


### Gestures
The following gestures should work:
* Circle to open the camera
* Double Tap to wake
* V to toggle the flashlight
* <,> and || for Previous, Next and Pause (not tested yet)

To enable or disable them write a value to the corresponding file in /proc.  
For example to disable: `echo 0 > /proc/touchpanel/double_tap_enable`  
Enable by sending: 1.