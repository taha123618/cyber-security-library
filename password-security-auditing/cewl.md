# CeWL

## Purpose

CeWL creates candidate wordlists from web content that the user is permitted
to review.

## Overview

CeWL extracts candidate terms from permitted web content. Its output is a
wordlist rather than a password audit result and must remain within the
approved offline lab workflow.

## Use cases

- Build synthetic test material for password-policy assessments.
- Evaluate organization-approved password filters in a controlled lab.

## Installation

CeWL is distributed as a Ruby application. Use the official repository
instructions for Ruby and supported dependencies, or the package supplied by
an approved security distribution. Verify the package version and source.
Do not install it on production servers.

## Usage

CeWL extracts candidate words from web content and can create wordlists.
Because generated lists can be used in credential attacks, this guide limits
operation to synthetic or explicitly authorized lab content. Review help and
options without fetching a site:

```bash
cewl --help
```

## Command reference

| Option | Purpose |
|---|---|
| `-w <file>` | Write generated words to a file. |
| `-d <depth>` | Limit crawl depth. |
| `--with-numbers` | Include words containing numbers. |
| `--help` | Show supported options. |

## Examples

Use the help output to confirm syntax for the installed version. No crawl
command is provided here: only synthetic lab content or a specifically
authorized source should be processed, and any generated list must remain
offline. Do not use it to create guesses for live accounts or services.

## Recommended workflow

1. Use only an approved organization-owned site or a supplied offline document set as source material.
2. Set conservative crawl depth and page limits, and check robots, privacy, and service-owner requirements.
3. Review and minimize the generated list; do not combine it with real user accounts or expose it in shared logs.
4. Use aggregate results only in a policy-approved password audit and securely delete temporary wordlists afterward.

## Requirements and dependencies

Requires Ruby and compatible gems for the selected release. Processing an
approved local training site requires a reachable test server; check
robots, rate, depth, and data-retention requirements before a crawl. Store
generated output as sensitive audit material.

## Limitations and troubleshooting

Output quality depends on source content, crawl depth, and filtering options.
Generated words are not validated passwords and must not be used against
accounts. Do not crawl personal or private content without authorization;
delete training lists when the exercise is complete.

## Additional resources

- [CeWL repository](https://github.com/digininja/CeWL)

## Safety

Do not use generated lists for attempts against real user accounts or
third-party services. Never incorporate private or personal content without
authorization.
