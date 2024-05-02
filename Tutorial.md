This page describes how to install a Raspbian image containing the Comitup package - the preferred method for installing Comitup. It is also possible to [install the package](Installing-Comitup) on an existing environment.

### Get any required Host software

The host device will need a web browser and a Secure Shell (SSH) application. For some operating systems, a [Zeroconf Browser](ZeroconfBrowser) is helpful. Refer to the table.

| OS | SSH | ZeroConf Browser |
|----|-----|------------------|
| Windows | [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) | [Bonjour Browser](https://hobbyistsoftware.com/bonjourbrowser) |
| Mac | (included) | (not required) |
| Linux | (included) | avahi-discover (not required) |
| IOS | [Termius](https://www.termius.com/download/) | (not required) |
| Android | [JuiceSSH](https://play.google.com/store/apps/details?id=com.sonelli.juicessh) | [he.net - Network Tools](https://play.google.com/store/apps/details?id=net.he.networktools) (optional) |

### Equip the Target

Comitup is primarily intended for Raspberry Pi models with built-in Wifi. Otherwise, you will need to take some care in [selecting](https://github.com/davesteele/comitup/wiki/FAQ) the Wifi Adapter.

### Download the Comitup Image

Find the link on the [Comitup Home Page](https://davesteele.github.io/comitup/) for the download links.
You may want a [Bittorrent Client](https://www.google.com/#q=which+bittorrent+client+to+use&tbs=qdr:y) for the download.

Once the image is downloaded, use an [unzip](https://www.google.com/#q=unzip+client&tbs=qdr:y) utility to restore the original image.

### Copy the image to a microSD card

The microSD card must be larger than 4GB (except for the 'lite' image).

For Windows, this is covered in the [Raspberry Pi Quick Start Guide](http://www.raspberrypitutorials.yolasite.com/resources/quick-start-guide-v1.1.pdf), steps 3 & 4.

The Raspberry Pi Website has copying instructions for [Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md), [Mac OS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md), and [Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md).

### Boot the Raspberry Pi

Insert the microSD card into the Raspberry Pi, and apply power. The first boot will take a couple of minutes, while the system makes some initial configuration changes.

### Connect to the Comitup Hotspot

Using a Wifi-enabled computer, smart phone, or tablet, view a list of available Wifi Access Points. You should see one named 'comitup-' followed by a number of digits (remember this number). Connect to this Hotspot.

If all you want to do is connect with the Pi, you are done at this point. Connect via ssh to comitup@raspberrypi.local or comitup@comitup-&lt;nnn&gt;.local, or to comitup@10.41.0.1 (where "comitup" is the default user on the Comitup Image).

If you want your Pi and workstation to also have connectivity to the Internet, continue to the next step.

### Connect the Raspberry Pi to your Wifi Access Point

If your OS supports [captive portal](https://en.wikipedia.org/wiki/Captive_portal) detection, you will be automatically prompted by a web page to select an upstream Access Point. Such detection is supported by Android and IOS/Mac, and by Firefox on other operating systems. 

Otherwise, while connected to the Comitup Access Point, browse to http://comitup-nnn.local (using the digits from earlier) or to 'http://raspberrypi.local'. If you are using an operating system that does not understand these '.local' addresses, you can cheat and use http://10.41.0.1.

You should see a list of available Access Points. Select one, enter a password if necessary, and click on 'Connect'.

### Start Computing!

Connect your computer/phone/tablet to the same Access Point. Use [SSH](SSH) to open a terminal session to pi@raspberrypi.local, or to pi@comitup-&lt;nnn&gt;.local, where &lt;nnn&gt; is the digits from the access point earlier. If the name is not recognized, use a [Zeroconf Browser](ZeroconfBrowser) to identify the Raspberry Pi IP address.

A good first step at this point is to update your operating system to the latest packages:

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get dist-upgrade

The default password for the "comitup" user is "comitup". Be sure to change it once you have logged in:

    passwd

Your Pi will remember the WiFi configuration, and will automatically connect the next time you boot. If you configure it for multiple AP's/locations, it will find the correct AP and connect.

Enjoy!