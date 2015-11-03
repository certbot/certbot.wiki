## Users

1. "install" command is broken in 0.0.0.dev20151030 ([#1227](https://github.com/letsencrypt/letsencrypt/issues/1227)). If you're using `letsencrypt-auto` it doesn't matter that you run latest git `master` - `letsencrypt-auto` downloads packages from PyPI!

2. `Error creating new authz` ([#1138](https://github.com/letsencrypt/letsencrypt/issues/1138), [#1283](https://github.com/letsencrypt/letsencrypt/issues/1283)): this is a problem with Boulder ([boulder#1048](https://github.com/letsencrypt/boulder/issues/1048)), fix is on the way ([boulder#1065](https://github.com/letsencrypt/boulder/pull/1065)).

## Developers

1. Integration tests randomly fail with connection errors. This is a
   problem in the Boulder ACME server. We've reported the bug to the
   Boulder team: [boulder#756](https://github.com/letsencrypt/boulder/issues/756).
2. Incredibly rarely, integration tests fail with `Error: serverInternal :: The server experienced an internal error :: Error creating new registration`. This is a [known bug in Boulder](https://github.com/letsencrypt/boulder/issues/756).