Over-the-Air updates (OTA) seems to work. User 'it-was-me' describes his experiences on the Oneplus forum. 

Based on [his post](https://forums.oneplus.net/threads/sailfish-os-for-oneplus-one.279537/page-129#post-15899975) and the [Fairphone wiki page](https://wiki.merproject.org/wiki/Adaptations/libhybris/Install_SailfishOS_for_fp2) the following procedure will probably work:

NOTES: 
* For the current state of Sailfish for OPO you really need to have installed the CM base called cm-12.1-YOG7D-sf-20170218-bacon.zip and this is not part of the OTA process. (Updating from other CM bases will not fail but video decoding and the camera won't work after that.)
* 'it-was-me' used this procedure successfully with and without multirom. 
* As of 2.1.4.14 the image is released from 'testing' repositories instead of 'devel'. so `obs/nemo:/devel:/hw:/oneplus:/bacon` became `obs/nemo:/testing:/hw:/oneplus:/bacon`. Both repositories exist so use the one that suits you best.
* I did not test any OTA thing at all.

**Note: make sure the release number matches an actual one.**

OTA:
* Backup your Sailfish OS user files. 
* Open a shell as user `nemo` preferrably via ssh
* Change the repositories for example for version 2.1.3.7:
  * edit /usr/share/ssu/features.d/adaptation-community.ini and update the address
    `http://repo.merproject.org/obs/nemo:/devel:/hw:/oneplus:/bacon/sailfishos_2.1.3.7/`
  * edit /usr/share/ssu/features.d/adaptation-community-common.ini and update the address
    `http://repo.merproject.org/obs/nemo:/devel:/hw:/common/sailfishos_2.1.3.7`
* Perform the update:
```
devel-su
ssu release 2.1.3.7
zypper ref
zypper up
version --dup
sync
reboot
```

Afterwards listing the repos with `ssu lr` should look like:
```
Enabled repositories (global):
- adaptation-community        ... http://repo.merproject.org/obs/nemo:/devel:/hw:/oneplus:/bacon/sailfish_latest_armv7hl/
- adaptation-community-common ... http://repo.merproject.org/obs/nemo:/devel:/hw:/common/sailfish_latest_armv7hl/
- apps                        ... https://releases.jolla.com/jolla-apps/2.1.3.7/armv7hl/
- hotfixes                    ... https://releases.jolla.com/releases/2.1.3.7/hotfixes/armv7hl/
- jolla                       ... https://releases.jolla.com/releases/2.1.3.7/jolla/armv7hl/
```
or when sailfish_latest_armv7hl is no yet pointing to the latest available one
```
Enabled repositories (global):
- adaptation-community        ... http://repo.merproject.org/obs/nemo:/devel:/hw:/oneplus:/bacon/sailfishos_2.1.3.7/
- adaptation-community-common ... http://repo.merproject.org/obs/nemo:/devel:/hw:/common/sailfishos_2.1.3.7/
- apps                        ... https://releases.jolla.com/jolla-apps/2.1.3.7/armv7hl/
- hotfixes                    ... https://releases.jolla.com/releases/2.1.3.7/hotfixes/armv7hl/
- jolla                       ... https://releases.jolla.com/releases/2.1.3.7/jolla/armv7hl/
```
or as from release 2.1.4.14 on it has been released from 'testing'
```
Enabled repositories (global):
- adaptation-community        ... http://repo.merproject.org/obs/nemo:/testing:/hw:/oneplus:/bacon/sailfishos_2.1.4.14/
- adaptation-community-common ... http://repo.merproject.org/obs/nemo:/testing:/hw:/common/sailfishos_2.1.4.14/
- apps                        ... https://releases.jolla.com/jolla-apps/2.1.4.14/armv7hl/
- hotfixes                    ... https://releases.jolla.com/releases/2.1.4.14/hotfixes/armv7hl/
- jolla                       ... https://releases.jolla.com/releases/2.1.4.14/jolla/armv7hl/
```
** Note: make sure the release number matches an actual one. **