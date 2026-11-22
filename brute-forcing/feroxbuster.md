# Feroxbuster: Web Resource Enumeration

Feroxbuster is a fast Rust-based content-discovery tool used to find unlinked
or unreferenced web resources through wordlist-based forced browsing. It may
also perform recursive discovery and extract links discovered in responses.

Official project resources:

- [Official documentation](https://epi052.github.io/feroxbuster-docs/)
- [Project overview](https://epi052.github.io/feroxbuster-docs/overview/)
- [Official GitHub repository](https://github.com/epi052/feroxbuster)
- [Official release page](https://github.com/epi052/feroxbuster/releases)

> [!IMPORTANT]
> Only use Feroxbuster against systems you own or have explicit written
> permission to test. Enumeration can generate many requests, trigger
> alerts, and affect availability. Define the target scope, request limits,
> maintenance window, and stop conditions before scanning.

> [!WARNING]
> The domain `feroxbuster.com` is not affiliated with the official project.
> Download releases only from the official GitHub repository or a package
> repository referenced by the maintainers.

## Table of contents

1. [Installation](#1-installation)
2. [Basic directory enumeration](#2-basic-directory-enumeration)
3. [Wordlists and extensions](#3-wordlists-and-extensions)
4. [Recursion](#4-recursion)
5. [Status and response filtering](#5-status-and-response-filtering)
6. [Request controls](#6-request-controls)
7. [Discovery and extraction](#7-discovery-and-extraction)
8. [Headers, cookies, and proxying](#8-headers-cookies-and-proxying)
9. [Advanced usage](#9-advanced-usage)
10. [Output and automation](#10-output-and-automation)
11. [Defensive workflow](#11-defensive-workflow)

---

## 1. Installation

Install a release from the official GitHub repository or from a package
repository listed in the official documentation. Verify the package signature
or checksum when it is provided.

For common Linux and macOS package managers:

```bash
# Arch Linux
sudo pacman -S feroxbuster

# Kali Linux
sudo apt update
sudo apt install feroxbuster

# Homebrew
brew install feroxbuster
```

Packages, versions, and repositories differ by platform.

Confirm the installed binary:

```bash
feroxbuster --version
feroxbuster --help
```

---

## 2. Basic directory enumeration

Basic forced browsing:

```bash
feroxbuster --url https://example.com/
```

Use an explicit wordlist:

```bash
feroxbuster --url https://example.com/ --wordlist /path/to/common.txt
```

Short-form syntax is also available:

```bash
feroxbuster -u https://example.com/ -w /path/to/common.txt
```

Use a validated URL:

- include the scheme (`https://` or `http://`);
- include an approved base path if testing a known application;
- do not assume wildcard DNS or redirect responses indicate real resources.

Example for an application mounted under a known path:

```bash
feroxbuster -u https://example.com/application/ -w /path/to/common.txt
```

Start with a small wordlist and low concurrency on production systems.

---

## 3. Wordlists and extensions

Use more than one wordlist only when needed:

```bash
feroxbuster -u https://example.com/ -w /path/to/common.txt
```

Search for files with selected extensions:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  -x php,html,json,txt
```

Feroxbuster can add slash behavior and selected suffixes. Keep extension lists
small and relevant to the application stack.

Examples for an API:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/api.txt \
  -x json,yaml
```

Do not enumerate third-party hosts, staging systems, or backup locations
outside the written scope.

---

## 4. Recursion

Feroxbuster can recursively scan discovered directories.

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --depth 2
```

Lower recursion depth reduces traffic and avoids unnecessary discovery:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --depth 1
```

Disable recursion for a focused one-level scan:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --no-recursion
```

Recursive scanning can expand unexpectedly when applications return wildcard,
looping, or generated directories. Validate the target's 404 behavior before
starting.

---

## 5. Status and response filtering

Show or filter specific HTTP status codes:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --status-codes 200,204,301,302,307,401,403
```

Filter known unwanted statuses:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --filter-status 404
```

Filter responses by size:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --filter-size 1234
```

Filter content using regular expressions:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --filter-regex "not found|page unavailable"
```

Filter matching words or lines with the available Feroxbuster options:

```bash
feroxbuster --help
```

Wildcard 404 pages can produce false positives. Identify the baseline first
and validate several discoveries manually.

---

## 6. Request controls

Limit concurrent work:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --threads 10
```

Set a request timeout:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --timeout 10
```

The timeout unit depends on the installed version. Verify the active help:

```bash
feroxbuster --help
```

Limit the request rate:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --rate-limit 5
```

This caps requests per second. The `--scan-limit` option can also limit
concurrent directory scans; check `feroxbuster --help` for the installed
version. `--limit-bars` limits displayed progress bars; it is not a request
limit.

The `--threads` and `--scan-limit` options affect concurrency, while
`--rate-limit` limits request rate. Choose conservative values approved by the
system owner.

### Redirect behavior

Follow HTTP redirects when needed:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --redirects
```

Redirect following can take requests outside the original hostname or scope.
Review redirect destinations and stop if they are not authorized. Link
extraction is controlled separately with `--extract-links`.

Do not disable TLS validation unless testing a controlled laboratory target:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --insecure
```

Disabling verification hides certificate validation behavior and should not be
the default for production assessments.

---

## 7. Discovery and extraction

Extract links found in responses:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --extract-links
```

Extracted links can expand the scan target set. Filter discovery to the
approved host and scheme:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --extract-links \
  --depth 1
```

If Feroxbuster discovers an external host or unexpected redirect, stop and
confirm that it is in scope before continuing.

---

## 8. Headers, cookies, and proxying

Send an authorization header:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --headers "Authorization: Bearer test-token"
```

Send a cookie:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --cookie "session=test-session"
```

Send multiple headers or cookies by repeating supported options where the
installed version allows it.

Use environment or secret-management controls for real credentials instead of
placing them in shell history or source control.

Route traffic through an approved proxy:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --proxy http://127.0.0.1:8080
```

Proxying may expose request and response data. Use only approved, trusted
proxy infrastructure.

---

## 9. Advanced usage

### Options that accept multiple values

Feroxbuster accepts multiple values using repeated flags, comma-separated
values, or space-separated values for supported options. For example:

```bash
feroxbuster -u http://127.0.0.1 \
  -x pdf -x js,html -x php txt json,docx
```

This adds the listed extensions to candidate URLs. The same flexible input
style applies to options such as URLs, headers, status codes, queries, and
size filters. Confirm parsing with the installed version's `--help`.

### Include multiple headers

```bash
feroxbuster -u https://example.com/ \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <test-token>"
```

Use only authorized test credentials. Avoid placing real tokens directly in
shell history or logs.

### IPv6 and non-recursive scan

```bash
feroxbuster -u "http://[::1]/" \
  --no-recursion \
  -vv
```

IPv6 URL literals require square brackets. `-vv` increases verbosity.

### Read authorized URLs from standard input

```bash
cat authorized-urls.txt |
  feroxbuster --stdin --silent \
    --status-codes 200,301,302 \
    --redirects \
    -x js
```

Standard input is useful for a pre-approved URL list. Redirects can lead
outside the original scope; verify destinations before following them.

### Proxy through an approved inspection proxy

Burp-compatible HTTP proxy:

```bash
feroxbuster -u https://example.com/ \
  --proxy http://127.0.0.1:8080
```

SOCKS proxy with proxy-side DNS resolution:

```bash
feroxbuster -u https://example.com/ \
  --proxy socks5h://127.0.0.1:9050
```

Use only a trusted, authorized proxy. HTTPS inspection may require a trusted
test certificate; do not disable certificate validation in production.

### Query parameters and request bodies

Add a query parameter:

```bash
feroxbuster -u https://example.com/ \
  --query "token=<test-value>"
```

Send a JSON request body:

```bash
feroxbuster -u https://example.com/ \
  --data-json '{"mode":"test"}'
feroxbuster -u https://example.com/ \
  --data-json @payload.json
```

Send URL-encoded form data:

```bash
feroxbuster -u https://example.com/ \
  --data-urlencoded 'mode=test'
feroxbuster -u https://example.com/ \
  --data-urlencoded @form-data.txt
```

These options generate application requests and may change server state. Use
only against approved test endpoints with known-safe data.

---

## 10. Output and automation

Save normal output:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --output results.txt
```

Save JSON output:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --json \
  --output results.json
```

Write JSON lines to standard output where supported:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --json
```

Hide progress for scripting:

```bash
feroxbuster -u https://example.com/ \
  -w /path/to/common.txt \
  --silent
```

Output may contain private paths, hostnames, tokens, or service metadata.
Protect it according to assessment policy.

### Validate a redirect baseline

Before a full scan, test a known random path manually:

```bash
curl -i https://example.com/__feroxbuster-validation-do-not-exist__
```

Compare status, location, response size, and response text.

---

## 11. Defensive workflow

1. Confirm written authorization and exact URL scope.
2. Review the target's 404, redirect, and default-error behavior.
3. Begin with a small wordlist and low concurrency.
4. Filter status codes, body size, and repeated markers.
5. Disable recursion for the initial pass.
6. Validate discoveries manually.
7. Correlate WAF, load balancer, application, and server logs.
8. Stop on 429 responses, service degradation, lockouts, or owner request.
9. Remove or protect output and repeat only with approval.

Useful report fields include:

- target URL and authorized base path;
- exact command and Feroxbuster version;
- wordlist identifier and hash;
- concurrency and depth;
- response filters;
- discovered URL;
- HTTP status and content length;
- redirect destination;
- timestamp and source address;
- false-positive validation;
- security impact and remediation status.
