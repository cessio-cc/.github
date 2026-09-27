# Security Policy

Cessio moves real assets on Canton Network. If you find a vulnerability, we want to
hear about it before anyone else does.

## Reporting a vulnerability

Email **[support@cessio.cc](mailto:support@cessio.cc)** with `[SECURITY]` in the subject.

Please include what you found, how to reproduce it, and what an attacker could do with
it. If a proof of concept touches live funds, describe it rather than running it — we
can reproduce it on an isolated party.

Do not open a public issue for a security report.

We aim to acknowledge within 3 business days and to keep you updated while we work on a
fix. We will credit you in the fix announcement unless you prefer otherwise.

## Scope

This policy covers every repository in this organization and both live deployments:

- MainNet: `cessio.cc`, `app.cessio.cc`, `api.cessio.cc`, `docs.cessio.cc`
- DevNet sandbox: `devnet.cessio.cc`, `app.devnet.cessio.cc`, `api.devnet.cessio.cc`,
  `docs.devnet.cessio.cc`

Prefer the DevNet sandbox for any testing that sends transactions.

Out of scope: the Canton Network protocol and network infrastructure we do not operate
(validators, registries and wallets run by others), denial-of-service testing against
the live deployments, and findings that require a compromised device or browser
extension.

## Status

Cessio is live on Canton **MainNet** and moves real assets. It has not been externally
audited. Treat it accordingly.
