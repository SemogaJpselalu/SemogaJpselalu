# WAHYUDI — Security Researcher

Bug bounty hunter focused on web, API, SDK, and smart-contract tooling security. I report with reproducible proof-of-concept, honest severity, and clear remediation.

## Verified upstream credit

### Neo DevPack — Storage.Find ValuesOnly integer-cast fix
- Reported by **@SemogaJpselalu**
- Fix merged upstream: [neo-project/neo-devpack-dotnet PR #2516](https://github.com/neo-project/neo-devpack-dotnet/pull/2516)
- Issue: VM byte strings yielded by `Storage.Find` with `FindOptions.ValuesOnly` could not be converted before the existing integer range guard when values were stored as integers.
- Result: maintainer fix merged into `master-n3`, with runtime regression test and updated generated contract artifact. The merged commit credits the report: "Reported by @SemogaJpselalu."

## Recent responsible disclosures (under triage)

- Conflux bug bounty: 4 private vulnerability reports submitted December 2026 (Confura filter API, Go SDK PoS BLS verification, Confura trace RPC, Python SDK forced_chain_id), all in triage with reporter credit accepted.
- SendX: SSRF report confirmed valid, fix released to production, $250 reward confirmed by the vendor.
- Komoju via YesWeHack: cross-merchant payment exposure, CVSS 7.5 High, under review.

## What I do

- Web/API access-control, CSRF, SSRF, paywall/allowlist bypass
- SDK signing, chain/network isolation, key handling, proof verification
- Reproducible PoC with negative controls, one root cause per report

## Contact

- GitHub: @SemogaJpselalu
- PayPal: paypal.me/WAHYUDIA432
