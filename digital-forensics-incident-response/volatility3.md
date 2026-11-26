# Volatility 3

## Purpose

Volatility 3 is a memory-forensics framework for analyzing supported operating
system memory images. Plugins extract artifacts such as process and kernel
information when the image and symbols are supported.

## Overview

Volatility plugins interpret operating-system structures in a memory image.
Plugin availability and symbol resolution depend on the image's OS build,
architecture, and supported memory format.

## Use cases

- Triage a memory image acquired under an approved incident-response plan.
- Investigate suspicious processes and system state.
- Correlate volatile evidence with endpoint and network records.

## Installation

Volatility 3 is a Python application. Install it in an isolated environment
on a supported analyst workstation:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install volatility3
```

On Windows, create and activate the environment using the platform's Python
commands. The project repository also supports running the framework from a
source checkout. Record the package version and symbol configuration with the
case; do not install analysis dependencies on the evidence system.

## Usage

Run plugins against a verified forensic copy of a memory image. First check
the available options and plugins:

```bash
vol -h
```

## Command reference

| Option or plugin | Purpose |
|---|---|
| `-f <image>` | Select a local memory image as input. |
| `-h` | Display CLI options and available plugin names. |
| `windows.info` | Show Windows kernel and image information when supported. |
| `windows.pslist` | List processes represented in a supported Windows memory image. |
| `-o <directory>` | Write plugin output files to a designated case directory where supported. |

## Examples

```bash
vol -f /case/evidence/memory.raw windows.info
```

Reads the local image and prints detected Windows image information. Use a
working copy, preserve the original hash, and direct any output files to the
case workspace. Symbol downloads may occur depending on the image and plugin.

## Recommended workflow

1. Hash the acquired memory image and record host, acquisition time, and acquisition tool before analysis.
2. Identify the operating-system build and use the matching symbol support; start with documented identification and listing plugins.
3. Correlate process, module, and network observations with endpoint logs and acquisition context.
4. Preserve plugin names, versions, output, and uncertainty in the case record; never treat one artifact as conclusive alone.

## Requirements and dependencies

Requires Python, a supported memory-image format, sufficient analyst
workstation storage, and symbols/plugins compatible with the target OS build.
Automatic symbol retrieval may require network access; follow case policy for
offline analysis and symbol provenance.

## Limitations and troubleshooting

Unsupported image formats, missing symbols, damaged captures, and acquisition
gaps can limit plugin output. Plugins may disagree because of image state or
version support; corroborate findings with independent artifacts. A failed
plugin is not evidence that the artifact is absent. Preserve the source image
and document all processing choices.

## Additional resources

- [Volatility 3 documentation](https://volatility3.readthedocs.io/)
- [Volatility 3 repository](https://github.com/volatilityfoundation/volatility3)

## Evidence handling

Analyze a verified copy, preserve the original image, and document acquisition
metadata, hashes, versions, and limitations.
