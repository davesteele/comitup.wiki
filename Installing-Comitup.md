The easiest way to get up and running with Comitup is to [download](https://github.com/davesteele/comitup/wiki/Tutorial#download-the-comitup-image) the Comitup img file and burn it to an SD card.

If you prefer, you can install the package to an existing Raspbian installation:

1. Install the *comitup* package. It is included in Stretch and newer. 

   `sudo apt-get install comitup`

   Newer(better) versions are available via the [Comitup Repository](https://davesteele.github.io/comitup/ppa.html).
1. Allow NetworkManager to manage the wifi interfaces by removing references to them from */etc/network/interfaces*.
1. Rename or delete */etc/wpa_supplicant/wpa_supplicant.conf*.
1. The *systemd.resolved* service should be disabled.
1. Enable ssh by creating the file */boot/ssh*.
1. Reboot.