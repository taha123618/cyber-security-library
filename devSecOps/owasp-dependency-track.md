# OWASP Dependency-Track

## Purpose

OWASP Dependency-Track consumes Software Bills of Materials (SBOMs) and
monitors component risk across applications and releases.

## Overview

Dependency-Track tracks component inventories from SBOM uploads over time.
Project versions and vulnerability feeds let teams compare component risk
across builds and releases.

## Use cases

- Track open-source component risk over an application's lifecycle.
- Correlate SBOMs with vulnerability and policy data.
- Provide teams with ongoing software supply-chain visibility.

## Installation

Dependency-Track is a server application with self-managed and hosted
deployment options. For self-managed use, follow the official deployment
guide for the selected release and supported container or Kubernetes
deployment. A typical deployment includes the Dependency-Track API server,
web frontend, and a supported PostgreSQL database; check the current
compatibility matrix and sizing guidance before rollout. Configure TLS,
authentication, backups, storage, and upgrade procedures before importing
production SBOMs.

Protect administrator accounts and API keys, create scoped automation
identities, integrate trusted SBOM producers, and tie each SBOM to an exact
build artifact. Use a test project and non-sensitive SBOM to verify
processing before connecting CI.



## Usage

Use the web interface to create a project and version that map to a build.
Submit a supported CycloneDX SBOM through the project upload workflow or a
scoped API integration, then wait for analysis to complete before reviewing
components, vulnerabilities, and policy violations. Confirm that the SBOM
contains no data prohibited from upload.

## Command reference

| UI area | Purpose |
|---|---|
| Projects | Track an application or product across explicit versions. |
| Components | Review SBOM-derived package identities and component metadata. |
| Vulnerabilities | Review component advisories, analysis status, and affected versions. |
| Policies | Evaluate configured organizational policy against the inventory. |
| Portfolio / metrics | Compare risk and component trends across projects. |
| API keys | Create and rotate scoped keys for automation. |

## Examples

In a test project, submit a non-sensitive CycloneDX SBOM generated from a
sample build. Confirm that Dependency-Track associates it with the intended
project version, wait for the analysis status to complete, then review the
component inventory and policy status. Record the SBOM digest, project
identity, and server version. A missing component can indicate an incomplete
SBOM or unresolved package identifier, not necessarily a platform failure.

## Recommended workflow

1. Create a project and version that maps unambiguously to the application build or release.
2. Generate an SBOM from that exact artifact and upload it using a project-scoped API key.
3. Confirm component matching, policy evaluation, and analysis completion before interpreting counts.
4. Reconcile stale project versions and compare later SBOMs for component changes; restrict access because inventories disclose product composition.

## Requirements and dependencies

Dependency-Track runs as a server and requires the supported Java/runtime,
database, and storage components for the selected deployment. CI producers
need an approved SBOM format and scoped API key. Keep server secrets, SBOMs,
and component reports access-controlled.

## Limitations and troubleshooting

Analysis depends on SBOM completeness, component identity resolution,
vulnerability-feed freshness, and policy configuration. It does not inspect
runtime behavior or prove a vulnerable component is reachable. Keep project
versions tied to build identifiers and review duplicate or stale SBOM uploads.

## Additional resources

- [Dependency-Track documentation](https://docs.dependencytrack.org/)

## Safety and data handling

SBOMs reveal component and product details. Restrict access and retention in
accordance with the organization's software disclosure policy.
