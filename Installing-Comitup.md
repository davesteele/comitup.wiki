The easiest way to get up and running with Comitup is to [download](https://github.com/davesteele/comitup/wiki/Tutorial#download-the-comitup-image) the Comitup img file and burn it to an SD card.

If you prefer, you can install the package to an existing Raspbios installation:

1. Install the *comitup* package. It is included in Stretch and newer. 

   `sudo apt-get install comitup`

   Newer(better) versions are available via the [Comitup Repository](https://davesteele.github.io/comitup/ppa.html), which also has **important fixes** to support packages. This applies particularly to those running Buster.

   Note that there is also a third-party [RPM repo](https://github.com/davesteele/comitup/issues/222) available.

1. Enable the NetworkManager service

    `sudo systemctl enable NetworkManager.service`


1. Allow NetworkManager to manage the wifi interfaces by removing references to them from */etc/network/interfaces*.
1. Rename or delete */etc/wpa_supplicant/wpa_supplicant.conf*.
1. The *systemd.resolved* service should be disabled and masked to avoid contention for providing DNS service. EDIT - there is a reported [alternate method](https://github.com/davesteele/comitup/issues/209#issuecomment-1209916831) to keep the service from interfering.
1. The line `dns=dnsmasq` should not be in _/etc/NetworkManager/NetworkManager.conf_.
1. Comitup uses a local configuration of the DHCP setup utility *dnsmasq* to handle the network configuration of devices connecting to the Comitup hotspot. If another service is camped on the DHCP port (67) for the hotspot wifi interface, Comitup's *dnsmasq* will not be able to start, and connected devices may not be able to negotiate a useful IP address (this contention can also happen on the DNS port, 53). If this happens, the host port needs to be freed up. This _may_ be fixed by masking the global dnsmasq.service ("systemctl mask dnsmasq.service"), or by disabling DHCP/DNS service on the HOTSPOT interface.
1. Enable ssh by creating the file */boot/ssh*.
1. Reboot.

TL;DR

First, download the latest davesteele-comitup-apt deb from the [archive](https://davesteele.github.io/comitup/archive.html) page

As root:

    dpkg -i --force-all davesteele-comitup-apt-source_*.deb
    rm davesteele-comitup-apt-source_*.deb
    apt-get update
    apt-get install comitup comitup-watch
    rm /etc/network/interfaces
    systemctl mask dnsmasq.service
    systemctl mask systemd-resolved.service
    systemctl mask dhcpd.service
    systemctl mask dhcpcd.service
    systemctl mask wpa-supplicant.service
    systemctl enable NetworkManager.service
    touch /boot/ssh

Reboot

There is a user-submitted script to [automate this process](https://github.com/davesteele/comitup/issues/215).

Another submitted script [imports any defined networks](https://github.com/davesteele/comitup/issues/227#issuecomment-1630785237) from wpa_supplicant.

11-2024 - Rasbios images are now disabling Wi-Fi if a regulatory domain is not set (the startup default). See [gist](https://gist.github.com/davesteele/9b5f566ad976b083b3c278e0e1fdfcfe) for a workaround.