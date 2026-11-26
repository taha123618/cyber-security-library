# Velociraptor

## Purpose

Velociraptor is an endpoint visibility and digital forensics platform for
authorized collection, query, and incident-response workflows.

## Overview

Velociraptor uses a server/client model for endpoint visibility and
collection. VQL artifacts define queries and collection behavior; review
artifact source, parameters, and resource limits before deployment.

## Use cases

- Conduct scoped endpoint triage across an approved fleet.
- Collect selected artifacts for incident investigation.
- Deploy repeatable queries and response artifacts under change control.

## Installation

Velociraptor is distributed as a binary for supported operating systems. The
official deployment guide recommends Linux for production servers; Windows,
macOS, and Linux binaries are available for supported endpoints. Download the
release matching the operating system and CPU architecture from the official
site, verify its published checksum or signature, and pin the version used by
the server and clients.

For an evaluation, prepare a dedicated Linux host and use the official
quickstart to generate a test configuration. The interactive configuration
wizard creates deployment-specific keys and settings; protect the generated
files as secrets. Do not expose a test server using basic authentication to
the public internet. Production deployments should follow the current
authentication, TLS, firewall, and client-packaging guidance in the official
deployment documentation.



## Usage

The same binary can perform server, client, and administrative tasks. Start
by checking its version and command help. For a test deployment, generate a
configuration interactively, then follow the official guide to install the
server, create a client package, and connect only designated lab endpoints.
In the administrative interface, select a reviewed artifact, scope it to
approved clients, set collection parameters and limits, and inspect results
before exporting them.

```bash
velociraptor version
velociraptor --help
```

## Command reference

| Command | Purpose |
|---|---|
| `velociraptor version` | Print the installed version. |
| `velociraptor --help` | List available top-level commands and options. |
| `velociraptor config generate -i` | Open the interactive configuration wizard for a new deployment. |

## Examples

```bash
velociraptor version
velociraptor config generate -i
```

The first command prints the version and exits. The second starts an
interactive setup wizard; it does not collect endpoint data by itself. Use
it only in a dedicated test environment, store the generated configuration
securely, and complete server/client installation by following the
release-matched quickstart. Do not reuse example configurations or keys
across deployments.

## Recommended workflow

1. Confirm endpoint IDs, collection artifacts, and the incident authority before scheduling any collection.
2. Use a reviewed, time-bounded collection with a dedicated role; test the artifact on a lab endpoint first.
3. Monitor endpoint impact and collection status, stopping if scope or system health deviates from plan.
4. Hash and restrict collected data, correlate it with other evidence, and remove temporary access under the response plan.

## Requirements and dependencies

Velociraptor requires a server deployment and compatible endpoint clients.
Review the official server/client version matrix, TLS setup, certificate
management, storage, and role-based access before deployment. Use a test
environment before enrolling production endpoints.

## Limitations and troubleshooting

Coverage depends on endpoint connectivity, client version, permissions,
artifact definition, and collection limits. Broad hunts can affect endpoint
and server performance, and collected results may contain sensitive data.
Review artifact code and resource impact before deployment; preserve query
and collection logs with the case.

## Additional resources

- [Velociraptor documentation](https://docs.velociraptor.app/)

## Safety and data handling

Endpoint collection can expose sensitive user and system data. Minimize
collection, document scope, and apply retention and access controls.
