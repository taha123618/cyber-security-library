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

Follow the official deployment guide. Use a dedicated test or approved
environment, restrict access to the application, and protect imported
directory data.



## Usage

Use the BloodHound interface to import an authorized collector dataset, confirm its collection time and source, then review identity and permission relationships. Treat graph data as sensitive.

## Command reference

| UI area | Purpose |
|---|---|
| Data import | Load a collector dataset approved for this review. |
| Search and analysis | Explore relationships and validate hypotheses. |
| Export and administration | Manage sensitive graph data and access. |

## Examples

Import a sample or approved lab dataset and inspect one documented relationship. Record its timestamp and validate the observation with the identity owner; this does not collect new directory data.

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
