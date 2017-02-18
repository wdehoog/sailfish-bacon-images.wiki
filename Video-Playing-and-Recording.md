Video playing has been a problem for a long time. It was caused by a lowlevel library (omx_vdec) expecting a larger buffer then libstagefright created. There are several ways to fix it but they all need building a custom new CM-12.1 image. Doing that made video recording with the camer stop working. It appeared some commit involving storing meta-data in the buffers needed to be reverted.

So now there is a custom CM-12.1-YOG7D image that has this commit reverted and has enabled most of the code paths normally hidden by QCOM_BSP_LEGACY which will notify the size of the requested buffer.

On the Sailfish side DroidMedia needed some modifications to enable using this notified size. Now video decoding can work. The problem is that the camera which uses the same DroidMediaAllocator does not notify the buffer size it needs. For the camera the default size is the correct one so it should not be altered. So DroidMediaAllocator::createGraphicBuffer must create the correct sized GraphicBuffer in two different ways. Currently it checks if a non-zero size and a specific PixelFormat has been set. If so it will use this size if not it will let libstagefright determine the size. 

The current solution is clearly a hack. If you know of a better way please do tell me.

If something is not correct you might create a debug log. Interesting logs are
* logcat: `/usr/libexec/droid-hybris/system/bin/logcat > lc.log 2>&1`
* journalctl: `devel-su journalctl --no-pager > journal.log`
* dmesg: `dmesg > dmesg.log`

To add a lot of omx debug information to logcat add `vidc.debug.level=7` to `/default.prop` and reboot.