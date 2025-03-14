# 📓ADRs
Documentation of major architectural changes in Certbot

### 📖 Update to Certbot's Version Policy and End of Life Support on Previous Major Versions

```
Status:  Pending
Decision Date: 2025-03-06
```
**Context**

Certbot, starting last year, began to be more aggressive with our major version release schedule [`v1.0.0,v2.0.0`,...]. This was enabled, in part, by our ability to enable progressive testing and introduce breaking changes in a gradual manner, and daily testing of the code base. We also never officially had a written release policy on major Certbot versions, making it unclear how long we could or even should support previous major releases.

**Decision Drivers**

Backporting for major versions is a difficut and team consuming effort that prevents us from a stable engineering cycle for releases of new major versions. Hindering progress on the project that should have more of our focus on improvments and innovations for Certbot.

**Decision Outcome**

With this more aggressive and modern schedule, we are no longer supporting Certbot `2.0` with the pending release of `4.0`. 

A potential Certbot `3.#.[#]` release will recieve an observation period after `4.0`'s release, but _only_ for critical bugs introduced by `v4.0.0`. 

If there are no observed critical breakages that come up that warrant a `3.#.[x]` backport release, we will move forward with no plans to backport to `3.#.x`.

**Consequences and Concerns**

The most obvious concern is leaving users behind who rely on previous major versions still. Up until this point we have backported previous releases and dropped `1.0` completely. It is getting strenuous to backport to major releases, and we need to consider most of our users who have updated their Certbot versions and are waiting on new features. Especially in 2025, where more features for shorter-lived certificates to be possible in Certbot.


**Links for Further Context**

