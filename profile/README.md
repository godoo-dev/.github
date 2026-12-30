# Godoo

**Open-source SDKs and tools to automate, configure and operate Odoo.**

[![Odoo 18 and 19](https://img.shields.io/badge/Odoo-18%20%7C%2019-714B67)](#sdks)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/godoo-dev/godoo-ts)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/godoo-dev/godoo-py)
[![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)](https://github.com/godoo-dev/godoo-rclone)

Godoo works with **Odoo 18 and 19** through its external API, using the
permissions of the user you connect as.

## SDKs

| Project | What it does | Latest | CI |
| --- | --- | --- | --- |
| **[godoo&#8209;ts](https://github.com/godoo-dev/godoo-ts)** | TypeScript client, model introspection with type generation, and disposable Odoo test environments | [![@godoo-dev/client on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fclient?label=client&logo=npm)](https://www.npmjs.com/package/@godoo-dev/client)<br>[![@godoo-dev/introspection on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fintrospection?label=introspection&logo=npm)](https://www.npmjs.com/package/@godoo-dev/introspection)<br>[![@godoo-dev/testcontainers on npm](https://img.shields.io/npm/v/%40godoo-dev%2Ftestcontainers?label=testcontainers&logo=npm)](https://www.npmjs.com/package/@godoo-dev/testcontainers) | [![godoo-ts CI](https://github.com/godoo-dev/godoo-ts/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-ts/actions/workflows/ci.yml) |
| **[godoo&#8209;py](https://github.com/godoo-dev/godoo-py)** | The same foundations for async Python: client, introspection with Pydantic models, and test environments | [![godoo on PyPI](https://img.shields.io/pypi/v/godoo?label=godoo&logo=pypi&logoColor=white)](https://pypi.org/project/godoo/)<br>[![godoo-client on PyPI](https://img.shields.io/pypi/v/godoo-client?label=godoo-client&logo=pypi&logoColor=white)](https://pypi.org/project/godoo-client/) | [![godoo-py CI](https://github.com/godoo-dev/godoo-py/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-py/actions/workflows/test.yml) |

## Operations, governance and agent tools

| Project | What it does | Latest | CI |
| --- | --- | --- | --- |
| **[godoo-stateman](https://github.com/godoo-dev/godoo-stateman)** | Declare Odoo configuration in TypeScript, review the plan, apply it and detect drift | [![@godoo-dev/stateman on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fstateman?label=stateman&logo=npm)](https://www.npmjs.com/package/@godoo-dev/stateman) | [![godoo-stateman CI](https://github.com/godoo-dev/godoo-stateman/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-stateman/actions/workflows/test.yml) |
| **[godoo&#8209;mcp&#8209;server](https://github.com/godoo-dev/godoo-mcp-server)** | Give AI agents access to Odoo over MCP, within each user's own permissions | [![@godoo-dev/mcp-server on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fmcp-server?label=mcp-server&logo=npm)](https://www.npmjs.com/package/@godoo-dev/mcp-server)<br>[![Container image on GHCR](https://img.shields.io/github/v/release/godoo-dev/godoo-mcp-server?label=ghcr.io&logo=github)](https://github.com/godoo-dev/godoo-mcp-server/pkgs/container/godoo-mcp-server) | [![godoo-mcp-server CI](https://github.com/godoo-dev/godoo-mcp-server/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-mcp-server/actions/workflows/ci.yml) |
| **[godoo-sudo](https://github.com/godoo-dev/godoo-sudo)** | Issue and rotate Odoo RPC credentials for users, from TypeScript or Python | [![@godoo-dev/sudo on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fsudo?label=sudo&logo=npm)](https://www.npmjs.com/package/@godoo-dev/sudo)<br>[![godoo-sudo on PyPI](https://img.shields.io/pypi/v/godoo-sudo?label=godoo-sudo&logo=pypi&logoColor=white)](https://pypi.org/project/godoo-sudo/) | [![godoo-sudo CI](https://github.com/godoo-dev/godoo-sudo/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-sudo/actions/workflows/ci.yml) |
| **[godoo-attest](https://github.com/godoo-dev/godoo-attest)** | Test business agreements against a neutralized Odoo replica (tested on Odoo 18) | [![@godoo-dev/attest on npm](https://img.shields.io/npm/v/%40godoo-dev%2Fattest?label=attest&logo=npm)](https://www.npmjs.com/package/@godoo-dev/attest) | [![godoo-attest CI](https://github.com/godoo-dev/godoo-attest/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-attest/actions/workflows/ci.yml) |
| **[godoo-rclone](https://github.com/godoo-dev/godoo-rclone)** | Mount, copy and sync Odoo attachments and chatter with rclone | [![godoo-rclone release](https://img.shields.io/github/v/release/godoo-dev/godoo-rclone?label=godoo-rclone&logo=go&logoColor=white)](https://pkg.go.dev/github.com/godoo-dev/godoo-rclone) | [![godoo-rclone CI](https://github.com/godoo-dev/godoo-rclone/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/godoo-dev/godoo-rclone/actions/workflows/ci.yml) |

## Install

```sh
npm install @godoo-dev/client                 # TypeScript client
uv add godoo-client                           # Python client (3.14+)
npm install @godoo-dev/stateman               # declarative configuration
npm install -g @godoo-dev/mcp-server          # MCP server
npm install @godoo-dev/sudo                   # RPC credentials (Python: uv add godoo-sudo)
npm install @godoo-dev/attest                 # agreement tests
go get github.com/godoo-dev/godoo-rclone      # rclone backend
```

The MCP server also ships as a container image, `ghcr.io/godoo-dev/godoo-mcp-server`.
On PyPI, `godoo` only reserves the family name; install `godoo-client`,
[`godoo-introspection`](https://pypi.org/project/godoo-introspection/) or
[`godoo-testcontainers`](https://pypi.org/project/godoo-testcontainers/).

## Get involved

Bug reports and ideas are welcome: open an issue in the project's own
repository. Code is published to these repositories from a separate source, so
pull requests are closed automatically. Each project has its own documentation,
versions and license.
