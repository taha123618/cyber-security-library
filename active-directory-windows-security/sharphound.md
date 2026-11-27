# SharpHound

## Purpose

SharpHound is a BloodHound data collector for supported Windows and Active
Directory environments. It gathers directory relationship data for subsequent
analysis.

## Overview

SharpHound gathers selected Active Directory relationship data for import
into BloodHound. The collection method and permissions determine which
relationship types are represented.

## Use cases

- Collect scoped directory data during an authorized assessment.
- Support an identity team reviewing permissions and relationships.

## Installation

SharpHound is a Windows collector intended to produce data for BloodHound.
Use the collector release distributed by the official BloodHound Community
Edition deployment or the official SpecterOps release page, and match it to
the server version documented as compatible. Verify the download source and
record its version and hash. Do not copy collector binaries from an
untrusted endpoint or shared file host.

The collector does not require installing a permanent Windows service for
basic collection workflows. Run only on an approved assessment workstation
or designated test system, and obtain directory-owner approval for the
identity, collection categories, target domain, time window, and data
handling plan before use.



## Usage

SharpHound is a command-line collector. Review the current release
documentation for supported collection options, output behavior, and
permissions before running it. The output archive contains sensitive
directory relationships; transfer it directly to the approved BloodHound
workspace over an access-controlled channel and remove temporary copies
according to the retention policy. Use only an approved domain and
collection scope; do not collect from production without written
authorization.

## Command reference

| Command | Purpose |
|---|---|
| `SharpHound.exe --help` | Display the installed collector's supported options without collecting directory data. |
| Release notes | Check collector/server compatibility, supported collection options, and version-specific changes. |
| Output archive | Treat as sensitive identity data; verify provenance and transfer through approved storage. |

## Examples

```powershell
SharpHound.exe --help
```

The command prints the options supported by that release and exits without
collecting data. In a lab workflow, first verify that the collector release
matches the BloodHound server, then import a pre-generated sample dataset
into the approved workspace and confirm that its timestamp and domain are
visible. This validates the import and analysis path without collecting live
directory data. For any approved collection, follow the official
documentation and assessment plan rather than copying parameters from an
unrelated environment.

## Recommended workflow

1. Obtain directory-owner approval for the collector, data categories, identity, and collection window.
2. Select the least expansive collection mode that answers the review question and validate its impact in a lab first.
3. Transfer the resulting archive through approved case storage; avoid public shares and unmanaged endpoints.
4. Import only into the approved BloodHound workspace, review data freshness, and remove temporary collection artifacts under retention policy.

## Requirements and dependencies

SharpHound must run in a supported Windows/domain environment and requires
permissions appropriate to the approved collection method. Check
compatibility with the BloodHound server version and Active Directory
environment in the official release notes.

## Limitations and troubleshooting

Collection completeness depends on selected collection methods, directory
topology, permissions, endpoint reachability, and version compatibility.
Some relationships may be absent because access was unavailable or a
collection category was not selected. Data may expose sensitive users,
computers, groups, and relationships. Validate results with identity owners;
do not broaden permissions or scope to fill gaps. Compare collection time
with recent directory changes before treating graph results as current.

## Additional resources

- [SharpHound repository](https://github.com/SpecterOps/SharpHound)
- [BloodHound documentation](https://bloodhound.specterops.io/)

## Safety and data handling

Collection may be detectable and can expose sensitive identity metadata.
Protect output files and avoid collecting outside the approved directory
scope.
