## Users

1. ~~"install" command is broken in 0.0.0.dev20151030 ([#1227](https://github.com/letsencrypt/letsencrypt/issues/1227)). If you're using `letsencrypt-auto` it doesn't matter that you run latest git `master` - `letsencrypt-auto` downloads packages from PyPI!~~ (fixed in `0.0.0.dev20151104`)

2. ~~`Error creating new authz` ([#1138](https://github.com/letsencrypt/letsencrypt/issues/1138), [#1283](https://github.com/letsencrypt/letsencrypt/issues/1283)): this is a problem with Boulder ([boulder#1048](https://github.com/letsencrypt/boulder/issues/1048)) that happens if you request a domain that has a DNS CNAME to a subdomain of the requested domain, fix is on the way ([boulder#1065](https://github.com/letsencrypt/boulder/pull/1065)). Some user solved this issue by changing domain's Name Servers: [#1369](https://github.com/letsencrypt/letsencrypt/issues/1369#issuecomment-154668208).~~
(fixed on 2015-11-26 06:09:08 UTC)

3. [Installation guide](https://letsencrypt.readthedocs.org/en/latest/using.html#installation) says to install "letsencrypt" package on FreeBSD, but the package name is "py27-letsencrypt".

## Developers

1. Integration tests randomly fail with connection errors or account creation errors. This is a
   problem in the Boulder ACME server. We've reported the bug to the
   Boulder team: [boulder#756](https://github.com/letsencrypt/boulder/issues/756).