## Users

1. Standalone plugin sometimes hangs  ([#1085](../issues/1085)) - Ctrl+C and rerun to the rescue!

## Developers

1. Tests sometimes hang on `test_run_idempotent` and `test_init`.
   This results from race conditions in `acme/acme/standalone_test.py`
   and `letsencrypt/plugins/standalone_test.py`. See
   [#1085](../issues/1085) for progress. There is a
   [workaround test-everything-but-standalone script]
   (https://gist.github.com/ArchimedesPi/7da6c71937ba9f7e65d0).

2. Integration tests randomly fail with connection errors. This is a
   problem in the Boulder ACME server. We've reported the bug to the
   Boulder team: [boulder#756](https://github.com/letsencrypt/boulder/issues/756).