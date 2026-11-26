# YARA

## Purpose

YARA is a rule-based pattern-matching tool for classifying files and memory
artifacts. Rules can combine text, byte patterns, and metadata conditions.

## Overview

YARA rules combine string or byte patterns with Boolean conditions.
Rule metadata and identifiers help preserve provenance, while rule testing
is needed to control false positives and performance costs.

## Use cases

- Triage authorized evidence for known malware or artifact patterns.
- Share versioned detection rules across response teams.
- Test rule quality against known-good and known-bad samples.

## Installation

Install YARA using the official release or package for the analyst OS.
Linux distributions commonly provide a `yara` package; macOS users can use
Homebrew where available. Windows users should use the official release
instructions. Confirm rule syntax and feature support against the installed
version. Review rule provenance and version-control changes.

## Usage

YARA applies a compiled rule set to files or directories. Run it against
authorized local evidence or samples only. Check version and help first:

```bash
yara --version
```

## Command reference

| Option or command | Purpose |
|---|---|
| `yara <rules-file> <target>` | Apply a rules file to a file or directory. |
| `-r` | Recursively scan a directory. |
| `-s` | Print strings matched by a rule; may expose sensitive content. |
| `-m` | Print rule metadata with matches. |
| `--version` | Print the installed YARA version. |

## Examples

```bash
yara -r -m ./rules/triage.yar ./case-copy/samples/
```

Recursively scans the local evidence copy and includes rule metadata with
matches. It does not modify the samples. Preserve the evidence hashes and
record the rule-set revision; a match is an indicator for further analysis,
not attribution or proof of maliciousness.

## Recommended workflow

1. Define the detection objective and write a narrowly scoped rule with a unique, descriptive name.
2. Test the rule against known-positive and known-negative samples in an isolated test corpus.
3. Review performance and false positives before enabling scheduled or endpoint-wide scanning.
4. Version the rule, record sample hashes and test results, and monitor detections after deployment.

## Requirements and dependencies

Requires a compatible YARA binary and readable rule and target files.
Custom rules may use modules or features not present in every build. Analyze
verified evidence copies and use a dedicated workstation for suspicious
samples.

## Limitations and troubleshooting

YARA scans bytes available in the selected files; it does not automatically
understand every file format or unpack all nested content. Rule quality,
encoding, and unsupported modules can cause missed matches or false
positives. Test rules against benign and known test samples before operational
use, and document version and scan scope.

## Additional resources

- [YARA documentation](https://yara.readthedocs.io/)
- [YARA repository](https://github.com/VirusTotal/yara)

## Safety and handling

Use isolated analysis systems for suspicious samples. Treat rule matches as
indicators for analyst review, not definitive malware attribution.
