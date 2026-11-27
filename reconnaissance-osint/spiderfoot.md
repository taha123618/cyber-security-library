# SpiderFoot

## Purpose

SpiderFoot automates OSINT collection and correlation across public sources
and configured APIs. Its modules can produce relationship graphs and
investigation reports.

## Overview

SpiderFoot runs selected modules that query public sources and configured
APIs, then links observations into a scan graph. Results depend on enabled
modules, credentials, and source quotas.

## Use cases

- External exposure discovery for organization-owned assets.
- Threat-intelligence enrichment during an investigation.
- Repeatable, documented OSINT collection.

## Installation

SpiderFoot can be run from its official source release or a supported
container deployment. Follow the repository's current Python requirements
for Linux, macOS, or Windows/WSL; versions and dependency steps vary by
release. After preparing the supported environment, the source checkout
provides a local web service. Keep it bound to localhost unless an
authenticated, TLS-protected deployment is explicitly approved. Configure
API keys in the application settings and protect its database.

Use the official installation guide rather than copying an old Python
dependency set into a current environment. For a container deployment,
verify the image source and configuration, and do not publish the service
port to an untrusted network.

## Usage

For a source installation, start the web interface using the command and
options documented by the checked-out release; the local listener is
typically accessed through a browser. Create a scan for an organization-owned
domain or designated lab asset. Review the selected modules and data
sources before starting; keep modules that probe targets or interact with
external systems disabled unless explicitly approved.

## Command reference

| UI area | Purpose |
|---|---|
| Scan configuration | Set the approved target, scan type, modules, and data sources. |
| Module settings | Review provider credentials, quotas, and collection behavior. |
| Scan results | Review observations, source, confidence, and timestamp. |
| Graph / browse | Explore relationships while checking each observation's provenance. |
| Export | Produce a scoped report for approved case storage. |

## Examples

In a test deployment, configure an owned test domain and enable only
approved passive modules. Start the scan from the UI, then open a result and
record the source, collection time, and confidence before adding it to an
asset inventory. The graph visualizes relationships found by the enabled
sources; it does not verify reachability or authorize follow-on testing.

## Recommended workflow

1. Select a target identifier that the organization owns and review which modules will query external sources.
2. Disable modules that exceed scope or terms, and configure API keys through the application's protected settings.
3. Review source provenance and confidence for each finding; deduplicate before comparing with the asset inventory.
4. Export a scoped report, protect it as sensitive reconnaissance data, and verify discoveries with asset owners.

## Requirements and dependencies

Requires the supported Python/runtime dependencies or a container runtime,
local storage for its database, and network access to selected data sources.
Some modules require API credentials or paid accounts. Restrict server
access and treat scan databases as sensitive.

## Limitations and troubleshooting

Results can be stale, incomplete, duplicated, or incorrectly attributed.
Module availability, API quotas, collection time, and source terms affect
coverage. Some modules make active requests or disclose searched identifiers
to third parties. Correlate observations with authoritative inventory; do
not enable active modules or broaden scope merely to fill data gaps.

## Additional resources

- [SpiderFoot repository](https://github.com/smicallef/spiderfoot)

## Safety and data handling

Confirm the organization's scope before collection. Reports can include
personal, infrastructure, and third-party data; apply access and retention
controls.
