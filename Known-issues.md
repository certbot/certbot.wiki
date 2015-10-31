## Users

1. "install" command is broken in 0.0.0.dev20151030 ([#1227](https://github.com/letsencrypt/letsencrypt/issues/1227)). If you're using `letsencrypt-auto` it doesn't matter that you run latest git `master` - `letsencrypt-auto` downloads packages from PyPI!

## Developers

1. Integration tests randomly fail with connection errors. This is a
   problem in the Boulder ACME server. We've reported the bug to the
   Boulder team: [boulder#756](https://github.com/letsencrypt/boulder/issues/756).