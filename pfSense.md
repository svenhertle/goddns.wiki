Go to `Services` -> `DynDNS` and create a new entry:

* Service type: Custom
* HTTP API SSL/TLS Options: Verify SSL/TLS Certificate Trust (recommended)
* Update URL: `https://dyn.example.org/v1/?key=<key>&ip=%IP%`