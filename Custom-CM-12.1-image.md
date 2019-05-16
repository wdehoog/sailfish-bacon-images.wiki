**These SailfishOS builds need to be flashed on top of a specific CM12.1 zip. This CM12.1 zip can be found [here](https://github.com/wdehoog/sailfish-bacon-images/releases/download/2.0.5.6-b6/cm-12.1-YOG7D-sf-20170218-bacon.zip)**

The custom CyanogenMod image is build using branch `stable/cm-12.1-YOG7D`. To keep camera video recording working [this commit](https://github.com/CyanogenMod/android_frameworks_av/commit/b55e3c85b7f4bee99814daad6bc8867cc95b523c) needed to be reverted. This because the current droidmedia and gst-droid libs need to be able to store meta-data in the buffers.
The blobs are fetched from TheMuppets github. 

To get video playing working some code normally hidden by `#ifdef QCOM_BSP_LEGACY` has been enabled to notify droidmedia of the required video buffer size. The diff file (cm-12.1-YOG7D-sf-20170218-bacon.diff) attached to release [2.0.5.6-beta6](https://github.com/wdehoog/sailfish-bacon-images/releases/tag/2.0.5.6-b6) shows what has been modified. During the revert of the commit mentioned above I made some error so the diff might be different).

For some reason the default sensors.qcom does not work with Sailfish. The custom CM image contains the version yacuken found to work. (I think it is the one from the onyx found in the TheMuppets github repository. No idea why this one is better.)