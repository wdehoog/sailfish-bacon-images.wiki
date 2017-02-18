The custom CyanogenMod image is build using branch `stable/cm-12.1-YOG7D`. To keep camera video recording working [this commit](https://github.com/CyanogenMod/android_frameworks_av/commit/b55e3c85b7f4bee99814daad6bc8867cc95b523c) needed to be reverted. This because the current droidmedia and gst-droid libs need to be able to store meta-data in the buffers.
The blobs are fetched from TheMuppets github.

To get video playing working some code normally hidden by `#ifdef QCOM_BSP_LEGACY` has been enabled to notify droidmedia of the required video buffer size.

For some reason the default sensors.qcom does not work with Sailfish. The custom CM image contains the version yacuken found to work.