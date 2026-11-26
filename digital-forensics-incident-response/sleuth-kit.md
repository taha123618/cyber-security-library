# The Sleuth Kit

## Purpose

The Sleuth Kit is an open-source collection of command-line tools and
libraries for filesystem and disk-image forensic analysis.

## Overview

The Sleuth Kit provides focused command-line tools for examining disk
images, partitions, file systems, and timelines. Most workflows are
read-only when pointed at an evidence image, but output and case notes still
need integrity controls.

## Use cases

- Review file-system structures and metadata in forensic images.
- Build timelines and correlate artifacts during incident response.
- Support Autopsy-based case workflows.

## Installation

Install from the official project or a trusted distribution repository on an
analyst workstation. Confirm supported file systems and analyze verified
copies of evidence.



## Usage

Check the installed Sleuth Kit utility version before analyzing evidence:

```bash
mmls -V
```

## Command reference

| Command | Purpose |
|---|---|
| `mmls -V` | Print the installed mmls version. |

## Examples

```bash
mmls -V
```

Print the installed mmls version and exit.

## Recommended workflow

1. Follow the case acquisition plan and document evidence custody.
2. Verify hashes and use forensic copies rather than original evidence.
3. Record tool version, plugins, symbols, and processing options.
4. Correlate results with independent evidence and document uncertainty.

## Requirements and dependencies

The Sleuth Kit command-line tools run on supported Linux, macOS, and Windows
environments. Install a trusted package or build using the official
instructions, and ensure the workstation has enough storage for evidence
copies and derived output.

## Limitations and troubleshooting

Tool support varies by file system, partition scheme, image format, and
version. Damaged or incomplete evidence can produce errors or partial
results. Preserve original media, verify image hashes, record exact commands,
and corroborate important findings with an independent forensic tool.

## Additional resources

- [The Sleuth Kit project](https://www.sleuthkit.org/)
- [Linux command reference](../Linux.md)

## Evidence handling

Preserve original media and document acquisition, image hashes, tool versions,
and any assumptions or unsupported artifacts.
