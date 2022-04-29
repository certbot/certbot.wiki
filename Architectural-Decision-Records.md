# Documentation of major architectural changes in Certbot

## 📓ADRs

<details>
<summary>Certbot Using Snap Updates</summary>

```
Status: Deployed 🚀 
Deploy Date: 2020-04 
```
## 📖 Context and Problem Statement

The standard app delivery model across different operating systems and distros is convoluted and often plagued with version problems and support is often needed for older libraries. Creating complexity that is often hard to solve unless the software distributor is directly on the distro's team to urge updates for various packaging types.

## Decision Drivers

* Most modern Linux distributions (basically any that use systemd) can use the Certbot snap.
* This would make deployment of Certbot more streamlined not only for maintainers, but updates for users would be as well

## Decision Outcome

* Certbot automatically stays up-to-date, giving you access to the latest features including updates to the TLS configuration Certbot uses when installing certificates with Apache and Nginx.
* Automatic renewal comes preconfigured, so there is no need to manually set up a cron job or systemd timer.

### Consequences and Concerns

* Concern over centralization of Canonical's control in the Snap atmosphere
* We support the ARMv7, ARMv8, and x86_64 architectures. But not all of course.

### Links for Further Context

* [Community announcement](https://community.letsencrypt.org/t/a-new-way-to-install-certbot-on-linux/120408)
* [Architecture Update](https://community.letsencrypt.org/t/certbot-snap-updates/130301)
</details>


<details>
<summary>Certbot Auto Deprecation</summary>

```
Status: Deployed 🚀 
Deploy Date: December 2020 
```
## 📖 Context and Problem Statement

The standard app delivery model across different operating systems and distros is convoluted and often plagued with version problems and it became infeasible for our small team to maintain. It's a custom, self-updating shell script that tries to support all popular UNIX OSes. Keeping this script working in all the different environments out there and the changes being made to them was just too much work.

## Decision Drivers

The biggest factor that drove this deprecation now was Python 2 reaching its end-of-life this year. When this script was initially written 5 years ago, it was written to use Python 2 on most systems. While Python 2 is still receiving security support by various distros, the Python ecosystem has moved on and many of our dependencies are dropping support for Python 2. In order to continue to provide updates to our users, we have to get them on Python 3. We tried to migrate certbot-auto users to Python 3 in the past, but it's a ton of work and extremely error prone. Instead of trying to do this work and hope we didn't break anything (like we did last time 3), we decided to sunset the script in favor of other distribution methods.

## Decision Outcome

In our 1.10.0 release on Tuesday, we deprecated certbot-auto, one of the ways to install Certbot, on Debian based systems including Ubuntu. In our 1.11.0 release, we plan to deprecate the script on every OS. It is only certbot-auto that we deprecated. Our other distribution methods or Certbot more generally was not deprecated on Debian.

### Consequences and Concerns

While we do not recommend this, if certbot-auto was working for you, it's possible to continue to use the last version of the script that worked on Debian based OSes. Taking this approach means you will not receive any bug fixes, security fixes, or compatibility fixes with Let's Encrypt's servers. If that does not deter you, you can find the last version of the script that worked on Debian at https://raw.githubusercontent.com/certbot/certbot/v1.9.0/certbot-auto 89. If you use this, make sure you are fully comfortable with all of these downsides and include --no-self-upgrade on the command line to prevent the script from updating itself to a deprecated version.

### Links for Further Context
* [Community Announcement](https://community.letsencrypt.org/t/certbot-auto-no-longer-works-on-debian-based-systems/139702/7)
* [Instructions](https://certbot.eff.org/instructions)
* [Architecture Update: SNAPS](https://community.letsencrypt.org/t/certbot-snap-updates/130301)
</details>