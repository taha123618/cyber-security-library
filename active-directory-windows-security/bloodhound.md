# BloodHound Community Edition

## Purpose

BloodHound models identity and authorization relationships as a graph to help
teams understand how excessive permissions and relationships may create risk.
Community Edition includes collection, analysis, and visualization workflows.

## Overview

BloodHound represents collected identity relationships as a graph that
analysts can query and visualize. The graph is only as current and complete as
the dataset imported into the deployment.

## Use cases

- Review Active Directory or supported identity environments for risky access
  paths.
- Prioritize least-privilege remediation with identity owners.
- Compare authorized assessment results over time.

## Installation

BloodHound Community Edition is a server application rather than a standalone
analyst CLI. Use the official deployment guide for its supported Docker
Compose or hosted deployment path. For a self-managed evaluation, install
Docker Engine and the Compose plugin on a dedicated Linux host, retrieve the
release-matched deployment files from the official source, and follow the
maintainer's setup steps. Do not copy deployment manifests from an
unverified source.

Before importing real directory data, configure TLS or a private access
boundary, unique administrator credentials, backups, and access controls.
Match the BloodHound server release with the compatible SharpHound collector
and review release notes before upgrading either component.



## Usage

Use the web interface to import an authorized collector dataset and confirm
its collection time, source domain, and collector version. Start with a
specific defensive question (for example, whether a privileged group has
unexpected membership), inspect the graph evidence behind any suggested
relationship, and verify it against current directory records. Treat graph
paths as hypotheses: the graph does not prove that a path is exploitable or
that a user actually exercised it.

## Command reference

| UI area | Purpose |
|---|---|
| Data import | Load a collector dataset approved for this review. |
| Search and analysis | Explore relationships and validate hypotheses. |
| Export and administration | Manage sensitive graph data and access. |

## Examples

In an isolated lab, import a sample dataset and select a known test account.
Inspect one documented membership relationship, open its underlying edge
details, and compare the result with the lab directory. Record the dataset
timestamp and server/collector versions. This workflow analyzes imported data
only; it does not collect new directory data or change the directory.

## Recommended workflow

1. Import an approved, time-bounded directory collection and confirm its timestamp and domain metadata.
2. Review high-impact relationships and attack-path assumptions with identity owners; treat graph paths as hypotheses, not proof of compromise.
3. Map each validated path to its underlying group, ACL, or delegated permission.
4. Track least-privilege changes and compare a later collection to confirm the path was removed.

## Requirements and dependencies

BloodHound Community Edition requires the supported server components and
database described in its deployment guide. Collection data must be generated
by a compatible SharpHound release for the target identity environment.
Import and analysis permissions should be restricted to the approved team.

## Limitations and troubleshooting

Analysis depends on collector coverage, directory topology, collection
identity permissions, and matching BloodHound/SharpHound versions. The graph
shows possible relationships, not proof that every path is exploitable or
active. Validate path edges with identity owners and current directory data;
do not increase collection privileges just to populate more graph data.

## Additional resources

- [BloodHound documentation](https://bloodhound.specterops.io/)

## Safety and data handling

Identity graphs are sensitive security data. Limit collection to the approved
scope and apply access, retention, and deletion controls.
