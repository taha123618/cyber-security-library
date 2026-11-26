# Autopsy

## Purpose

Autopsy is a digital forensics case-management application built around The
Sleuth Kit and related ingest modules. It supports disk-image examination,
artifact review, timelines, and reporting.

## Overview

Autopsy organizes forensic work into cases, data sources, ingest results,
timelines, and reports. The selected ingest modules determine which artifact
types are parsed from an evidence image.

## Use cases

- Examine forensic disk images and file-system artifacts.
- Organize evidence and findings by case.
- Produce reviewable reports for an investigation.

## Installation

Autopsy provides installers and platform-specific setup instructions through
its official download and support pages. Use a supported Windows or Linux
analyst workstation and confirm release prerequisites before installation.
Availability and packaging can differ by OS release. Use an approved
workstation, verified evidence copies, and access-controlled case storage.

After installation, launch Autopsy from the desktop or platform application
launcher; no remote service is required for an individual workstation setup.

## Usage

Create a case, record examiner and case identifiers, then add a verified
forensic image or approved evidence copy as a data source. Choose ingest
modules appropriate to the case, preserve case metadata, and export reports
only to approved storage. Do not analyze original media directly.

## Command reference

| UI area | Purpose |
|---|---|
| Case setup | Record case identifiers and examiner details. |
| Data source | Add a verified image or evidence copy. |
| Ingest modules | Select supported parsers and artifact extractors for the case. |
| Timeline | Correlate file-system and event timestamps. |
| Results and reports | Review artifacts and document findings. |

## Examples

Create a training case, record the hash of a known test image, add it as a
data source, and run a limited set of ingest modules. Review the resulting
artifacts and record tool version and settings; the source image should remain
unchanged.

## Recommended workflow

1. Open a case with the approved case identifier and examiner details before adding evidence.
2. Verify the source image hash, create a working copy, and choose only the ingest modules relevant to the question.
3. Review artifacts in context and document module errors, time-zone assumptions, and timeline filters.
4. Export a report to approved evidence storage and verify that the source image remains unchanged.

## Requirements and dependencies

Requires a supported desktop OS, sufficient local or network storage, and
compatible disk image or file-system evidence. Some ingest modules require
additional runtimes or plugins. Preserve hashes before and after processing
and ensure case storage is encrypted and access-controlled.

## Limitations and troubleshooting

Unsupported file systems, damaged images, encrypted volumes, missing
metadata, or incomplete acquisition can limit results. Ingest modules may
produce false positives or fail on malformed artifacts. Preserve error logs,
record module versions, and corroborate important findings; Autopsy does not
replace chain-of-custody procedures.

## Additional resources

- [Autopsy support and documentation](https://www.autopsy.com/support/)

## Evidence handling

Do not analyze original evidence in place. Record image hashes, ingest
settings, application versions, and any processing errors.
