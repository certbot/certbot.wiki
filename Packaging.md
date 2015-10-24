We release packages as tarballs uploaded to PyPI. Please use them instead of `master`!

- https://pypi.python.org/pypi/acme
- https://pypi.python.org/pypi/letsencrypt
- https://pypi.python.org/pypi/letsencrypt-apache
- https://pypi.python.org/pypi/letsencrypt-nginx
- https://pypi.python.org/pypi/letshelp-letsencrypt

Other notes:

1. Do not package `letsencrypt-compatibility-test` - it's only used internally.

2. `letsencrypt-renewer` should be added to crontab.

## Already ongoing efforts

### Debian

https://github.com/letsencrypt/letsencrypt-debian

### Arch

From PyPI:
- https://aur.archlinux.org/packages/python2-acme
- https://aur.archlinux.org/packages/letsencrypt
- https://aur.archlinux.org/packages/letsencrypt-apache
- https://aur.archlinux.org/packages/letsencrypt-nginx

From `master`: https://aur.archlinux.org/packages/letsencrypt-git

### FreeBSD

https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=203405


### Fedora

https://bugzilla.redhat.com/show_bug.cgi?id=1215478