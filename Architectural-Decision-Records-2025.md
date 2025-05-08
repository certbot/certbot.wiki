# 📓ADRs
Documentation of major architectural (and sometimes policy) changes in Certbot

### 📖 Update to Certbot's Version Policy and End of Life Support on Previous Major Versions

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
- [ ] Certbot `5.0` release/`3.[#].x` no longer supported/Certbot `4.#.[#]` release observation period.

    ...