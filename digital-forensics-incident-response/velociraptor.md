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

Follow the official deployment guide. Secure server/client communications,
restrict administrative access, define collection permissions, and test
artifacts against representative systems.



## Usage

Check the installed version before using it with case data:

```bash
velociraptor version
```

## Command reference

| Command | Purpose |
|---|---|
| `velociraptor version` | Print the installed version. |

## Examples

```bash
velociraptor version
```

Print the installed Velociraptor version and exit.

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
