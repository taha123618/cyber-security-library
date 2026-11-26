# Sigma

## Purpose

Sigma is a vendor-neutral format for describing security detection rules.
It allows analysts to express a detection once and convert it for supported
SIEM query languages.

## Overview

Rules describe log sources and detection logic in YAML; conversion requires
target-specific backends and field mappings.

## Rule structure

A Sigma rule usually contains:

- title and identifier;
- author and status;
- log source;
- detection selection and conditions;
- false-positive notes;
- severity and tags;
- references.

## Use cases

- Create portable detection definitions.
- Compare detections across data sources and SIEM platforms.
- Review detection coverage.
- Standardize rule metadata and testing.
- Convert rules into supported SIEM queries.

## Recommended workflow

1. Choose a behavior and threat hypothesis.
2. Verify the actual field names and log source.
3. Create a small, testable selection.
4. Validate against known benign and malicious events.
5. Convert it to the target SIEM query format.
6. Tune false positives and document exclusions.
7. Schedule review and retirement criteria.

Do not deploy converted rules without testing field mappings, timing,
case sensitivity, and expected output in the target platform.

## Installation

Sigma rules are plain-text YAML. For CLI validation and conversion, install
the official Sigma CLI and the backend/plugin required by the target SIEM.
Pin CLI, plugin, and rule versions in CI; the target platform's field mapping
must match the rule's log source.

## Usage

```bash
sigma --help
sigma check ./rules
```

| Command or field | Purpose |
|---|---|
| `sigma --help` | Show available CLI commands and options. |
| `sigma check <path>` | Validate rule files in the selected path. |
| `logsource` | Identify the product, service, and category expected by a rule. |
| `detection` | Define selections and the condition that combines them. |

## Command reference

Use the help output for the exact command and plugin options installed in the
environment; available conversion targets depend on configured backends.

## Examples

The `sigma check` example validates local rule syntax and metadata. It does not
confirm that the target SIEM has matching fields or that the rule detects the
intended behavior; test converted output with approved sample events.

## Requirements and dependencies

Conversion requires a compatible Sigma CLI, the target backend, and
pipelines or field mappings for the SIEM's event schema. Rule validation and
conversion should use versions pinned by the detection repository.

## Limitations and troubleshooting

Unsupported Sigma features may be omitted or translated differently.
Converted rules need representative benign and test events, documented
false positives, and review before production deployment. Compare the
generated query with the target SIEM's actual field names when results differ.

## Additional resources

- [Sigma documentation](https://sigmahq.io/docs/)
- [Sigma CLI repository](https://github.com/SigmaHQ/sigma-cli)
- [Sigma rules repository](https://github.com/SigmaHQ/sigma)
