![Godoo — The only safe way to give agents access to your Odoo](./hero.svg)

<p align="center">
  <a href="#foundations"><img alt="Odoo 18 and 19" height="20" src="https://img.shields.io/badge/Odoo-18%20%7C%2019-714B67?style=flat"></a>
  <a href="https://github.com/godoo-dev/godoo-ts"><img alt="TypeScript" height="20" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&amp;logo=typescript&amp;logoColor=white"></a>
  <a href="https://github.com/godoo-dev/godoo-py"><img alt="Python" height="20" src="https://img.shields.io/badge/Python-3776AB?style=flat&amp;logo=python&amp;logoColor=white"></a>
  <a href="https://github.com/godoo-dev/godoo-rclone"><img alt="Go" height="20" src="https://img.shields.io/badge/Go-00ADD8?style=flat&amp;logo=go&amp;logoColor=white"></a>
</p>

## Agentic use

**Godoo is the only responsible way to give AI agents access to your ERP.**
An agent that can write to Odoo can post an invoice, move stock or change a
price. Godoo lets you prove a workflow against real Odoo behavior before an
agent runs it on live data.

- **Agent behavior is evaluated and verified.** Write down what a workflow must
  do, and what each role must be refused, as an executable business agreement.
  [`godoo-attest`](https://github.com/godoo-dev/godoo-attest) runs it against a neutralized replica of
  your Odoo, through the real business logic and access rules, before an agent
  touches production.
- **Guidance, documentation and claims are verified in CI.** We turn claims
  about how Odoo behaves into executable checks and run them against real,
  disposable Odoo 18 and 19 instances, for the versions each claim covers. The
  MCP server's guidance workflows are tested end to end on both versions.
- **Access is per user and auditable.** [`godoo-mcp-server`](https://github.com/godoo-dev/godoo-mcp-server)
  acts only within each user's own Odoo permissions.
  [`godoo-sudo`](https://github.com/godoo-dev/godoo-sudo) issues short-lived, revocable credentials and
  records each issuance in Odoo's logs.

## Unique to Godoo

| Project | What it does | Latest&nbsp;version | Main&nbsp;branch&nbsp;CI |
| --- | --- | --- | --- |
| **[godoo&#8209;attest](https://github.com/godoo-dev/godoo-attest)** | Business agreement tests (on Odoo 18) | [![@godoo-dev/attest on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fattest?label=npm&style=flat)](https://www.npmjs.com/package/@godoo-dev/attest) | [![godoo-attest CI](https://github.com/godoo-dev/godoo-attest/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-attest/actions/workflows/ci.yml) |
| **[godoo&#8209;stateman](https://github.com/godoo-dev/godoo-stateman)** | Odoo configuration as code | [![@godoo-dev/stateman on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fstateman?label=npm&style=flat)](https://www.npmjs.com/package/@godoo-dev/stateman) | [![godoo-stateman CI](https://github.com/godoo-dev/godoo-stateman/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-stateman/actions/workflows/test.yml) |
| **[godoo&#8209;rclone](https://github.com/godoo-dev/godoo-rclone)** | Odoo attachments and chatter through rclone | [![godoo-rclone release](https://img.shields.io/github/v/release/godoo-dev/godoo-rclone?label=Go&style=flat)](https://pkg.go.dev/github.com/godoo-dev/godoo-rclone) | [![godoo-rclone CI](https://github.com/godoo-dev/godoo-rclone/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-rclone/actions/workflows/ci.yml) |

## MCP server for AI agents

| Project | What it does | Latest&nbsp;version | Main&nbsp;branch&nbsp;CI |
| --- | --- | --- | --- |
| **[godoo&#8209;mcp&#8209;server](https://github.com/godoo-dev/godoo-mcp-server)** | Odoo access for AI agents over MCP | [![@godoo-dev/mcp-server on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fmcp-server?label=npm&style=flat)](https://www.npmjs.com/package/@godoo-dev/mcp-server)<br>[![Container image on GHCR](https://img.shields.io/github/v/release/godoo-dev/godoo-mcp-server?label=ghcr.io&style=flat)](https://github.com/godoo-dev/godoo-mcp-server/pkgs/container/godoo-mcp-server) | [![godoo-mcp-server CI](https://github.com/godoo-dev/godoo-mcp-server/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-mcp-server/actions/workflows/ci.yml) |

## Foundations

Build your own agents, integrations and tests. Both SDKs work with
**Odoo 18 and 19** through its external API, using the permissions of the user
you connect as.

| Project | What it does | Latest&nbsp;version | Main&nbsp;branch&nbsp;CI |
| --- | --- | --- | --- |
| **[godoo&#8209;ts](https://github.com/godoo-dev/godoo-ts)** | TypeScript client | [![@godoo-dev/client on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fclient?label=npm&style=flat)](https://www.npmjs.com/package/@godoo-dev/client) | [![godoo-ts CI](https://github.com/godoo-dev/godoo-ts/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-ts/actions/workflows/ci.yml) |
|  | Model introspection and type generation | [![@godoo-dev/introspection on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fintrospection?label=npm&style=flat)](https://www.npmjs.com/package/@godoo-dev/introspection) |  |
|  | Disposable Odoo test environments | [![@godoo-dev/testcontainers on npm](https://img.shields.io/npm/v/%40godoo-dev%2Ftestcontainers?label=npm&style=flat)](https://www.npmjs.com/package/@godoo-dev/testcontainers) |  |
| **[godoo&#8209;py](https://github.com/godoo-dev/godoo-py)** | Async Python client | [![godoo-client on PyPI](https://img.shields.io/pypi/v/godoo-client?label=PyPI&style=flat)](https://pypi.org/project/godoo-client/) | [![godoo-py CI](https://github.com/godoo-dev/godoo-py/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-py/actions/workflows/test.yml) |
|  | Model introspection with Pydantic models | [![godoo-introspection on PyPI](https://img.shields.io/pypi/v/godoo-introspection?label=PyPI&style=flat)](https://pypi.org/project/godoo-introspection/) |  |
|  | Disposable Odoo test environments | [![godoo-testcontainers on PyPI](https://img.shields.io/pypi/v/godoo-testcontainers?label=PyPI&style=flat)](https://pypi.org/project/godoo-testcontainers/) |  |
| **[godoo&#8209;sudo](https://github.com/godoo-dev/godoo-sudo)** | Short-lived RPC credentials per user | [![@godoo-dev/sudo on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fsudo?label=npm&style=flat)](https://www.npmjs.com/package/@godoo-dev/sudo)<br>[![godoo-sudo on PyPI](https://img.shields.io/pypi/v/godoo-sudo?label=PyPI&style=flat)](https://pypi.org/project/godoo-sudo/) | [![godoo-sudo CI](https://github.com/godoo-dev/godoo-sudo/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-sudo/actions/workflows/ci.yml) |

## Get involved

Bug reports and ideas are welcome: open an issue in the project's own
repository. Code is published to these repositories from a separate source, so
pull requests are closed automatically. Each project has its own documentation,
versions and license.

---

<p align="center">
  Made by <a href="https://www.lachispa.dev">lachispa.dev</a> (<a href="https://github.com/chispa-sideral">@chispa-sideral</a>)
  and <a href="https://marcfargas.com">marcfargas.com</a> (<a href="https://github.com/marcfargas">@marcfargas</a>)
</p>
