# KAPE

## Purpose

KAPE (Kroll Artifact Parser and Extractor) is a Windows forensic collection
and processing framework for common endpoint artifacts.

## Overview

KAPE separates artifact collection targets from processing modules. Target
and module definitions decide what data is acquired and which parsers run;
review both before using them on a case system.

## Use cases

- Perform repeatable endpoint collection under an incident plan.
- Process selected artifacts for timeline and triage workflows.
- Document evidence gathered from a Windows system.

## Installation

KAPE is a Windows utility distributed through Eric Zimmerman's official
tools resources. Download the release and its target/module packages from
the official source, verify their hashes or signatures where published, and
record versions in the case notes. KAPE is portable and typically runs from
an approved analysis workstation or collection media; it is not a Linux or
macOS-native collector.

Keep the executable, target definitions, and processing modules together
as a versioned set. Review the definition files before use because targets
determine which artifacts are collected and modules can launch parsers or
write derived data.



## Usage

KAPE supports command-line and graphical workflows. Collection targets
specify artifact sources; processing modules specify tools that can parse or
transform collected artifacts. Review the current maintainer documentation
for target/module selection and syntax. Use a forensic copy or an approved
collection plan; do not run collection modules against evidence outside the
case scope.

## Command reference

| Command | Purpose |
|---|---|
| `kape.exe --help` | Display release-specific usage information; it does not collect artifacts. |
| KAPE GUI | Select source, destination, targets, and modules through the graphical workflow. |
| Targets | Define artifact categories and sources to collect. |
| Modules | Define post-collection processing actions. |
| `kape.exe` | Starts the tool; review its documented options before selecting a source, target, or module. |

## Examples

```powershell
kape.exe --help
```

Review the usage output and confirm the installed release before creating a
case-specific collection plan. In the GUI, inspect the source and destination,
select only case-approved targets, and leave processing modules disabled until
their behavior and dependencies are understood. Collection examples are
intentionally omitted because source and destination choices affect evidence
integrity; validate the plan on a test image first.

## Recommended workflow

1. Choose collection targets and processing modules based on the case question; inspect their definitions before execution.
2. Verify the source endpoint or forensic copy, destination capacity, and authorization for each artifact category.
3. Record KAPE, target, and module versions plus start/end times; hash and secure the resulting collection.
4. Process only a case copy and document artifacts that were unavailable, changed, or excluded.

## Requirements and dependencies

KAPE is a Windows collection and processing utility. Run it from a supported
Windows analyst workstation with the required privileges for the approved
collection targets. Confirm target/module versions, destination capacity,
and case evidence-handling procedures before acquisition.

## Limitations and troubleshooting

KAPE's results depend on target and module definitions, Windows version,
permissions, and collection time. Collection can alter system state and
miss artifacts not included by the chosen targets. Modules may require
separate binaries or runtimes and can produce derived output that differs
from original evidence. Validate module behavior, record command
configuration, and preserve chain-of-custody documentation; do not rerun
with broader collection on original evidence.

## Additional resources

- [Eric Zimmerman's tools and KAPE resources](https://ericzimmerman.github.io/)
- [Kroll overview of KAPE](https://www.kroll.com/en/insights/publications/cyber/kroll-artifact-parser-and-extractor-kape)

## Evidence handling

Collection changes the system state and may access sensitive data. Use an
approved scope, record modules and versions, and preserve output integrity.
