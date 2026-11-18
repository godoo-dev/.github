# Godoo

**Make Odoo easier to automate, configure and understand.**

Godoo brings together TypeScript and Python libraries, declarative configuration,
operational tools for agents, and verifiable Odoo knowledge. The projects share
useful foundations while keeping independent versions and release cycles.

## The portfolio

| Project | What it does | Distribution |
| --- | --- | --- |
| [TypeScript libraries](https://github.com/godoo-dev/godoo-ts) | Odoo client, model introspection and disposable Odoo test environments | [`@godoo-dev/client`](https://www.npmjs.com/package/@godoo-dev/client), [`@godoo-dev/introspection`](https://www.npmjs.com/package/@godoo-dev/introspection), [`@godoo-dev/testcontainers`](https://www.npmjs.com/package/@godoo-dev/testcontainers) |
| [Python libraries](https://github.com/godoo-dev/godoo-py) | Language-native client, introspection and disposable Odoo test environments | [`godoo`](https://pypi.org/project/godoo/), [`godoo-client`](https://pypi.org/project/godoo-client/), [`godoo-introspection`](https://pypi.org/project/godoo-introspection/), [`godoo-testcontainers`](https://pypi.org/project/godoo-testcontainers/) |
| [Stateman](https://github.com/godoo-dev/godoo-stateman) | Compose desired configuration, review a plan, apply changes and detect drift | [`@godoo-dev/stateman`](https://www.npmjs.com/package/@godoo-dev/stateman) |
| [Operational MCP server](https://github.com/godoo-dev/godoo-mcp-server) | Agent access to Odoo through each user's permissions | [`godoo-mcp-server`](https://pypi.org/project/godoo-mcp-server/) |
| Odoo Atlas | Godoo's Odoo-compatibility validator: checks Odoo facts against disposable Odoo instances | Private, internal |
| Godoo Proxy | Hosted OAuth/SSO gateway for per-user operational Odoo access | Private product in development |

Each repository owns its issues, documentation, verification, engineering and
releases. Start with its README and agent guidance; use its GitHub issues for
project requests and technical questions. Private repositories keep their work
private. This profile is the shared family map, not a central engineering backlog.

## How the projects fit together

```mermaid
flowchart TD
    TS[TypeScript libraries] --> S[Stateman]
    PY[Python libraries] --> M[Operational MCP server]
    TS -. verification suppliers .-> A[Odoo Atlas]
    PY -. verification suppliers .-> A
    G[Godoo Proxy] -. planned operational access .-> M
    S --> O[Odoo]
    M --> O
    A -. verified Odoo knowledge .-> K[Project docs and guidance]
```

Atlas is internal: it verifies what Godoo knows about Odoo, and that knowledge
reaches users through each project's own documentation and guidance. The
operational MCP server lets agents work with an Odoo instance.
Proxy's complete SSO-to-Odoo flow remains in development.

## Verification and releases

**Odoo 18 is the supported baseline.** Later majors need explicit qualification
after the same candidate passes 18. Odoo 17 is outside active support.

Every maintained product repository exposes a native check entrypoint and an authoritative
CI result named `required`. Package checks install built tarballs or wheels in
isolated consumers. Applicable integration checks run against disposable Odoo
instances and record the observed server version. Atlas checks its Odoo facts
against disposable Odoo instances; Proxy checks its gateway foundation
through an isolated HTTP process.

Each project owns its release scope, versions, changelog and native publisher.
Cross-project release selections preserve the consuming project's requirements
and acceptance; they do not create a shared release gate. Package release workflows validate the candidate and
promote the tested archive bytes. Image publication has its own verification and
recovery requirements. A successful CI run is distinct from a
published release, deployed service or application acceptance.

| Public project | CI |
| --- | --- |
| TypeScript | [![TypeScript CI](https://github.com/godoo-dev/godoo-ts/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-ts/actions/workflows/ci.yml) |
| Python | [![Python CI](https://github.com/godoo-dev/godoo-py/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-py/actions/workflows/test.yml) |
| Stateman | [![Stateman CI](https://github.com/godoo-dev/godoo-stateman/actions/workflows/test.yml/badge.svg?branch=develop)](https://github.com/godoo-dev/godoo-stateman/actions/workflows/test.yml) |
| Operational MCP | [![MCP CI](https://github.com/godoo-dev/godoo-mcp-server/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/godoo-dev/godoo-mcp-server/actions/workflows/ci.yml) |

## Recent work

- Published [Stateman **0.1.0**](https://github.com/godoo-dev/godoo-stateman/releases/tag/v0.1.0), the standalone TypeScript declarative configuration package.
- Released TypeScript client **0.7.0**, introspection **0.2.3** and testcontainers **0.2.0** through [godoo-ts releases](https://github.com/godoo-dev/godoo-ts/releases).
- Released the coordinated [Python **0.3.0** packages](https://github.com/godoo-dev/godoo-py/releases/tag/v0.3.0).
- Adopted an Odoo 18 baseline and consistent required CI checks across the portfolio.
- Added isolated package-consumer checks and hosted verification of tested release artifacts.
- Strengthened Stateman's reviewed plans, dependency ordering, recovery and fixture workflows.
- Made Atlas Godoo's internal Odoo-compatibility validator; verified knowledge now ships with each project.

See each public repository's changelog and releases for shipped changes and its
verification guide for the checks and their limits.

## Getting started

Choose the [TypeScript](https://github.com/godoo-dev/godoo-ts) or
[Python](https://github.com/godoo-dev/godoo-py) libraries for application code,
[Stateman](https://github.com/godoo-dev/godoo-stateman) for declarative configuration,
or the [MCP server](https://github.com/godoo-dev/godoo-mcp-server) for operational
agent access. Follow the selected project's requirements, examples and license.
