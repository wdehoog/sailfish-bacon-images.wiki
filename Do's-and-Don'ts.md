# Don'ts

## Disable developer mode
As user 'horst58' said: '_Disabling "Developer mode" in settings causes a weird bug. All settings disappear, nearly all apps disappear from app drawer. Rebooting causes bootloops. I had to reinstall Sailfish!!_'

The maintainer of the SailfishOS ports of the FP2 'mal' in response to a user with a similar problem [(see)](https://forum.fairphone.com/t/using-sailfish-os-on-the-fp2-experiences-and-issues/17084/88):

"_There has been some issues with disabling developer mode in Sailfish OS community ports and a general rule has been not to disable developer mode. It's sometimes problematic to get it back. It should be possible to manually install it back via telnet (ip: 192.168.2.15, port: 2323) using the command zypper in jolla-developer-mode. However I just tested and I could disable and re-enable developer mode from settings on my FP2 with 2.0.4.14 Sailfish OS. I believe it should work if Jolla account is set._"