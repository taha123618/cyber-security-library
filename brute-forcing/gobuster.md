# Gobuster: Content and Subdomain Enumeration

Gobuster is a high-speed directory, DNS, virtual-host, TFTP, and cloud-bucket
enumeration tool written in Go.

> [!IMPORTANT]
> Enumerate only systems you own or have explicit written permission to test.
> High request rates can trigger alerts, consume infrastructure resources,
> or violate provider policies. Confirm the target scope and rate limit before
> starting.

## Table of contents

1. [Installation and help](#1-installation-and-help)
2. [Directory enumeration](#2-directory-enumeration)
3. [Common directory options](#3-common-directory-options)
4. [DNS enumeration](#4-dns-enumeration)
5. [Virtual-host enumeration](#5-virtual-host-enumeration)
6. [S3 bucket enumeration](#6-s3-bucket-enumeration)
7. [TFTP enumeration](#7-tftp-enumeration)
8. [Output and automation](#8-output-and-automation)
9. [Defensive workflow](#9-defensive-workflow)

---

## 1. Installation and help

Install Gobuster with Go:

```bash
go install github.com/OJ/gobuster/v3@latest
```

Confirm that the binary is available:

```bash
gobuster version
gobuster help
gobuster dir --help
gobuster dns --help
gobuster vhost --help
```

Gobuster modes include:

| Mode | Purpose |
|---|---|
| `dir` | Discover directories and files |
| `dns` | Discover DNS subdomains |
| `vhost` | Discover virtual hosts |
| `s3` | Check for exposed S3-style buckets |
| `fuzz` | Replace a marker in a URL or header |
| `tftp` | Enumerate files on a TFTP server |
| `gcs` | Check Google Cloud Storage buckets |

---

## 2. Directory enumeration

### Basic directory scan

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt
```

This sends paths such as:

```text
/admin
/api
/backup
/login
```

### Include file extensions

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --extensions php,html,json
```

### Scan a known base path

```bash
gobuster dir \
  --url https://example.com/application/ \
  --wordlist /path/to/common.txt
```

### Use HTTP basic authentication

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --username testuser \
  --password "test-password"
```

Prefer environment variables or a secret manager rather than plaintext command
history for real credentials.

### Add a request header

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --header "X-Assessment-Key: example-value"
```

Repeat `--header` for additional headers.

### Search for API-style paths

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/api.txt \
  --extensions json,yaml \
  --exclude-length 0
```

Only scan endpoints included in the authorization and stop if an API begins
rejecting or throttling requests.

---

## 3. Common directory options

### Status codes

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --status-codes 200,204,301,302,307,401,403
```

The default status-code list depends on the installed Gobuster version.
Explicit values make test behavior reproducible.

### Exclude response lengths

If many paths return the same custom 404 page:

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --exclude-length 1234
```

Use several probes before treating a response length as a false positive.

### Pattern matching

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --include-length
```

Gobuster also supports negating patterns and filtering known noise with status
and length options. Always validate candidates manually.

### Recursive enumeration

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --recursive
```

Recursive mode can produce substantial traffic and should be limited to the
approved depth:

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --recursive \
  --recursive-parent
```

Check current help for exact recursive options supported by the installed
version.

### Threads and timeout

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --threads 10 \
  --timeout 10s
```

Lower thread counts reduce impact. Test a small prefix first and increase only
with target-owner approval.

### No TLS verification

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --no-tls-validation
```

Use this only for controlled lab targets with internal certificates. It is less
secure and may hide certificate misconfiguration findings.

### Remove extension or trailing-slash noise

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --no-error
```

### Quiet and verbose output

```bash
gobuster dir --quiet \
  --url https://example.com/ \
  --wordlist /path/to/common.txt

gobuster dir --verbose \
  --url https://example.com/ \
  --wordlist /path/to/common.txt
```

`--quiet` hides progress details, while `--verbose` provides more request
information.

---

## 4. DNS enumeration

DNS mode tests subdomains from a wordlist.

```bash
gobuster dns \
  --domain example.com \
  --wordlist /path/to/subdomains.txt
```

### Show CNAME records

```bash
gobuster dns \
  --domain example.com \
  --wordlist /path/to/subdomains.txt \
  --show-cname
```

### Show IP addresses

```bash
gobuster dns \
  --domain example.com \
  --wordlist /path/to/subdomains.txt \
  --show-ips
```

### Use a custom resolver

```bash
gobuster dns \
  --domain example.com \
  --wordlist /path/to/subdomains.txt \
  --resolver 9.9.9.9
```

Confirm that DNS testing is allowed. A valid DNS name does not automatically
grant permission to test the associated service.

---

## 5. Virtual-host enumeration

Virtual-host enumeration sends HTTP requests with alternate `Host` headers.

```bash
gobuster vhost \
  --url https://example.com/ \
  --wordlist /path/to/subdomains.txt
```

For a virtual host that resolves to a test IP:

```bash
gobuster vhost \
  --url https://192.0.2.10/ \
  --domain example.com \
  --wordlist /path/to/subdomains.txt \
  --append-domain
```

Options differ between Gobuster releases. Verify the exact syntax:

```bash
gobuster vhost --help
```

Virtual-host false positives are common when the server returns a shared
status code or default page. Compare response lengths and inspect stable
response markers.

---

## 6. S3 bucket enumeration

The `s3` mode checks public cloud bucket names from a wordlist.

```bash
gobuster s3 \
  --wordlist /path/to/bucket-names.txt
```

Use naming patterns that belong to the authorized organization. Do not upload,
modify, or expose cloud objects merely to test access.

The `gcs` mode performs a similar check for Google Cloud Storage buckets:

```bash
gobuster gcs \
  --wordlist /path/to/bucket-names.txt
```

Do not enumerate unrelated third-party bucket names or public cloud resources.

---

## 7. TFTP enumeration

TFTP mode can retrieve filenames from a TFTP server:

```bash
gobuster tftp \
  --server 192.0.2.10 \
  --wordlist /path/to/tftp-files.txt
```

TFTP commonly lacks authentication and may expose configuration or
boot information. Only test systems explicitly included in scope and do not
download sensitive files beyond the assessment requirement.

---

## 8. Output and automation

### Save normal output

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --output gobuster-dir.txt
```

Gobuster supports JSON output in recent versions:

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --output gobuster-dir.json \
  --format json
```

Check the installed version because JSON support and flag spelling may differ
between releases:

```bash
gobuster dir --help
gobuster --help
```

Protect output files because they may contain internal names, URLs, and
authentication evidence.

### Delay or packet-limit testing

```bash
gobuster dir \
  --url https://example.com/ \
  --wordlist /path/to/common.txt \
  --threads 5 \
  --timeout 15s
```

Use low thread counts, a reasonable timeout, and a pre-approved maximum runtime.
Monitor 429, 403, timeout, and account-lockout responses.

---

## 9. Defensive workflow

1. Confirm authorization, scope, and rate limits.
2. Start with a small wordlist and low thread count.
3. Identify default 404 behavior and response-length noise.
4. Validate candidates manually instead of trusting status codes alone.
5. Compare successful responses with content length and stable markers.
6. Correlate application, WAF, CDN, and server logs.
7. Stop on lockouts, outages, unexplained 429 responses, or owner requests.
8. Remove or protect generated findings and retest only with approval.

Useful report fields include:

- target URL or base domain;
- Gobuster mode and exact command;
- wordlist identifier and hash;
- thread count and timeout;
- discovered URL or host;
- response status and content length;
- source IP and timestamp;
- false-positive validation;
- security impact;
- remediation and retest state.
