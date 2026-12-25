# WAHYUDI — Security Researcher

Bug bounty hunter focused on web, API, SDK, and smart-contract tooling security. I report with reproducible proof-of-concept, honest severity, and clear remediation.

## Verified findings & upstream credit

### Neo DevPack — Storage.Find ValuesOnly integer-cast fix
- Reported by **@SemogaJpselalu**
- Fix merged upstream: [neo-project/neo-devpack-dotnet PR #2516](https://github.com/neo-project/neo-devpack-dotnet/pull/2516)
- Issue: VM byte strings yielded by `Storage.Find` with `FindOptions.ValuesOnly` could not be converted before the existing integer range guard when values were stored as integers.
- Result: maintainer fix merged into `master-n3`, with runtime regression test and updated generated contract artifact. The merged commit credits the report: "Reported by @SemogaJpselalu."

### PayVerge — staff PIN authorization bypass on bill void/adjust
- Advisory: [GHSA-w865-9hcf-37g6](https://github.com/stdevMac/payverge/security/advisories/GHSA-w865-9hcf-37g6)
- Issue: staff without an enrolled PIN could void or adjust bill items without a manager PIN.
- Result: confirmed valid by the maintainer, fixed in version 1.3.0, and credited to **@SemogaJpselalu** as finder in the published advisory.

### SendX — SSRF, $250 reward paid
- SSRF report confirmed valid and fix released to production.
- $250 bug bounty reward paid by the vendor on 22 December 2026.

## Responsible disclosures under review

- Komoju via YesWeHack: cross-merchant payment exposure, CVSS 7.5 High, under review.
- Conflux bug bounty: 4 private vulnerability reports submitted December 2026; 3 were closed as duplicates of earlier reports, and 1 remains in triage.

## What I do

- Web/API access-control, CSRF, SSRF, paywall/allowlist bypass
- SDK signing, chain/network isolation, key handling, proof verification
- Reproducible PoC with negative controls, one root cause per report

## Contact

- GitHub: @SemogaJpselalu
- PayPal: paypal.me/WAHYUDIA432
