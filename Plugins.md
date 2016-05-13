## Official

Officially supported plugins can be found at https://certbot.eff.org/docs/using.html#plugins.

## Community

~~This list is maintained by the community and you are very welcome to update it! Please refer to the documentation if you would like to learn how to create a new plugin.~~ This list is deprecated!  Please add third party plugins [to the docs](https://github.com/certbot/certbot/blob/master/docs/using.rst#plugins) and make a pull request (if you want a wiki-like editing experience, [try this link](https://github.com/certbot/certbot/edit/master/docs/using.rst)).

Plugin | Authenticator | Installer | Comments
--- | :---: | :---: | ---
https://github.com/plesk/letsencrypt-plesk | Y | Y | [plesk extension](https://ext.plesk.com/packages/f6847e61-33a7-4104-8dc9-d26a0183a8dd-letsencrypt)
https://github.com/e00E/lets-encrypt-icecast | N | Y | [Icecast 2](http://icecast.org/). Not yet on PyPI.
http://git.sesse.net/?p=letsencrypt-varnish-plugin | Y | N | Not on PyPI.
https://github.com/marcan/letsencrypt-external | Y | N | Allows arbitrary shell command. Not on PyPI
https://github.com/dlapiduz/letsencrypt-s3front | Y | Y | `pip install letsencrypt-s3front`
https://github.com/kharkevich/letsencrypt-pritunl | N | Y | [pritunl plugin](https://github.com/pritunl/pritunl). `pip install letsencrypt-pritunl`.
https://github.com/Gandi/letsencrypt-gandi | N | Y | [Gandi plugin](https://www.gandi.net). Support for Simplehosting platform.
https://github.com/kharkevich/letsencrypt-proxmox | N | Y | [Proxmox VE plugin](https://www.proxmox.com/en/proxmox-ve). `pip install letsencrypt-proxmox`.