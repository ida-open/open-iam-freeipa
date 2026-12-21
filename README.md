# Open IAM FreeIPA Adapter

**Language:** [Deutsch](README.de.md)

**Project status:** Specification phase (draft). No runnable adapter implementation yet.

## What is Open IAM FreeIPA Adapter?

Open IAM FreeIPA Adapter is a planned, independently publishable extension for
[Open IAM](https://github.com/ida-open/open-iam). It is intended to provision
user accounts and direct group memberships as well as HBAC rules, Sudo rules,
hosts, and Kerberos service principals in [FreeIPA](https://www.freeipa.org/).
The library is intended to implement the public `ProvisioningTarget` target
contract without its own runtime or database and without changes to the Open
IAM core.

## What can I do today?

- Review the draft [requirements specification](spec/lastenheft.md), [technical specification](spec/specification.md), and [architecture](spec/architecture.md).
- Invoke the existing harness tools through the root Makefile.

```bash
make help
make gates
```

A runnable implementation, a real FreeIPA test instance, and published
artifacts have not yet been demonstrated.

## Why Open IAM FreeIPA Adapter?

FreeIPA manages Linux accounts, hosts, Kerberos services, and access policies.
Open IAM is intended to implement and verify approved desired states
automatically. Independent releases decouple the connector from the core.

## Core principle

Open IAM defines the desired state, approvals, adoption, and verification. The
adapter is intended to implement only the approved target specification and
report the actual state back.

```mermaid
flowchart LR
    I[Open IAM] -->|ProvisioningTarget| A[FreeIPA Adapter]
    A -->|HTTPS JSON-RPC| F[FreeIPA]
    F -->|Actual state| A
    A -->|Result| I
```

The initial functional scope comprises all 15 object classes: `user`, `group`,
`host`, `hostgroup`, `service`, `hbacrule`, `hbacsvc`, `hbacsvcgroup`,
`sudorule`, `sudocmd`, `sudocmdgroup`, `netgroup`, `role`, `privilege`, and
`permission`. Administrative delegation is an equal part of provisioning.
Release is intended only after port compatibility, protection boundaries, and
the effective rights of all classes have been demonstrated.

Physical deletion, password assignment, host enrollment, and keytab output are
outside the scope.

## What makes it trustworthy?

- **Process:** [AGENTS.md](AGENTS.md) (hard rules), [Harness](harness/README.md) (source precedence, gates).
- **Contracts:** [Requirements specification](spec/lastenheft.md) (`LH-*` IDs with acceptance criteria), [technical specification](spec/specification.md), and [architecture](spec/architecture.md).
- **Gates:** `make gates` includes `environment-check`, `baseline-verify`, and `docs-check-host`. Adapter-specific code and test gates are still pending.
- **Auditability:** Decisions are to be recorded in [docs/plan/adr/](docs/plan/adr/), planning in [docs/plan/planning/](docs/plan/planning/). The ADR directory is not yet populated; the [roadmap](docs/plan/planning/in-progress/roadmap.md) is the entry point for further planning.
- **Testability:** Port-contract tests, HTTP test doubles, and integration tests against a real FreeIPA instance are planned.
- **License:** The repository is available under the [MIT license](LICENSE). FreeIPA remains a separately operated system.
- **Interface:** The native JSON-RPC API is the candidate interface; direct LDAP writes are excluded.

API reference: <https://freeipa.readthedocs.io/en/latest/api/commands.html>.
