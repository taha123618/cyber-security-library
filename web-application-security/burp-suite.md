# Burp Suite

## Purpose

Burp Suite is a web application security testing platform. It includes an
intercepting proxy, request editor, repeater, extensions, and optional
automated scanning features.

## Overview

Burp's proxy provides a central view of browser requests; tools such as
Repeater support manual request review, while automated scanning is edition-
dependent. Scope and browser configuration determine what traffic is visible.

## Use cases

- Manually assess an authorized web application.
- Review application requests and responses with a dedicated test account.
- Validate findings in staging or another approved test environment.

## Installation

Download from the vendor's official site and follow its platform-specific
instructions. Community and Professional editions have different capabilities
and licensing. Keep projects and proxy histories protected.



## Usage

Configure a dedicated browser profile to use Burp as its proxy, then add only the owned staging application to the project scope. Use passive inspection first; use active testing features only with specific authorization.

## Command reference

| UI area | Purpose |
|---|---|
| Proxy | Observe requests from the configured test browser. |
| Target scope | Restrict actions to the approved application. |
| Repeater | Manually review a request against an approved test environment. |

## Examples

Browse an owned staging application through the configured proxy and review one request and response. Confirm out-of-scope hosts are excluded before using any active feature.

## Recommended workflow

1. Create a dedicated project and configure browser proxying only for the authorized test application.
2. Add explicit scope boundaries and exclude third-party hosts before recording traffic.
3. Begin with manual review and passive observations; enable active testing only after written approval.
4. Save a sanitized project/report, remove session secrets, and verify fixes against the same in-scope route.

## Requirements and dependencies

Burp Suite provides platform-specific installers for Windows, macOS, and
Linux. Use a dedicated test browser profile; when inspecting HTTPS traffic,
install Burp's CA certificate only in that isolated profile. Test accounts,
project files, and proxy history must be protected.

## Limitations and troubleshooting

Passive analysis sees only requests routed through Burp. Active scanning is
available only in applicable editions and can alter state or create load.
Findings can be false positives; validate them with a test account and
application owner. If requests are missing, check the browser proxy, TLS
certificate, and target scope rather than expanding the scope.

## Additional resources

- [Burp Suite documentation](https://portswigger.net/burp/documentation)

## Safety

Use an explicitly scoped application and test account. Automated scanning can
create load or modify application state; agree on limits and a stop procedure.
