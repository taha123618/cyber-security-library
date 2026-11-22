# ffuf: Web Fuzzing Reference

`ffuf` (Fuzz Faster U Fool) is a fast web fuzzer written in Go. It substitutes
the `FUZZ` keyword in a URL, header, or request body with values from an input
wordlist or generator.

Official resources:

- [ffuf GitHub repository and README](https://github.com/ffuf/ffuf)
- [Latest releases](https://github.com/ffuf/ffuf/releases)
- [ffuf wiki](https://github.com/ffuf/ffuf/wiki)

> [!IMPORTANT]
> Use ffuf only against systems you own or have explicit written permission
> to test. Fuzzing generates many requests and can trigger alerts, cause
> account lockouts, or affect service availability. Define the allowed
> targets, request rate, test data, time window, and stop conditions first.
> The examples below use a local test service.

## Table of contents

1. [Installation](#1-installation)
2. [How ffuf works](#2-how-ffuf-works)
3. [Directory and file discovery](#3-directory-and-file-discovery)
4. [Filtering and matching results](#4-filtering-and-matching-results)
5. [Query parameters](#5-query-parameters)
6. [Headers and virtual hosts](#6-headers-and-virtual-hosts)
7. [POST request bodies](#7-post-request-bodies)
8. [Rate, concurrency, and recursion](#8-rate-concurrency-and-recursion)
9. [Output and configuration](#9-output-and-configuration)
10. [Safe testing workflow](#10-safe-testing-workflow)

---

## 1. Installation

Install with Homebrew:

```bash
brew install ffuf
```

Install with Go:

```bash
go install github.com/ffuf/ffuf/v2@latest
```

Windows users can install with Winget or Scoop:

```powershell
winget install ffuf.ffuf
scoop install ffuf
```

Check the installed version and command options:

```bash
ffuf -V
ffuf -h
```

For official binaries, use the [project releases](https://github.com/ffuf/ffuf/releases).

---

## 2. How ffuf works

ffuf replaces the case-sensitive marker `FUZZ` with each input value. The
marker can appear in supported request locations, including:

- the URL;
- an HTTP header;
- a query parameter;
- POST data.

Basic command shape:

```bash
ffuf -w /path/to/wordlist.txt -u http://127.0.0.1:8080/FUZZ
```

The default wordlist is not implied; provide one with `-w`. Use a small,
purpose-built list for initial testing.

---

## 3. Directory and file discovery

Test paths on a local application:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -t 5 \
  -rate 10 \
  -maxtime 60
```

Try a defined set of file extensions:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -e .html,.json,.txt \
  -t 5 \
  -rate 10 \
  -maxtime 60
```

The examples limit concurrency, request rate, and runtime. Use lower limits
for fragile test applications.

---

## 4. Filtering and matching results

By default, ffuf matches a set of common HTTP response codes. Use match and
filter options to reduce known noise.

Match specific status codes:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc 200,204,301,302
```

Filter a known not-found status:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -fc 404
```

Filter responses by size, word count, line count, or regular expression:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -fs 1234 \
  -fw 20 \
  -fl 12 \
  -fr "not found"
```

Use only filters that correspond to a verified baseline response. A size or
status code by itself does not prove that a resource exists.

Automatically calibrate baseline filters:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -ac \
  -t 5 \
  -rate 10
```

Calibration makes additional requests; keep it within the authorized test
budget.

---

## 5. Query parameters

Fuzz a parameter name:

```bash
ffuf -w /path/to/parameter-names.txt \
  -u 'http://127.0.0.1:8080/search.php?FUZZ=test' \
  -t 5 \
  -rate 10
```

Fuzz a value for a known parameter:

```bash
ffuf -w /path/to/test-values.txt \
  -u 'http://127.0.0.1:8080/search.php?q=FUZZ' \
  -t 5 \
  -rate 10
```

Use harmless test values and an application designed for testing. Do not use
payload lists intended to bypass authentication, execute commands, or exploit
vulnerabilities.

---

## 6. Headers and virtual hosts

Fuzz a header value on a local test service:

```bash
ffuf -w /path/to/test-values.txt \
  -u http://127.0.0.1:8080/ \
  -H 'X-Test-Value: FUZZ' \
  -t 5 \
  -rate 10
```

Send multiple fixed headers:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -H 'Accept: application/json' \
  -H 'X-Test-Environment: local'
```

Test virtual-host routing only for a host and server explicitly included in
scope:

```bash
ffuf -w /path/to/approved-hostnames.txt \
  -u http://127.0.0.1:8080/ \
  -H 'Host: FUZZ.lab.example' \
  -mc 200,301,302 \
  -t 5 \
  -rate 10
```

Compare results against the default virtual-host response to identify
false positives.

---

## 7. POST request bodies

Fuzz a harmless form value on a local test endpoint:

```bash
ffuf -w /path/to/test-values.txt \
  -X POST \
  -d 'mode=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8080/test \
  -t 5 \
  -rate 10
```

Use fixed, non-sensitive test accounts and data when a login or stateful
endpoint is explicitly part of the assessment. Stop if requests cause
unexpected state changes or failures.

---

## 8. Rate, concurrency, and recursion

Important controls:

| Option | Purpose |
|---|---|
| `-t N` | Set concurrent worker threads |
| `-rate N` | Limit requests per second |
| `-p N` | Add a delay between requests |
| `-maxtime N` | Limit total run time in seconds |
| `-maxtime-job N` | Limit each recursive job in seconds |
| `-recursion` | Enable recursive discovery |
| `-recursion-depth N` | Limit recursion depth |
| `-sf` | Stop when most responses are `403 Forbidden` |
| `-se` | Stop on spurious errors |
| `-sa` | Stop on all error cases |

Use recursion only when it is approved and needed:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -t 5 \
  -rate 10 \
  -maxtime 60
```

Recursive mode requires `FUZZ` at the end of the URL. Avoid high concurrency
or broad recursive scans against production systems.

---

## 9. Output and configuration

Save results in JSON:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -json \
  -o results.json
```

Save results in the default human-readable format:

```bash
ffuf -w /path/to/paths.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -o results.txt
```

Use `-of` to choose a supported output format. Check `ffuf -h` for options
available in the installed version.

Load a configuration file:

```bash
ffuf -config /path/to/ffufrc
```

The project provides an example configuration:

- [ffufrc.example](https://github.com/ffuf/ffuf/blob/master/ffufrc.example)

Configuration files may contain headers, cookies, or credentials. Keep them
out of source control and restrict file permissions.

---

## 10. Safe testing workflow

1. Confirm written authorization, hostnames, and allowed paths.
2. Start with a local or dedicated test environment.
3. Use a small wordlist and low `-t` and `-rate` values.
4. Establish baseline responses and apply only verified filters.
5. Set a maximum runtime and stop behavior.
6. Monitor application, proxy, and security logs during testing.
7. Stop on service degradation, unexpected state changes, or owner request.
8. Protect output files and redact sensitive values from reports.

For complete, version-specific information, use the [official ffuf
repository](https://github.com/ffuf/ffuf) and its linked
[wiki](https://github.com/ffuf/ffuf/wiki).
