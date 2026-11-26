# OWASP ZAP

## Purpose

OWASP ZAP is an open-source web application proxy and testing platform. It
supports passive analysis, manual request inspection, automation, and active
scanner features.

## Overview

ZAP can proxy and passively analyze observed traffic, or actively send
scanner requests. Context rules, add-ons, and scan policy control which
application paths are included and what checks are performed.

## Use cases

- Developer testing of owned applications.
- Passive review of test traffic.
- Automated checks against staging systems in CI.

## Installation

Install the OWASP ZAP desktop release for Windows, macOS, or Linux from the
official download page. The official Docker image is available for headless
testing. Keep ZAP and add-ons updated, and use a dedicated browser profile
with a local or staging application. Do not install unreviewed add-ons.

## Usage

Create a context for the approved app, define included and excluded URL
patterns, and route a dedicated browser profile through ZAP. Use passive
analysis first. The Baseline Scan is appropriate for CI where scope is
controlled; active scanning needs separate authorization because it sends
attack-like requests.

## Command reference

| UI area | Purpose |
|---|---|
| Context and scope | Restrict requests to approved application hosts. |
| History and sites | Review observed requests and responses. |
| Alerts | Triage potential findings and evidence. |
| HUD / browser integration | Observe test browsing in the dedicated profile. |
| Automation Framework | Configure repeatable approved baseline tasks. |

## Examples

Open a local training application through the dedicated browser profile and
review passive alerts. Verify excluded hosts remain out of scope. Do not
enable active scanning until the application owner approves the test plan and
request limits.

## Recommended workflow

1. Import the staging application definition and confirm the context includes only approved hosts.
2. Start with a passive scan or manual proxy review and verify authentication using a test account.
3. Schedule active scans only after agreeing on strength, duration, and request limits with the owner.
4. Triage alerts manually, export a sanitized report, and repeat the same scoped test after remediation.

## Requirements and dependencies

Requires a supported Java runtime for the desktop package, or Docker for the
container image. Browser proxy configuration and, for HTTPS interception,
ZAP's local CA certificate are needed. Install that CA only in the dedicated
test profile; remove it after the assessment.

## Limitations and troubleshooting

Passive scanning sees only traffic routed through ZAP. Active checks can alter
state, create load, or trigger controls. Findings can be false positives;
validate against application behavior and server logs. If a target is missing,
check browser proxy and scope settings instead of broadening the scope.

## Additional resources

- [ZAP documentation](https://www.zaproxy.org/docs/)

## Safety

Active scans send requests that can affect application availability or data.
Use approved targets, staging environments where possible, and agreed limits.
