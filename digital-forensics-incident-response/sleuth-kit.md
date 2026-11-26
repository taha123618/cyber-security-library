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

Install The Sleuth Kit on an analyst workstation, not on the original
evidence system. On Debian or Ubuntu, use the distribution package:

```bash
sudo apt update
sudo apt install sleuthkit
```

On macOS, install the Homebrew formula with `brew install sleuthkit`. On
Windows, use a release or package linked by the official project; confirm
that the package matches the workstation architecture. Verify installation
with `mmls -V` and record the package version in the case notes. Package
availability and versions vary by distribution, so consult the project
documentation before using an older repository build.



## Usage

The Sleuth Kit is a collection of separate utilities. A common image-analysis
sequence is to inspect the partition table, identify the file-system offset,
then list metadata or inspect files from a verified image. Offsets reported
by `mmls` are sector offsets; use the value for the relevant partition and
do not assume that every image starts at sector zero.

```bash
mmls evidence.dd
fsstat -o 2048 evidence.dd
fls -r -o 2048 evidence.dd
```

In this example, `2048` is illustrative: replace it with the partition's
actual start sector from `mmls`. Keep the source image read-only and direct
any extracted output to a separate, access-controlled case directory.

## Command reference

| Command | Purpose |
|---|---|
| `mmls <image>` | Display the partition layout and start sectors found in an image. |
| `fsstat -o <sector> <image>` | Report file-system details at the selected partition offset. |
| `fls -r -o <sector> <image>` | Recursively list file names and metadata addresses. |
| `istat -o <sector> <image> <inode>` | Show metadata for a file-system inode. |
| `icat -o <sector> <image> <inode>` | Write the content associated with an inode to standard output. |
| `mmls -V` | Print the installed utility version. |

## Examples

```bash
mmls evidence.dd
fls -r -o 2048 evidence.dd
istat -o 2048 evidence.dd 12345
icat -o 2048 evidence.dd 12345 > case-output/recovered-item.bin
```

First inspect the partition table and substitute the actual start sector in
later commands. `fls` lists entries, `istat` reports metadata for the chosen
inode, and `icat` writes that inode's content into a new file. The example
uses illustrative values; confirm the inode and offset in the case image
before using them. Hash and label extracted output, preserve the original
image, and document the exact command and tool version.

## Recommended workflow

1. Work from a verified forensic image and record its hash and partition layout.
2. Identify the file system and partition offsets before selecting file or timeline analysis operations.
3. Export artifacts to a separate case directory while preserving metadata and documenting any parser errors.
4. Corroborate timestamps and deleted-file observations with other evidence, noting time-zone and file-system limitations.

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
