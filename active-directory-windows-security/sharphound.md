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

Use the official repository and BloodHound documentation for supported
versions and deployment. Agree on collection scope and method with directory
administrators before use.



## Usage

SharpHound is a command-line collector. Review the current release documentation
for supported collection options and permissions before running it. Use only an
approved domain and collection scope; do not collect from production without
written authorization.

## Command reference

| Command | Purpose |
|---|---|
| `SharpHound.exe --help` | Display the installed collector's supported options without collecting directory data. |

## Examples

```powershell
SharpHound.exe --help
```

The command prints the options supported by that release and exits without
collecting data. For actual collection, follow the official documentation and
the approved scope rather than copying parameters from an unrelated environment.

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
topology, permissions, and version compatibility. Data may expose sensitive
users, computers, groups, and relationships. Validate results with identity
owners; do not broaden permissions or scope to fill gaps.

## Additional resources

- [SharpHound repository](https://github.com/SpecterOps/SharpHound)
- [BloodHound documentation](https://bloodhound.specterops.io/)

## Safety and data handling

Collection may be detectable and can expose sensitive identity metadata.
Protect output files and avoid collecting outside the approved directory
scope.
