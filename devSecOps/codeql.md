# CodeQL

## Purpose

CodeQL analyzes supported source code by building a semantic database and
running queries for security and quality patterns.

## Overview

CodeQL builds a semantic database for a codebase and runs query packs across
relationships between source, data flow, and program behavior. Extraction
quality depends on the language and build setup.

## Use cases

- Perform repository code scanning in a supported CI platform.
- Develop and test custom queries for secure coding issues.
- Investigate code paths that contribute to a vulnerability.

## Installation

Download the CodeQL CLI bundle for Linux, macOS, or Windows from the official
GitHub releases and extract it to a controlled tools directory. Add its
`codeql` executable to `PATH` or invoke it by absolute path. GitHub code
scanning is configured through the repository's supported GitHub integration;
review current licensing, runner, and data-handling requirements before
enabling it.

Check the installed CLI:

```bash
codeql --version
```

## Usage

The CLI can resolve supported languages, create databases from local source,
and analyze a database using a query suite. Building a database may execute
project build commands, so use a trusted checkout and isolated runner. Check
the installed command help:

```bash
codeql --help
```

## Command reference

| Command | Purpose |
|---|---|
| `codeql resolve languages` | List languages supported by the installed bundle. |
| `codeql database create <db> --language=<language> --source-root=<path>` | Create a database from a local source tree. |
| `codeql database analyze <db> <query-suite>` | Run a selected query suite against a previously created database. |
| `codeql database --help` | Display database command details. |
| `codeql --help` | Display top-level CLI help. |

## Examples

```bash
codeql resolve languages
```

Lists languages available in the installed bundle without analyzing source.
For an authorized local project, create and analyze a database using the
language-specific official workflow and a trusted query suite. Database
creation can invoke build tools; inspect build scripts and use an isolated
runner.

## Recommended workflow

1. Confirm the repository language, build method, and supported CodeQL query suite.
2. Create the database from the intended commit using the documented CI or local workflow; verify the build completed for compiled languages.
3. Triage alerts with source and data-flow context, deduplicating inherited or generated-code results.
4. Test fixes on the same branch and preserve query-suite and database provenance with SARIF results.

## Requirements and dependencies

Requires a supported CodeQL CLI bundle, sufficient disk space for databases,
and language-specific build tools for compiled or build-dependent projects.
Some CI and hosted scanning features require repository permissions or
licensing. Protect source access, database artifacts, and SARIF reports.

## Limitations and troubleshooting

Coverage depends on supported languages, database extraction success, query
suites, and source build configuration. Static analysis cannot establish
runtime exploitability and can produce false positives. Confirm the database
was created from the intended revision and review alerts in code context.

## Additional resources

- [CodeQL documentation](https://codeql.github.com/docs/)

## Result handling

Validate alerts against the affected code and build context. Keep query packs
and tool versions consistent across CI environments.
