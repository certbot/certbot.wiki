# 📓ADRs

Documentation of major architectural (and sometimes policy) changes in Certbot

### 📖 DNS-PERSIST-01 Support and our Existing DNS Plugins

```
Status: Pending
Decision Date: January 2026
```
**Context**

[DNS-PERSIST-01](https://letsencrypt.org/2026/02/18/dns-persist-01) is a new ACME challenge type that offers the same benefits as its sibling challenge DNS-01. Allowing for actions such as wildcard certificates and zero interaction with your HTTP server, but with no need to access DNS credentials after an initial setup step.

**Decision Drivers**

This improves the security of our users using a DNS based challenge by removing the need to keep DNS credentials sitting around.
It will allow Certbot to decrease our maintenance burden by offering an option that works with any DNS provider, instead of having to use a specific plugin for each DNS provider.

**Decision Outcome**

We want to offer the latest support for our users and are actively working on implementing this new challenge.

**Consequences and Concerns**

We have existing DNS plugins that we still have to consider. After period of evangelizing and evaluation of DNS-PERSIST-01 usage, we will be de-emphasizing support of our DNS plugins and recommending people switch over. We won't immediately remove support, but may consider rewriting the exiting once in a more condensed format. Like porting all plugins to Lexicon, since many already are written to support it.

**Links for Further Context**

- https://letsencrypt.org/2026/02/18/dns-persist-01
- https://github.com/certbot/certbot/issues/10333
- https://github.com/certbot/certbot/issues/10549
- https://github.com/certbot/certbot/pull/10633

**Roadmap**

- [ ] DNS-PERIST-01 Deployment
- [ ] Evangelizing period for users requesting new plugins: Like updating the Instructions Generator
- [ ] DNS Plugins de-emphasis and restructuring for leaner support
