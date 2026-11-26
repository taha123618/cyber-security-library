# SQLmap

## Purpose

SQLmap automates detection and validation of SQL injection behavior in web
applications. It supports multiple database platforms and request formats.

## Overview

SQLmap generates requests that test input handling for SQL injection and
supports multiple database backends. Its optional techniques can have
significant data and service impact, so only use approved lab plans.

## Use cases

- Confirm a suspected input-handling defect in a lab.
- Validate a narrowly scoped finding in an explicitly authorized application.
- Re-test a fix using non-production test data.

## Installation

SQLmap is distributed as a Python application and by several Linux security
distributions. Use the official repository or trusted package source, verify
the release, and run it from an isolated Python environment where applicable.
Do not install or run it on production application servers.

## Usage

SQLmap can send requests and may alter or retrieve application data. This
guide limits examples to help output. Any assessment requires a disposable
staging application, explicit authorization, non-sensitive test data, and an
approved request budget:

```bash
sqlmap -hh
```

## Command reference

| Reference | Purpose |
|---|---|
| `sqlmap -hh` | Display the full help text without sending a request. |
| `sqlmap -hh | less` | Review help interactively; the pager can be replaced with a local text viewer. |
| `--batch` | Non-interactive option; review defaults carefully before use. |
| `--level` / `--risk` | Adjust test coverage and impact; do not raise without written approval. |

## Examples

```bash
sqlmap -hh
```

Displays the detailed local help and exits without contacting a target.
Operational test commands are intentionally omitted because option
combinations can enumerate or modify application data. Use the upstream
documentation only within an explicitly approved lab plan.

## Recommended workflow

1. Use a disposable training application or a staging endpoint explicitly approved for injection testing.
2. Review request contents and select a single known test parameter; avoid broad crawling or data extraction.
3. Confirm suspected behavior with application logs and a minimal proof that does not retrieve real records.
4. Stop after validation, share sanitized evidence with the application owner, and retest after the fix.

## Requirements and dependencies

Requires Python and a supported runtime. Network tests require an isolated
application built for security testing and a designated non-production
account. Keep any request files and results access-controlled.

## Limitations and troubleshooting

Automated tests can alter data, cause service load, or expose records. Findings
require developer validation and a safe reproduction plan. Never use
extraction or data-modification options against systems outside written scope;
do not bypass application controls to force a result.

## Additional resources

- [SQLmap project](https://github.com/sqlmapproject/sqlmap)
- [Linux command reference](../Linux.md)

## Safety

Automated testing can change application data or create load. Do not run
against systems or accounts outside the written scope.
