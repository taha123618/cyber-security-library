# kube-bench

## Purpose

kube-bench checks Kubernetes configuration against applicable CIS Kubernetes
Benchmark recommendations. It reports control results for supported
components.

## Overview

kube-bench checks host and cluster configuration against versioned CIS
benchmark controls. It reports control status and evidence, not application
vulnerabilities or runtime behavior.

## Use cases

- Review cluster and node configuration against a selected benchmark.
- Track remediation of configuration findings.
- Validate approved infrastructure baselines.

## Installation

Use a release binary, supported package, or the official container image.
For managed Kubernetes environments, follow the provider-specific execution
guide and benchmark mapping. Pin the kube-bench and benchmark versions, and
review the required host access before running it.

On systems with Docker, the official container image is one supported
execution option; consult the upstream README for the exact command and
mounts required by the target platform.

## Usage

Kube-bench evaluates configuration against a selected CIS Kubernetes
Benchmark. On a test node, first check supported targets, then run only the
target profile that matches the node role and benchmark version:

```bash
kube-bench --help
kube-bench
```

When run on a supported node, kube-bench attempts to detect the Kubernetes
version and node role and selects applicable checks. Managed Kubernetes
services may need a provider-specific job or profile because control-plane
files are not accessible to customers.

## Command reference

| Command or option | Purpose |
|---|---|
| `kube-bench` | Run checks for the detected Kubernetes version and node role. |
| `--targets <list>` | Select supported component targets, such as node or control plane. |
| `--benchmark <name>` | Select a supported benchmark profile. |
| `--version` | Print tool version. |
| `--help` | Display version-specific options. |

## Examples

```bash
kube-bench
```

This runs the applicable checks for the node where kube-bench executes. Use
it only on an approved test node after matching the benchmark profile to the
Kubernetes distribution and version; the tool may require root-level access
to read host configuration. The report separates passing, failing, and
skipped controls; a skipped control is not evidence that the control is met.
Review each result with the cluster owner before remediation.

## Recommended workflow

1. Match the benchmark profile to the Kubernetes distribution, version, and node role; managed services may require a provider profile.
2. Confirm how the selected execution method reads host and cluster configuration, and obtain only the required access.
3. Review failed, skipped, and manual controls separately with the platform owner instead of treating every status as a confirmed exposure.
4. Track approved configuration changes and rerun the same benchmark profile to verify results.

## Requirements and dependencies

Requires a supported OS or container runtime, access to the relevant
Kubernetes configuration files, and permissions defined by the deployment
method. Some checks need host-level access; use least privilege and a test
cluster where possible.

## Limitations and troubleshooting

Results are benchmark-specific and may not map directly to managed service
controls or vendor hardening. A failed check can reflect missing access or
unsupported platform configuration. Confirm the selected benchmark and
Kubernetes version, and do not grant broad privileges solely to remove
unknown results.

## Additional resources

- [kube-bench repository](https://github.com/aquasecurity/kube-bench)

## Safety

Prefer a controlled assessment window and a test cluster when validating
configuration changes. Confirm execution permissions with the cluster owner.
