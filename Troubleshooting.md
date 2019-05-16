### Cyanogenmod Image
First: when flashing you really need to the CM12.1 image from this repo: https://github.com/wdehoog/sailfish-bacon-images/releases/download/2.0.5.6-b6/cm-12.1-YOG7D-sf-20170218-bacon.zip

### Trustzone problem
When during flashing you get 
```
assert failed: oppo.verify_trustzone("TZ.BF.2.0-2.0.0123") == "1"
```
re-flash the factory image (the one that came installed on the phone originally).
See https://forum.xda-developers.com/oneplus-one/general/guide-return-opo-to-100-stock-t2826541

### Logging
If something is not working you might get some information from the logs. Interesting logs are

 * journal: devel-su journalctl > journal.log
 * logcat: /usr/libexec/droid-hybris/system/bin/logcat > lc.log 2>&1
 * kernel: dmesg > dmesg.log

