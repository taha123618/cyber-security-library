# Kubescape

## Purpose

Kubescape assesses Kubernetes posture, workloads, and configuration using
security frameworks and policy checks.

## Overview

Kubescape maps Kubernetes configuration and workload properties to selected
security frameworks. Local manifest assessment and live-cluster assessment
observe different evidence and should be interpreted separately.

## Use cases

- Add cluster and manifest checks to CI.
- Review approved clusters against a selected security framework.
- Track configuration findings with platform owners.

## Installation

Install from a signed release matching the workstation OS and architecture,
or use the official installation method in the project documentation. On
macOS or Linux with Homebrew:

```bash
brew install kubescape
```

Pin the version in CI. A cluster assessment also needs a valid Kubernetes
context; local manifest review does not need cluster credentials. Review
installation and permissions against the upstream documentation before
deployment.

## Usage

Kubescape can review local Kubernetes manifests or assess a configured
cluster. Prefer local manifests or a disposable cluster while learning the
tool. Check the installed command syntax:

```bash
kubescape scan ./k8s/
```

## Command reference

| Command or option | Purpose |
|---|---|
| `kubescape scan <path>` | Assess local Kubernetes manifests or a chart without querying a cluster. |
| `kubescape scan --help` | Show scan options and supported input types. |
| `--format <format>` | Select an output format where supported by the installed version. |
| `--verbose` | Include more diagnostic output. |
| Framework selection | Choose supported frameworks such as NSA, CIS, or MITRE ATT&CK as appropriate to the release. |

## Examples

```bash
kubescape scan ./k8s/
```

Scans the local manifests under `./k8s/` and reports findings against the
selected framework. It does not connect to a Kubernetes cluster. Review
findings in the context of admission policies and deployment configuration.
Check the scan summary for files parsed and controls skipped, and save the
report with the commit identifier so developers can reproduce the result.

## Recommended workflow

1. Decide whether the review covers local manifests, a rendered deployment, or a live cluster; record the exact artifact or context.
2. Select the framework and controls that match the Kubernetes version and organizational policy.
3. Review each finding with the workload owner, checking whether the manifest is actually deployed and whether a compensating control exists.
4. Scan the corrected manifests or approved cluster again and retain the framework and tool versions with the result.

## Requirements and dependencies

Local manifest checks require readable YAML files. Cluster assessment
requires a supported Kubernetes version, an intentional kubeconfig context,
and the RBAC permissions documented for the chosen scan. Verify context and
permissions before running any cluster-level command.

## Limitations and troubleshooting

Policy findings depend on framework versions, manifest completeness, and
platform-specific controls. A local manifest scan cannot observe runtime
behavior or cluster state. For unexpected results, verify the selected
framework, input directory, version, and context; do not grant broader RBAC
permissions as a troubleshooting shortcut.

## Additional resources

- [Kubescape documentation](https://kubescape.io/docs/)

## Safety

Use least privilege and limit collection to the intended cluster and
namespace scope. Keep generated reports access-controlled.
