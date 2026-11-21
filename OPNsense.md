Install the `os-ddclient` plugin, then go to `Services` -> `DynDNS` -> `Settings` and create new entries:

* Service: `custom`
* Protocol: `Custom GET`
* Server: `https://dyn.narfi.net/v1/?key=<key>&ip=__MYIP__`
* Hostnames: Your hostname
* Check ip method: Whatever you prefer, either using `...-ipv4` or `...-ipv6`
* Force SSL: `Yes`

If you want to have IPv4 and IPv6, two separate entries need to be created.