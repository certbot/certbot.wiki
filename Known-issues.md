Currently known issues (as of 25 october 2015):
- Tests sometimes hang on `test_run_idempotent` and `test_init`.
  This results from race conditions in `acme/acme/standalone_test.py` and `letsencrypt/plugins/standalone_test.py`. See [#1085](../../issues/1085) for progress.
- Integration tests randomly fail with connection errors.
  This is a problem in the Boulder ACME server. We've reported the bug to the Boulder team.