Over-the-Air updates (OTA) seems to work. User 'it-was-me' describes his method on the [Oneplus forum](https://forums.oneplus.net/threads/sailfish-os-for-oneplus-one.279537/page-129#post-15899975). 

Based on his post and the [Fairphone wiki page](https://wiki.merproject.org/wiki/Adaptations/libhybris/Install_SailfishOS_for_fp2) the following procedure gives the best results:

* Backup of Sailfish OS user files
* Open shell with normal nemo user preferrably via ssh
* Change the repos:
  * edit /usr/share/ssu/features.d/adaptation-community.ini and update the address
    http://repo.merproject.org/obs/nemo:/devel:/hw:/oneplus:/bacon/sailfishos_2.1.0.9/
  * edit /usr/share/ssu/features.d/adaptation-community-common.ini and update the address
    http://repo.merproject.org/obs/nemo:/devel:/hw:/common/sailfishos_2.1.0.9
Perform the update:
'''
    devel-su
    ssu release 2.1.0.9
    zypper ref
    zypper up
    version --dup
    sync
    reboot
'''