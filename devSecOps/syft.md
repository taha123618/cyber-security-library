# Syft

## Purpose

Syft generates Software Bills of Materials (SBOMs) for container images and
filesystems in supported formats.

## Overview

Syft catalogs packages and file metadata from a directory, archive, or image
into an SBOM. Cataloger coverage depends on artifact layout and selected
scope.

## Use cases

- Produce component inventories during build and release.
- Supply SBOM input to vulnerability analysis and governance tools.
- Record the components associated with a deployed artifact.

## Installation

On macOS or Linux with Homebrew:

```bash
brew install syft
```

Official release binaries and container images are available for other
supported platforms. Pin the version and output format in build pipelines,
and retain the SBOM with artifact provenance.

## Usage

Syft can catalog a local directory, archive, or container image. Use an
approved local artifact and record its digest alongside the generated SBOM:

```bash
syft dir:. -o cyclonedx-json=./reports/sbom.cdx.json
```

## Command reference

| Option | Purpose |
|---|---|
| `syft dir:<path>` | Catalog a local directory. |
| `syft <image>` | Catalog a container image accessible to the configured backend. |
| `-o <format>` | Select an SBOM format such as SPDX JSON or CycloneDX JSON. |
| `--file <path>` | Write output to a file. |
| `--scope <scope>` | Select package cataloging scope where supported. |
| `version` | Display version and build metadata for the installed binary. |

## Examples

```bash
mkdir -p reports
syft dir:. -o cyclonedx-json=./reports/sbom.cdx.json
```

Catalogs the current local directory and writes a CycloneDX JSON SBOM to
`reports/sbom.cdx.json`. Review the output for expected package ecosystems
and metadata, then attach the source revision or immutable image digest.
The inventory is descriptive and does not itself assess known
vulnerabilities.

## Recommended workflow

1. Select the exact source directory, image digest, or archive that corresponds to a build.
2. Generate the SBOM in the format required by the downstream inventory or vulnerability platform.
3. Check that expected packages and package metadata are present; record Syft version and source identity.
4. Store the SBOM beside the immutable build artifact and regenerate it after dependency or image changes.

## Requirements and dependencies

Requires a supported Syft binary or container runtime and read access to the
local directory, archive, or image. Image sources may require registry
credentials. Use read-only credentials and do not place secrets in the SBOM
unless policy permits their collection.

## Limitations and troubleshooting

Package discovery depends on artifact contents, language ecosystem, and
cataloger coverage. An SBOM can omit dynamically downloaded, vendored, or
runtime-only components and does not prove the artifact is safe. Validate
the chosen output format and bind it to a digest to avoid mixing inventories
across builds. If a package is missing, verify that the relevant files were
included in the source or image and consult the cataloger coverage for the
installed Syft version.

## Additional resources

- [Syft documentation and repository](https://github.com/anchore/syft)

## Result handling

Pair SBOMs with artifact digests and build metadata. An SBOM describes
components; it does not by itself establish that an artifact is secure.
