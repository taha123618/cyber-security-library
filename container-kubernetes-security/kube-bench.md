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
Benchmark. Check the installed version and supported targets before choosing
the control set:

```bash
kube-bench --help
```

## Command reference

| Command or option | Purpose |
|---|---|
| `kube-bench run` | Run applicable benchmark checks on the host or cluster. |
| `--targets <list>` | Select supported component targets, such as node or control plane. |
| `--benchmark <name>` | Select a supported benchmark profile. |
| `--version` | Print tool version. |
| `--help` | Display version-specific options. |

## Examples

```bash
kube-bench --help
```

Review the supported targets and required permissions first. Then run only
the provider- and version-appropriate checks approved for the test cluster;
the tool is a configuration assessment, not an exploitation test. Review
each reported control with the cluster owner before remediation.

## Recommended workflow

1. Select the correct cluster, namespace, image digest, and policy version.
2. Review required permissions and use a test cluster when possible.
3. Capture tool version, benchmark/framework, and relevant configuration.
4. Prioritize fixes with platform owners and re-test the same artifact or cluster.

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
