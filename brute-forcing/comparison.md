# Web Content Brute-Forcing: Gobuster vs. ffuf vs. Feroxbuster

This guide compares three tools for authorized web content discovery. They use
wordlists to test URLs or request variations; this is sometimes called
**content brute-forcing** or **forced browsing**. In this folder, “brute
forcing” refers to finding web paths and request variations, not guessing
passwords.

> [!IMPORTANT]
> These tools do not perform password cracking. Use them only against systems
> you own or have explicit permission to test. Broad wordlists, recursion,
> high request rates, and authentication testing can generate significant
> traffic or affect service availability.

## Video overview

[![Watch the web content brute-forcing tools comparison on YouTube](https://img.youtube.com/vi/OWtBG903dtg/hqdefault.jpg)](https://youtu.be/OWtBG903dtg?si=LOQljTJQByuZ3LV5)

## At a glance

| Tool | Written in | Strongest fit | Choose it when |
|---|---|---|---|
| [Gobuster](./gobuster.md) | Go | Straightforward enumeration across several modes | You want a simple CLI for directories, DNS, virtual hosts, or buckets |
| [ffuf](./ffuf.md) | Go | Flexible HTTP request fuzzing and response filtering | You need to place `FUZZ` in URLs, headers, query parameters, or request bodies |
| [Feroxbuster](./feroxbuster.md) | Rust | Recursive web content discovery | You want recursion and link extraction as part of a content-discovery workflow |

There is no universally fastest or “best” option. Results depend on the target,
network, wordlist, filters, concurrency, and configuration. Benchmark only in
a controlled environment and within the approved traffic budget.

## Feature comparison

| Capability | Gobuster | ffuf | Feroxbuster |
|---|---|---|---|
| Directory and file discovery | Yes (`dir`) | Yes, using `FUZZ` in the URL | Yes |
| Recursive discovery | Supported, with version-specific options | Supported, requires configuration | A core workflow |
| DNS subdomain discovery | Yes (`dns`) | Not its primary mode | Not its primary mode |
| Virtual-host testing | Yes (`vhost`) | Yes, by fuzzing the `Host` header | HTTP header support |
| Query and request-body fuzzing | Limited compared with ffuf | Strong flexible support | Supports request customization |
| Response matching and filtering | Status and length options | Extensive matchers and filters | Status, size, and content filters |
| Input and output automation | Standard output and output files | JSON, files, and flexible workflow integration | JSON, files, and standard input |

Check each tool's current help output; flags and behavior can change between
releases.

## Which one should you choose?

### Choose Gobuster for a simple multi-mode utility

Gobuster is a good starting choice when you want one uncomplicated command-line
tool for common directory enumeration, DNS wordlist checks, or virtual-host
testing. Its dedicated modes make common tasks easy to recognize.

See the [Gobuster guide](./gobuster.md).

### Choose ffuf for flexible HTTP fuzzing

ffuf is the most flexible choice when the test requires substituting values in
different request locations, such as a URL path, header, query parameter, or
request body. Its match and filter options are useful when the application
returns noisy or uniform responses.

See the [ffuf guide](./ffuf.md).

### Choose Feroxbuster for recursive content discovery

Feroxbuster is a strong choice when recursive discovery and extracted links
are central to the task. Its workflow is oriented toward finding and following
content paths.

See the [Feroxbuster guide](./feroxbuster.md).

## Practical recommendations

- **First content-discovery pass:** use Gobuster or Feroxbuster with a small
  wordlist, shallow or disabled recursion, and a conservative request limit.
- **Recursive discovery:** prefer Feroxbuster when its recursion and link
  extraction behavior fit the test.
- **Custom request variation:** prefer ffuf when fuzzing a specific header,
  parameter, or harmless request-body value.
- **DNS or multi-mode checks:** use Gobuster's dedicated modes when those
  checks are explicitly in scope.
- **Noisy or stateful application:** use the lowest useful rate, a short
  runtime, and test-only data; coordinate with the service owner.
- **Finding validation:** confirm discoveries manually and compare them with
  the application's normal not-found and redirect behavior.

## Content discovery is not password brute-forcing

Gobuster, ffuf, and Feroxbuster are primarily used for web content and request
variation discovery. They are not password-cracking tools. Avoid sending
credential guesses through these tools unless a separate, explicit
authorization covers authentication testing and account-lockout safeguards.

## Safe comparison checklist

To compare tools fairly in a lab:

1. Use the same local test application, URL scope, and wordlist.
2. Set equivalent request-rate and concurrency limits.
3. Use comparable status and response-size filters.
4. Record tool versions, elapsed time, requests, errors, and verified results.
5. Stop if the application degrades or the test exceeds its approved budget.

Do not compare tools by raw speed alone; accuracy, false positives, impact,
and usefulness of the output matter as much as throughput.
