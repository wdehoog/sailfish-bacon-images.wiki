##Welcome to the sailfish-bacon-images wiki

Latest version see https://github.com/wdehoog/sailfish-bacon-images/releases

The sailfish-bacon image needs to be installed together with a Cyanogenmod image. This needs to be cm-12.1-20151117-SNAPSHOT-YOG7DAO1K6-bacon. 

A great place for finding tips and howtos oncluding installation: https://sailfish-for-opo.tchncs.de/. 

Also check this Sailfish thread: https://forums.oneplus.net/threads/sailfish-os-for-oneplus-one.279537/ for what and how. 

### Gestures
The following gestures should work:
* Circle to open the camera
* Double Tap to wake
* V to toggle the flashlight
* <,> and || for Previous, Next and Pause (not tested yet)

To enable or disable them write a value to the corresponding file in /proc. For example:
`echo 1 > /proc/touchpanel/double_tap_enable`