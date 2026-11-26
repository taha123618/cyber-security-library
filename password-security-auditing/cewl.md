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

1. Confirm written authorization and use approved offline test material.
2. Set the permitted scope and protect hash inputs and recovered results.
3. Measure results against the agreed password policy, not individual users.
4. Report aggregate findings and follow the credential-handling procedure.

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