* [2.11 backport: require josepy<2.0 for acme](https://github.com/certbot/certbot/pull/10197)
* [Add progressive release tooling](https://github.com/certbot/certbot/pull/9532)

**Roadmap**
- [ ] Set Support Matrix in [`SECURITY.md`](https://github.com/certbot/certbot/security/policy)
- [ ] Certbot `2.0` no longer supported with `4.0`
- [ ] Certbot `3.#.[#]` release observation period
- [ ] Certbot `5.0` Planning/ `3.#.[#]` observation evaluation
- [ ] Certbot `5.0` release/`3.[#].x` no longer supported/Certbot `4.#.[#]` release observation period.

    ...

### 🐍 Certbot 3.0 Python Upgrade
<details>
<summary>ADR</summary>

```
Status: Deployed
Deploy Date: 2024-11-05
```
**Context**

In October 2024, Python 3.8 will reach its end-of-life (see https://devguide.python.org/versions/#supported-versions). We need to migrate our snaps to a newer version of Python.

Core snap that Certbot is based on needs to upgraded. The latest version is core24, so we're going with that for longevity. We will want to notify third party snaps to make changes as well. 

They can release their snaps to a version higher than Certbot's, and their users will not be upgraded until the matching (or greater) version of Certbot is released. They should do this as otherwise including these changes will break their plugins. A longer explanation of this is included at the bottom of this entry.

**Third Party Plugins Update Checklist**

- [ ] 1. Ensure `snapcraft --version` is at least 8.3

- [ ] 2. In your `setup.py`, change version to be 3.0.0 (though 2.12.0 and higher should work, assuming Certbot makes no interim releases).

- [ ] 3. Follow one of these instructions for updating `snapcraft.yaml`:
1. If you are using `generate_dnsplugins_snapcraft.sh`, grab the latest from [github](https://github.com/certbot/certbot/blob/main/tools/snap/generate_dnsplugins_snapcraft.sh) and run it again.
2. If you are manually editing your `snapcraft.yaml ` file, make the changes to `tools/snap/generate_dnsplugins_snapcraft.sh` shown in [this commit](https://github.com/certbot/certbot/commit/c3c587001faa516ee375ad52cb95cbdecacb4a25), or similar. Migration guides can be found for [core20 to core22](https://snapcraft.io/docs/migrate-core22), and [core22 to core24](https://snapcraft.io/docs/migrate-core24).

- [ ] 4. Follow one of these instructions for building the snap:
1. If you are running `snapcraft remote-build`, note that the `--build-id` flag is not used, and that the command must be run from the main directory of a git repo.
2. If you are running certbot's `build_remote.py` script, you should be able to use it as before.
3. If you are manually building the snap, remove `sudo /snap/bin/lxd.migrate -yes` from your `lxd` setup instructions. You may need to be on ubuntu 24 to build it properly.

To test against Certbot with these changes implemented, use the edge channel: `sudo snap install certbot --edge --classic`. The version in that channel is `2.12.0.dev0`, so setting your version to `2.12.0.dev0` temporarily (or lower) will allow it be installed for testing. After testing, be sure to bump your released version as mentioned in step 2.


Although no other changes should be necessary, see [this PR](https://github.com/certbot/certbot/pull/9956/) for all changes made to migrate certbot to `core24/python3.12`.

**Decision Drivers**

Python 3.8 is approaching EoL in October and we needed to have a framework to do updates for third-party plugins

**Decision Outcome**

Utilize the current post-refresh hook architecture and upgrade the Certbot core Snap.

**Consequences and Concerns**

There may be potential breakages if plugins do not do proper update sequences or have a different architecture that is not supported by Certbot.

**Links for Further Context**

* https://github.com/certbot/certbot/pull/9956
* https://github.com/certbot/certbot/issues/9872

**Post 3.0 Github Issues:**
* https://github.com/certbot/certbot/issues/9967
* https://github.com/certbot/certbot/issues/10055
* https://github.com/certbot/certbot/issues/10047
* https://github.com/certbot/certbot/issues/10044
</details>

### 📖 Certbot Discontinuing Windows Support
<details>
<summary>ADR</summary>

```
Status: Complete
Date: 2024-06-02
```
**Context**

The level of Windows support for Certbot varies depending on the core team's capacity to enhance and rectify issues with the Windows installer. Presently, Windows support is classified as Beta. This designation allows us the flexibility to deliberate on whether to sustain support long term, given the current resource constraints.

**Decision Drivers**

If we chose to maintain support for the Windows installer, we would be providing an installer with certain issues specific to Windows that may take significant time to address.

**Off Ramps for Windows Users**

We understand that it could be cumbersome to switch certificate management software. Below are options that are already highly popular for Windows users utilizing Let's Encrypt certificates. All options in most cases support automatically configuring the web server.

Options:

1. [Certify Certificate Manager](https://certifytheweb.com/)
2. [win-acme](https://www.win-acme.com/)
3. [WLS2](https://learn.microsoft.com/en-us/windows/wsl/install) with the [Certbot Snap distribution](https://community.letsencrypt.org/t/certbot-snap-updates/130301). With [systemd](https://devblogs.microsoft.com/commandline/systemd-support-is-now-available-in-wsl/) officially supported in WSL2. This is also a possible route now.

**Related Github Issues:**

- [Hooks on Windows unable to locate executables in PATH if .exe omitted](https://github.com/certbot/certbot/issues/8215)
- [Windows renew task created for groups "Administrators" results in multiple concurrent executions](https://github.com/certbot/certbot/issues/9446)
- [hooks: investigate decoding errors in subprocess code](https://github.com/certbot/certbot/issues/9171) and related [community note](https://community.letsencrypt.org/t/using-certbot-renew-with-pre-posthook-in-windows-10-shows-error/169591?u=_az)

**Decision Outcome**

Discontinue Windows beta program and provide users options to migrate to different ACME clients.

**Consequences and Concerns**

> What happens to users that currently use the Windows installer?

All alternative options in most cases support automatically configuring the web server. And if manually configured, users would need to obtain certificates using the new ACME software and then update the paths in their web server config to use those certificates rather than the certificates managed by Certbot.
 
**Links for Further Context**

* [Community announcement](https://community.letsencrypt.org/t/certbot-discontinuing-windows-beta-support-in-2024/208101)

</details>

### 📖 Certbot 2.0 using ECDSA by Default
<details>
<summary>ADR</summary>

```
Status: Deployed🚀 
Deploy Date: 2022-11-21
```
**Context**

Certbot will be switching to issuing ECDSA (secp256r1) certificates by default. This will happen in the release of Certbot 2.0.

**Decision Drivers**

ECDSA is widely supported in modern web software. Compatibility is no longer a concern, we feel this is the right time to make ECDSA the default certificate type to help people get the security and performance benefits offered by ECDSA.

**Decision Outcome**

* Existing certificates will not be affected.
* Renewing an existing certificate using `certbot renew` (including via Certbot’s cron jobs, timers and scheduled tasks) will preserve the existing key type.
* Renewing/replacing an existing certificate with `certbot certonly/run` will preserve the existing key type if running non-interactively and prompt the user to confirm the key type if running interactively.

**Consequences and Concerns**

The following was addressed prior to decision to release:
* Breaking changes that could occur with existing certificates
* Renewing an existing certificate using `certbot renew` (including via Certbot’s cron jobs, timers and scheduled tasks) will preserve the existing key type.
* Renewing/replacing an existing certificate with `certbot certonly/run` will preserve the existing key type if running non-interactively and prompt the user to confirm the key type if running interactively.

**Other Changes Addressed with Certbot 2.0**

**acme API Changes**

    - acme.client.Client, acme.client.BackwardsCompatibleClientV2, and acme.magic_typing will be removed.

**certbot API Changes**

    - Certbot’s zope based interfaces in certbot.interfaces will be removed in favor of the abc based interfaces found in the same module.
    - The attributes FileDisplay, NoninteractiveDisplay, SIDE_FRAME, input_with_timeout, separate_list_input, summarize_domain_list, WIDTH, HELP, and ESC from certbot.display.util will be removed.
    - certbot.crypto_util.init_save_csr, certbot.crypto_util.init_save_key, and certbot.compat.misc.execute_command will be removed in favor of certbot.crypto_util.generate_csr, certbot.crypto_util.generate_key, and certbot.compat.misc.execute_command_status respectively.
    - certbot.tests.util.patch_get_utility, certbot.tests.util.patch_get_utility_with_stdout, and certbot.util.get_strict_version will be removed.
    - Functions in certbot.tests.util were previously using the third party mock module if it was available for backwards compatibiliy. This behavior will be removed and unittest.mock from the standard library will always be used instead.

**certbot UI Changes**

    - Certbot will drop support for versions of ACME from before the RFC 8555 standard.
    - Our Apache plugin will no longer support Apache 2.2 which reached its end-of-life in 2018.
    - When Certbot was first released, 3rd party plugins names had to have the format dist_name:plugin_name instead of just plugin_name both on the CLI and in configuration files. Certbot has accepted the shorter plugin_name version for a while now and support for the format dist_name:plugin_name will be dropped.


**Links for Further Context**

* [Community announcement](https://community.letsencrypt.org/t/ecdsa-certificates-by-default-and-other-upcoming-changes-in-certbot-2-0/177013)
* [Release Announcement](https://community.letsencrypt.org/t/certbot-2-0-0-release/188240)
* [Github Issue](https://github.com/certbot/certbot/issues/9263)

**Roadmap**
Certbot 2.0 Checklist
- [x] Community Announcement
- [x] ADR
- [x] 2.0 branch created (after feature branches are)
- [x] Complete PR review on all feature branches on 2.0
- [x] Nightly and Beta snap channel for public testing
- [x] Move to stable - 2.0 [Docker and Pypi first, then Progressive Release in Snap]

**Post Release Notes**
- [Certbot 2.0 Plugin Compatibility](https://github.com/certbot/certbot/wiki/Certbot-v2.x-Plugin-Compatibility)
- [Certbot 2.x renew incorrectly changes key type to ECDSA if key_type is absent from renewal conf](https://github.com/certbot/certbot/issues/9635)

</details>

### 📖 Certbot Using Snap Updates
<details>
<summary>ADR</summary>

```
Status: Deployed 🚀 
Deploy Date: 2020-04 
```
**Context and Problem Statement**

The standard app delivery model across different operating systems and distros is convoluted and often plagued with version problems and support is often needed for older libraries. Creating complexity that is often hard to solve unless the software distributor is directly on the distro's team to urge updates for various packaging types.

**Decision Drivers**

* Most modern Linux distributions (basically any that use systemd) can use the Certbot snap.
* This would make deployment of Certbot more streamlined not only for maintainers, but updates for users would be as well

**Decision Outcome**

* Certbot automatically stays up-to-date, giving you access to the latest features including updates to the TLS configuration Certbot uses when installing certificates with Apache and Nginx.
* Automatic renewal comes preconfigured, so there is no need to manually set up a cron job or systemd timer.

**Consequences and Concerns**

* Concern over centralization of Canonical's control in the Snap atmosphere
* We support the ARMv7, ARMv8, and x86_64 architectures. But not all of course.

**Links for Further Context**

* [Community announcement](https://community.letsencrypt.org/t/a-new-way-to-install-certbot-on-linux/120408)
* [Architecture Update](https://community.letsencrypt.org/t/certbot-snap-updates/130301)
</details>


### 📖 Certbot Auto Deprecation
<details>
<summary>ADR</summary>

```
Status: Deployed 🚀 
Deploy Date: December 2020 
```
**Context and Problem Statement**

The standard app delivery model across different operating systems and distros is convoluted and often plagued with version problems and it became infeasible for our small team to maintain. It's a custom, self-updating shell script that tries to support all popular UNIX OSes. Keeping this script working in all the different environments out there and the changes being made to them was just too much work.

**Decision Drivers**

The biggest factor that drove this deprecation now was Python 2 reaching its end-of-life this year. When this script was initially written 5 years ago, it was written to use Python 2 on most systems. While Python 2 is still receiving security support by various distros, the Python ecosystem has moved on and many of our dependencies are dropping support for Python 2. In order to continue to provide updates to our users, we have to get them on Python 3. We tried to migrate certbot-auto users to Python 3 in the past, but it's a ton of work and extremely error prone. Instead of trying to do this work and hope we didn't break anything (like we did last time 3), we decided to sunset the script in favor of other distribution methods.

**Decision Outcome**

In our 1.10.0 release on Tuesday, we deprecated certbot-auto, one of the ways to install Certbot, on Debian based systems including Ubuntu. In our 1.11.0 release, we plan to deprecate the script on every OS. It is only certbot-auto that we deprecated. Our other distribution methods or Certbot more generally was not deprecated on Debian.

**Consequences and Concerns**

While we do not recommend this, if certbot-auto was working for you, it's possible to continue to use the last version of the script that worked on Debian based OSes. Taking this approach means you will not receive any bug fixes, security fixes, or compatibility fixes with Let's Encrypt's servers. If that does not deter you, you can find the last version of the script that worked on Debian at https://raw.githubusercontent.com/certbot/certbot/v1.9.0/certbot-auto 89. If you use this, make sure you are fully comfortable with all of these downsides and include --no-self-upgrade on the command line to prevent the script from updating itself to a deprecated version.

**Links for Further Context**
* [Community Announcement](https://community.letsencrypt.org/t/certbot-auto-no-longer-works-on-debian-based-systems/139702/7)
* [Instructions](https://certbot.eff.org/instructions)
* [Architecture Update: SNAPS](https://community.letsencrypt.org/t/certbot-snap-updates/130301)
</details>

[ADR Template](https://github.com/certbot/certbot/files/11237996/template_ADR.md)

