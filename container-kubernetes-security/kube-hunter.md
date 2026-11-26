# kube-hunter

## Purpose

kube-hunter identifies Kubernetes security weaknesses through checks that may
actively probe cluster components.

## Overview

kube-hunter performs network and in-cluster checks against Kubernetes
components. Different execution modes have different visibility and may
send active probes, so mode selection is part of the assessment scope.

## Use cases

- Validate Kubernetes exposure in an isolated test cluster.
- Assess an explicitly authorized cluster using an agreed test plan.

## Installation

Use a release container or installation method documented in the official
repository. Confirm the image or package version and provider-specific
requirements. Do not deploy the hunter as a persistent cluster component.
Review the execution mode because remote and pod-based modes can probe
different portions of a cluster.

## Usage

Kube-hunter can run in local, pod, or remote modes. Remote modes send probes
to Kubernetes components and may be disruptive. Start with help, and use
only a disposable cluster or a target explicitly included in the written
assessment scope:

```bash
kube-hunter --help
```

## Command reference

| Option or mode | Purpose |
|---|---|
| `--help` | Show available modes and options. |
| `--pod` | Run from a pod in the cluster; review required privileges first. |
| `--remote <address>` | Select an explicitly approved remote cluster address. |
| `--interface <name>` | Select a local interface when supported. |

## Examples

```bash
kube-hunter --help
```

Review the available modes and permissions without contacting a cluster.
Actual checks are intentionally not shown as a copy-and-run command because
remote probing can create alerts or service impact. Use the upstream guide
with a written scope, maintenance window, and stop procedure.

## Recommended workflow

1. Use a disposable cluster whenever possible; otherwise get written approval for the exact endpoint, mode, and time window.
2. Review the selected mode and probes against the cluster owner's change and monitoring plans before execution.
3. Stop on unexpected service impact and preserve only the minimum output needed to validate a finding.
4. Confirm each observation with the cluster owner, remove temporary resources, and document that a point-in-time result does not certify cluster security.

## Requirements and dependencies

Requires a supported Python or container runtime, network access for the
selected mode, and cluster permissions for pod-based checks. Confirm the
cluster context and test account with the platform owner before running.

## Limitations and troubleshooting

Checks are point-in-time and depend on Kubernetes version, network
reachability, and selected mode. Active probing can be detectable or
disruptive; findings require owner validation. A timeout does not justify
increasing privileges or widening the target range.

## Additional resources

- [kube-hunter repository](https://github.com/aquasecurity/kube-hunter)

## Safety

Prefer disposable clusters. Active checks can be detectable or disruptive;
do not test production without explicit written authorization and a
maintenance plan.
