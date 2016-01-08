We're targeting a big refresh of the letsencrypt-auto script for an upcoming release. This new installer script...

* Removes our dependency on git
* Provides a signature-vouched upgrade mechanism for the install script itself
* Verifies Python packages with sha256 and pins them to prevent regressions
* Improves performance by avoiding unnecessary installation work
* Makes many other fixes

Please help us test it by doing this:

1. Download [the experimental `letsencrypt-auto`](https://raw.githubusercontent.com/erikrose/letsencrypt/letsencrypt-auto-release-testing-0.1.21/letsencrypt_auto/letsencrypt-auto), and save it to an executable file. (`chmod a+x letsencrypt-auto`)
2. Run `./letsencrypt-auto --version`. (If you're on a Mac or other experimental platform, run `./letsencrypt-auto --debug --version`)
3. You should see it upgrade letsencrypt-auto, then install the letsencrypt Python packages, then finally actually run `letsencrypt --version`. It should look like this:

    ```
    % ./letsencrypt-auto --debug --version
    grep: /etc/os-release: No such file or directory
    Bootstrapping dependencies via Mac OS X...
    Warning: augeas-1.4.0 already installed
    Warning: dialog-1.2-20150528 already installed
    Checking for new version...
    Upgrading letsencrypt-auto 0.1.21 to 0.1.22...
    Replacing letsencrypt-auto...
       sudo cp /var/folders/39/cttgwlvj0rs_73t1z11pltrm0000gn/T/tmp.CdARYuA8/letsencrypt-auto ./letsencrypt-auto
    Creating virtual environment...
    Installing Python packages...
    Requesting root privileges to run letsencrypt...
       sudo /Users/erose/.local/share-test/letsencrypt/bin/letsencrypt --debug --version
    letsencrypt 0.1.22
    ```
4. For bonus points, run the same (now self-updated) command a second time (`./letsencrypt-auto --version`), and confirm that it gets straight to the version-number-printing, without installing anything.
5. Report your results in #letsencrypt-dev with your results (or message ErikRose if there are conversations in there you don't want to interrupt). Thank you! :-D
6. This experimental test-only version of letsencrypt-auto will start an entirely new Python virtualenv. After you're done running the test scenario, you should delete this version of letsencrypt-auto; it will never upgrade any further in the future. You can delete the dir containing the virtualenv, too: ~/.local/share-test.