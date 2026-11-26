# Docker Scout

## Purpose

Docker Scout analyzes container images and their software components to
provide vulnerability and supply-chain insights.

## Overview

Docker Scout correlates an image's package inventory with vulnerability
advisories and upgrade guidance. Results should be tied to the immutable
image digest used by the build or deployment.

## Use cases

- Review an image before publishing or deployment.
- Track component changes between image builds.
- Support container dependency remediation.

## Installation

Docker Scout is available as a Docker CLI plugin and in Docker Desktop.
Install or enable it using Docker's official instructions for Windows,
macOS, or Linux, then verify availability:

```bash
docker scout --help
```

Some workflows require Docker Hub sign-in or a Docker subscription. Pin the
Docker CLI/plugin version in CI and assess the immutable image digest intended
for deployment.

## Usage

Scout analyzes image components and vulnerability information. Use an
immutable local image or an explicitly approved registry reference. Begin
with a summary, then inspect vulnerability matches and recommendations:

```bash
docker scout quickview my-app:dev
docker scout cves my-app:dev
```

Replace `my-app:dev` with a local test image or approved image reference. A
tag can move over time, so record the image digest shown by Docker and use
that digest when comparing builds or tracking remediation.

## Command reference

| Command | Purpose |
|---|---|
| `docker scout quickview <image>` | Summarize image posture and notable vulnerabilities. |
| `docker scout cves <image>` | List vulnerability matches for an image. |
| `docker scout recommendations <image>` | Show upgrade recommendations when supported. |
| `docker scout compare <image>` | Compare image versions or references. |
| `docker scout --help` | Show available commands and flags. |

## Examples

```bash
docker scout quickview my-app:dev
docker scout cves my-app:dev
docker scout recommendations my-app:dev
```

The first command summarizes the image inventory and notable findings; the
second lists vulnerability matches; the third suggests upgrade paths when
available. These results describe image contents, not runtime reachability
or exploitability. Record the image digest and review package and database
details with the build owner before prioritizing updates.

## Recommended workflow

1. Identify the exact image digest and build pipeline artifact to assess; avoid relying on a mutable tag alone.
2. Generate or inspect the image's component inventory and vulnerability findings using the pinned Scout version.
3. Prioritize fixable base-image and dependency updates with maintainers, checking exploitability and policy context.
4. Rebuild the image, compare results for the new digest, and attach the report to the release record.

## Requirements and dependencies

Requires a supported Docker CLI or Desktop installation and access to the
image source. Registry authentication may be required. This tool evaluates
image content and does not require Kubernetes credentials for image-only
analysis.

## Limitations and troubleshooting

Coverage depends on image metadata, registry access, vulnerability database
freshness, and Scout feature availability. Findings need contextual review;
base-image updates can change results. Confirm the image digest and registry
access when troubleshooting rather than scanning unrelated images.

## Additional resources

- [Docker Scout documentation](https://docs.docker.com/scout/)

## Safety and result handling

Image reports may expose proprietary package details. Store them securely and
validate findings against image provenance and vulnerability database
freshness.
