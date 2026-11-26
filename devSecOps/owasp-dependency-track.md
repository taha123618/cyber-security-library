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

Use the official deployment guide. Protect the server and API keys, integrate
trusted SBOM producers, and tie each SBOM to an exact build artifact.



## Usage

Use the Dependency-Track interface to create a test project, submit an approved SBOM, and review component and policy findings. Confirm that the SBOM contains no data prohibited from upload.

## Command reference

| UI area | Purpose |
|---|---|
| Projects | Track an application or build component. |
| Components and vulnerabilities | Review SBOM-derived component risks. |
| Policies | Evaluate configured organizational policy. |

## Examples

In a test project, submit a non-sensitive SBOM and review the resulting component inventory and policy status. Record the SBOM version and project identity.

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
