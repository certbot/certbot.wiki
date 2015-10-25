We release packages as tarballs uploaded to PyPI. Please use them instead of `master`!

- https://pypi.python.org/pypi/acme
- https://pypi.python.org/pypi/letsencrypt
- https://pypi.python.org/pypi/letsencrypt-apache
- https://pypi.python.org/pypi/letsencrypt-nginx
- https://pypi.python.org/pypi/letshelp-letsencrypt

Other notes:

1. Do not package `letsencrypt-compatibility-test` - it's only used internally.

2. `letsencrypt-renewer` should be added to crontab... but it currently doesn't work well

3. `letsencrypt.client` provides developer API so it should be possible to `import letsencrypt.client` when the package is installed (`letsencrypt` vs `python-letsencrypt` debate for Debian).

4. `jws` is an internal script for `acme` module and it doesn't have to be packaged - it's mostly for debugging: you can use it as `echo foo | jws sign | jws verify`.

5. We currently version as `0.0.0.devYYYYMMDD`, and will change at GA time to `0.1.0` -> `0.2.0dev` for developement in `master` -> `0.2.0` (only temporarily in `master`) -> ...

## Already ongoing efforts

### Debian (and its derivatives, including Ubuntu)

https://alioth.debian.org/projects/letsencrypt/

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