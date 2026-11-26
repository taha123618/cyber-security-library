# Nuclei

## Purpose

Nuclei is a template-driven scanner for detecting known exposures,
misconfigurations, and vulnerability indicators across supported protocols.
Results depend on the templates and versions used.

## Overview

Nuclei's behavior is determined by the selected template set; templates can
make HTTP, DNS, network, or headless-browser requests. Review template
contents and request behavior before use, not only the severity label.

## Use cases

- Run repeatable checks against an approved asset inventory.
- Add carefully scoped checks to CI for owned test systems.
- Validate a suspected issue using a reviewed template.

## Installation

On macOS or Linux with Homebrew:

```bash
brew install nuclei
```

With Go installed, use the upstream install command:

```bash
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```

Windows users can download the matching binary from the official releases.
Pin both the Nuclei version and the template repository revision in CI.
Review template source, request behavior, and data handling before use.

## Usage

Nuclei runs templates against supplied inputs. Use only a local lab target or
an explicitly approved application, and use reviewed templates with a
controlled request rate. Check the available options first:

```bash
nuclei -h
```

## Command reference

| Option | Purpose |
|---|---|
| `-u <url>` | Specify one in-scope URL. |
| `-l <file>` | Read approved targets from a file. |
| `-t <path>` | Select reviewed templates or a template directory. |
| `-severity <list>` | Filter templates by severity label. |
| `-rl <n>` | Limit requests per second. |
| `-jsonl` | Emit JSON Lines results. |
| `-validate` | Validate local template syntax without sending requests. |

## Examples

```bash
nuclei -validate -t ./reviewed-templates/
```

Validates templates in the local directory and does not send requests to an
application. For runtime testing, use a dedicated local training app, select
only templates reviewed for that app, and follow the approved test plan.

## Recommended workflow

1. Limit the target list to approved staging assets and inspect the chosen templates before execution.
2. Pin template and engine versions, set conservative request limits, and exclude intrusive checks unless separately approved.
3. Review match evidence and response context manually; a template match is a lead, not proof of impact.
4. Re-test a remediation with the same non-destructive template and retain sanitized output.

## Requirements and dependencies

Requires a supported binary or Go runtime for source installation and access
to the template repository. Some template features require additional
dependencies, such as a browser runtime or network callbacks. Do not enable
those features unless the lab plan explicitly allows the resulting traffic.

## Limitations and troubleshooting

Templates vary in impact and quality. Active checks may alter application
state, create load, or transmit data to external services. Findings require
manual validation and template review. Pin template versions, review callbacks,
and do not broaden target scope to troubleshoot missing results.

## Additional resources

- [Nuclei documentation](https://docs.projectdiscovery.io/tools/nuclei/overview)
- [Linux command reference](../Linux.md)

## Safety

Templates vary in impact. Use only approved targets and reviewed templates;
stop if service impact or unexpected data exposure occurs.
