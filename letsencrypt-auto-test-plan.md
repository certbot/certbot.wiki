The new letsencrypt-auto script is hidden away in a corner of the 0.3.0 release. This new installer script...

* Removes our dependency on git
* Provides a signature-vouched upgrade mechanism for the install script itself
* Verifies Python packages with sha256 and pins them to prevent regressions
* Improves performance by avoiding unnecessary installation work
* Makes many other fixes

Please help us test it by doing this:

1. Download [the new `letsencrypt-auto`](https://raw.githubusercontent.com/letsencrypt/letsencrypt/master/letsencrypt-auto-source/letsencrypt-auto), and save it to an executable file. (`chmod a+x letsencrypt-auto`)
2. Run `./letsencrypt-auto --version`. (If you're on a Mac or other experimental platform, run `./letsencrypt-auto --debug --version`)
3. You should see it upgrade letsencrypt-auto, then install the letsencrypt Python packages, then finally actually run letsencrypt and print its version. It should look like this:

    ```
    % ./letsencrypt-auto --debug --version
    grep: /etc/os-release: No such file or directory
    Bootstrapping dependencies via Mac OS X...
    Warning: augeas-1.4.0 already installed
    ==> Downloading https://homebrew.bintray.com/bottles/dialog-1.2-20150920.el_capitan.bottle.tar.gz
    ######################################################################## 100.0%
    ==> Pouring dialog-1.2-20150920.el_capitan.bottle.tar.gz
    🍺  /usr/local/Cellar/dialog/1.2-20150920: 13 files, 799K
    Checking for new version...
    Creating virtual environment...
    Installing Python packages...
    Requesting root privileges to run letsencrypt...
       sudo /Users/erose/.local/share/letsencrypt/bin/letsencrypt --no-self-upgrade --version --debug
    Password:
    letsencrypt 0.3.0
    ```
4. For bonus points, run the same command a second time (`./letsencrypt-auto --version`), and confirm that it gets straight to the version-number-printing, without installing anything.
5. Report your results by replying to the thread at https://community.letsencrypt.org/t/help-test-the-new-letsencrypt-auto-again/9794. Thank you! :-D

Unlike with the previous test-only version of letsencrypt-auto, there is no cleanup necessary after running this one. In fact, if all goes well, you should be able to upgrade into the indefinite future using it.