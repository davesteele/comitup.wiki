If you are running on a Macintosh, or most Linux systems, you can access the target device using the ZeroConf addresses comitup.local or comitup-\<nnnn\>.local (e.g. http://comitup.local). If you are running Windows this likely won't work, since it doesn't support ZeroConf. In this case you can install a ZeroConf Browser to find out the IP address of the target device.

On Windows, the [Bonjour Browser](http://hobbyistsoftware.com/bonjourbrowser) will provide this capability. For Linux, use the avahi-browse application in the avahi-utils package.

Using the browser, find the IP address associated with the Comitup Service.