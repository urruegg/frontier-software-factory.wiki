# Frontier Software Factory wiki

- **Version:** 1.0
- **Date:** 2026-12-14
- **Author:** Frontier Software Factory maintainers
- **Status:** Published native Wiki mirror; canonical source remains in the repository
- **Scope:** Wiki landing page and first-use journey for M1
- **References:** [Documentation design](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/docs/specs/2026-12-14-envisioning-to-factory-documentation-design.md), [M1 receiver ADR](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/docs/adr/0001-m1-receiver-decisions.md), [intake contract](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/docs/intake/README.md)

[Wiki home](https://github.com/urruegg/frontier-software-factory/wiki/Home) · [Overview](https://github.com/urruegg/frontier-software-factory/wiki/Overview) · [Setup](https://github.com/urruegg/frontier-software-factory/wiki/Setup) · [Handover](https://github.com/urruegg/frontier-software-factory/wiki/Handover)

## Choose your journey

| Reader | Start here |
|---|---|
| Customer or solution owner | [Overview](https://github.com/urruegg/frontier-software-factory/wiki/Overview) |
| Maintainer creating a repository | [Set up](https://github.com/urruegg/frontier-software-factory/wiki/Setup) |
| Engineer receiving Envisioning output | [Handover](https://github.com/urruegg/frontier-software-factory/wiki/Handover) |
| Reviewer checking the exact contract | [Intake authority](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/docs/intake/README.md) |

The current end-to-end route is:

```text
Frontier Envisioning outcome
  -> reviewed Requirements Package revision
  -> choose a destination and use this template
  -> unchanged RP files in an intake pull request
  -> M1 receiver validation
  -> human Triage decision
  -> later approved engineering specification and test-first plan
```

Only the Requirements Package (RP) crosses from Envisioning into engineering.
M1 validates that supplied input offline. It does not create work, accept a
baseline, approve implementation, persist or emit a Capability Baseline,
release software, or prove live host or tenant behaviour.

## Status and authority

The repository and linked product authorities distinguish implemented checks
from future work:

- **Implemented:** locked v2.0.0 schema checks, deterministic projection,
  receipt and attachment inventory checks, reference and sign-off checks,
  immutability checks against an explicit base ref, fixed diagnostics, and an
  acceptance-coverage report.
- **Validation only:** a supplied Capability Baseline fixture can be checked
  for compatibility against a package. It is neither saved nor emitted.
- **Future or separate:** human Triage, Gate Spec, Work Package issue creation,
  implementation, independent Capability Baseline production, host validation
  and release.

The [root product page](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/README.md), [documentation index](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/docs/README.md),
[engineering onboarding](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/docs/engineering/onboarding.md) and
[intake contract](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/docs/intake/README.md) are product-authority routes. M1 behaviour
and the byte-preserving file map in this wiki are subordinate to the intake
contract and [M1 design](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/docs/specs/2026-12-13-m1-compatible-receiver-design.md).

## Canonical source and native Wiki mirror

These seven repository pages are the canonical wiki source. This native GitHub
Wiki is a published mirror tied to an exact repository commit, with adapted
Wiki links, sidebar/footer navigation and verified rendered pages. Changes are
published through the reviewed mirror process; the repository remains
authoritative.

Next: [Understand the Factory](https://github.com/urruegg/frontier-software-factory/wiki/Overview)

---

Source: [reviewed repository document](https://github.com/urruegg/frontier-software-factory/blob/6dfc33126b872c72c9e43862cf2e4a1fd134f19a/docs/wiki/README.md) at [`6dfc331`](https://github.com/urruegg/frontier-software-factory/commit/6dfc33126b872c72c9e43862cf2e4a1fd134f19a). Published as a documentation mirror on 14 December 2026. Authored content and example commands are unchanged; Wiki navigation is adapted.
