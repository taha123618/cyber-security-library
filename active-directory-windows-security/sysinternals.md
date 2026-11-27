# Microsoft Sysinternals

## Purpose

Sysinternals is a suite of Windows diagnostic and administration utilities
covering processes, autoruns, file activity, system internals, and
troubleshooting.

## Overview

Sysinternals utilities expose different views of Windows process, file,
registry, network, and startup state. Select the utility based on the
investigation question and record its version and collection context.

## Use cases

- Investigate unexpected processes and startup behavior.
- Support endpoint triage and Windows administration.
- Review system activity alongside EDR and event logs.

## Installation

Download the Sysinternals Suite or individual utilities from Microsoft's
official site. Windows users can also use Microsoft's documented package
manager option where available. Verify digital signatures and deploy
approved versions through endpoint-management controls. These utilities
target Windows; do not install third-party repackaged copies.

## Usage

Sysinternals includes both GUI utilities and command-line tools. Run
utilities only on endpoints within the approved investigation scope. For
example, Autoruns has a command-line companion that can inventory local
autostart entries:

```bash
autorunsc.exe -?
```

## Command reference

| Utility or option | Purpose |
|---|---|
| `autorunsc.exe -?` | Display Autorunsc options. |
| `autorunsc.exe -a * -c` | List autorun categories in CSV format from the local host. |
| `sigcheck.exe -h <file>` | Display hashes for a local file. |
| Process Explorer | Inspect process trees, signatures, handles, and loaded modules in the GUI. |
| Process Monitor | Capture local file, registry, and process activity with configurable filters. |
| TCPView | Review local TCP/UDP endpoints and the owning process. |
| Autoruns | Review configured startup and sign-in locations. |

## Examples

```powershell
autorunsc.exe -a * -c
```

Produces a CSV inventory of autostart entries on the local Windows endpoint.
Review the output in the context of the installed software baseline; do not
disable entries before preserving evidence and confirming ownership.
For a specific file, `sigcheck.exe -h <path>` can report its hashes; use an
approved local sample and compare the result with a trusted reference. A
hash match supports file identification but does not establish that the file
is benign.

## Recommended workflow

1. Download utilities from Microsoft's official distribution and verify publisher/signature before use.
2. Select the smallest utility set for the triage question (for example, process, autorun, or TCP connection inventory).
3. Record host, time, utility version, and acquisition method; preserve output as case evidence.
4. Correlate results with endpoint telemetry and approved baselines before declaring a finding.

## Requirements and dependencies

Requires a supported Windows version and appropriate local permissions.
Some utilities need administrative rights to inspect all users or protected
areas. Use least privilege, preserve collected outputs, and check Microsoft's
documentation for each utility's OS support.

## Limitations and troubleshooting

Utilities expose different views of local state, and results vary with
permissions, Windows version, and collection time. Some tools can change
system state or capture sensitive data. Validate suspicious entries against
software inventory and change records before remediation.

## Additional resources

- [Sysinternals documentation](https://learn.microsoft.com/sysinternals/)

## Safety

Some utilities can inspect sensitive process and system data. Use least
privilege and preserve evidence before changing system state.
