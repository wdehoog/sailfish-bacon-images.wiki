##Welcome to the sailfish-bacon-images wiki

### Installation
Latest version see https://github.com/wdehoog/sailfish-bacon-images/releases

The sailfish-bacon image needs to be installed together with a Cyanogenmod image. To fully support camera and video this needs to be cm-12.1-YOG7D-sf-20170218-bacon.zip. See wiki page [Custom CM12.1 image](https://github.com/wdehoog/sailfish-bacon-images/wiki/Custom-CM-12.1-image).

A great place for finding tips and howtos including installation: https://sailfish-for-opo.tchncs.de/. 

If you want see [boot-logo](https://github.com/wdehoog/sailfish-bacon-images/tree/master/boot-logo) for how to replace your boot logo.

### Gestures
The following gestures should work:
* Circle to open the camera
* Double Tap to wake
* V to toggle the flashlight
* <,> and || for Previous, Next and Pause (not tested yet)

To enable or disable them write a value to the corresponding file in /proc.  
For example to disable: `echo 0 > /proc/touchpanel/double_tap_enable`  
Enable by sending: 1.