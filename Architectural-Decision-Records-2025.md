# 📓ADRs
Documentation of major architectural (and sometimes policy) changes in Certbot

### 📖 [Short Lived Certificate Support](https://community.letsencrypt.org/t/certbot-4-0-0-released/236108)

```
Status: Deployed
Decision Date: April 2025
```
**Context**

Certbot is now supporting Let’s Encrypt’s [new capability for six day certificates](https://letsencrypt.org/2025/01/16/6-day-and-ip-certs/) through:
- [ACME profiles](https://letsencrypt.org/2025/01/09/acme-profiles/).
- Flexible renewal times 1/3rd of lifetime left and (1/2 of lifetime left if the lifetime is shorter than 10 days)
- Support for ACME Renewal Information API

**Decision Drivers**

We want to continue to offer the latest in automated security for web servers and provide flexible options for our users. 

**Decision Outcome**

Our users are now prepared for the new offerings from Let's Encrypt 6-day certificates and other CAs offering shorter lifetimes via ACME.

**Consequences and Concerns**

This new thread of work has resulted in us amending renewal behavior with the new ARI support by building out [ARI Retry Caching](https://github.com/certbot/certbot/issues/10355).

**Links for Further Context**

* https://www.eff.org/deeplinks/2025/04/certbot-40-long-live-short-lived-certs

**Roadmap**

- [x] ACME Profiles deployed
- [x] ARI deployed

***


### 📖 [Deprecation of TLS-ALPN-01 support](https://github.com/certbot/certbot/releases/tag/v4.1.0)

```
Status: Deployed
Decision Date: June 2025
```
**Context**

An issue from 2018 has been open for some requesting official `TLS-ALPN-01` support in Certbot. The team finally discussed this to make a final decision on whether or not to fully support it.
We came to the conclusion to not do so going forward and remove the remaining code to deprecate `TLS-ALPN-01` fully from the repo.

**Decision Drivers**

We'd only be able to add `TLS-ALPN-01` challenges to Certbot's standalone plugin (and not `nginx` or `apache`), it serves a somewhat niche and unergonomic use case where Certbot must cause downtime via hooks to perform the challenge. 

**Decision Outcome**

Going forward we will encourage users who can't use the `HTTP-01` challenge to instead use `DNS-01`.

**Consequences and Concerns**

We know that are users who wanted `TLS-ALPN-01` because there are use cases where they can't use either `HTTP-01` or `DNS-01`. Unfortunately, the best alternatives we have for them is to investigate servers which can perform `TLS-ALPN-01` challenges natively, such as Caddy or Traefik. there's also acme.sh, which supports `TLS-ALPN-01` as well. 

We'd hoped web servers would support it so it would be easy to use, but since they didn't, it only fits Certbot's less smooth workflow. Which doesn't align with our product vision for our users.

**Links for Further Context**

* Discussion: https://github.com/certbot/certbot/issues/6724
* https://community.letsencrypt.org/t/which-client-support-tls-alpn-challenge/75859/2
* https://community.letsencrypt.org/t/how-does-tls-alpn-01-fit-into-the-simple-solution/138540

**Roadmap**

- [x] Deprecation notices in Certbot `4.1`
- [ ] Deprecation of TLS-ALPN-01 in Certbot `5.0`


***


### 📖 Update to Certbot's Version Policy and End of Life Support on Previous Major Versions
<details>

```
Status:  Established
Decision Date: 2025-03-06
```
**Context**

Certbot, starting last year, began to be more aggressive with our major version release schedule [`v1.0.0,v2.0.0`,...]. This was enabled, in part, by our ability to enable progressive testing and introduce breaking changes in a gradual manner, and daily testing of the code base. We also never officially had a written release policy on major Certbot versions, making it unclear how long we could or even should support previous major releases.

**Decision Drivers**

Back-porting for major versions is a difficult and a team consuming effort that prevents us from a stable engineering cycle for releases of new major versions. Hindering progress on the project that should have more of our focus on improvements and innovations for Certbot.

**Decision Outcome**

With this more aggressive and modern schedule, we are no longer supporting Certbot `2.0` with the pending release of `4.0`. 

A potential Certbot `3.#.[#]` release will receive an observation period after `4.0`'s release. At the team's discretion we will review critical bugs introduced by `v4.0.0`. Back porting will only be done if the team decides it.

Moving forward, each major version update will be done this way.

**Consequences and Concerns**

The most obvious concern is leaving users behind who rely on previous major versions still. Up until this point we have back-ported few previous releases and dropped `1.0` completely. It is getting strenuous to back-port to major releases. Especially in 2025, where more features for shorter-lived certificates to be possible in Certbot and more frequent cadence for major releases.

**Links for Further Context**

* [2.11 backport: require josepy<2.0 for acme](https://github.com/certbot/certbot/pull/10197)
* [Add progressive release tooling](https://github.com/certbot/certbot/pull/9532)

**Roadmap**
- [x] Set Support Matrix in [`SECURITY.md`](https://github.com/certbot/certbot/security/policy)
- [x] Certbot `2.0` no longer supported with `4.0`
- [x] Certbot `3.#.[#]` release observation period
- [x] Certbot `5.0` Planning/ `3.#.[#]` observation evaluation
- [x] Certbot `5.0` release/`3.[#].x` no longer supported/Certbot `4.#.[#]` release observation period.
</details>