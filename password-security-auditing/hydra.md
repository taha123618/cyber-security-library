# Hydra: Password Audit Guide

Hydra is an online password-auditing tool used to test whether authentication
services enforce strong credentials and effective login controls.

> [!IMPORTANT]
> Run Hydra only against systems you own or have explicit written permission
> to test. Online password guessing can lock accounts, trigger alerts,
> overload services, or violate laws and provider policies. Establish the
> target scope, approved accounts, wordlists, request limits, and stop
> conditions before testing.

## Table of contents

1. [Before testing](#1-before-testing)
2. [Basic syntax](#2-basic-syntax)
3. [Username and password inputs](#3-username-and-password-inputs)
4. [HTTP form testing](#4-http-form-testing)
5. [SSH testing](#5-ssh-testing)
6. [Other common protocols](#6-other-common-protocols)
7. [Performance and safety](#7-performance-and-safety)
8. [Output and resume](#8-output-and-resume)
9. [Defensive validation](#9-defensive-validation)

---

## 1. Before testing

A controlled password test should include:

- written authorization and exact target scope;
- a maintenance window and test schedule;
- approved usernames and credential lists;
- account-lockout and rate-limit thresholds;
- a maximum number of attempts;
- emergency stop and service-owner contacts;
- authorization to use any third-party service or wordlist.

Do not test public targets or use leaked credential lists without permission.
Generated test accounts and organization-approved weak passwords are safer
than real employee credentials.

---

## 2. Basic syntax

```bash
hydra [login options] [password options] [target] [service] [service options]
```

Common login options:

| Option | Purpose |
|---|---|
| `-l LOGIN` | Try one username |
| `-L FILE` | Try usernames from a file |
| `-p PASSWORD` | Try one password |
| `-P FILE` | Try passwords from a file |
| `-C FILE` | Try username-password pairs from a file |
| `-t TASKS` | Set concurrent connection tasks |
| `-w TIME` | Set response timeout |
| `-W TIME` | Set delay between connecting |
| `-f` | Stop after the first valid login |
| `-F` | Stop after the first valid login for any host |
| `-V` | Show every attempt |
| `-vV` | Enable very verbose output |
| `-I` | Skip resume-restoration information |
| `-o FILE` | Write results to a file |

List supported modules:

```bash
hydra -h
```

---

## 3. Username and password inputs

Try one controlled username and password combination:

```bash
hydra -l testuser -p Test-Password-2026 <target> ssh
```

Try multiple approved usernames:

```bash
hydra -L users.txt -p Test-Password-2026 <target> ssh
```

Try a test wordlist with one username:

```bash
hydra -l testuser -P test-passwords.txt <target> ssh
```

Try pairs from a file instead of generating every username-password
combination:

```bash
hydra -C credential-pairs.txt <target> ssh
```

The pair file format is:

```text
username:password
```

Keep wordlists, credentials, and scan output protected. A password list
containing real credentials must not be committed to source control or shared
through plaintext logs.

---

## 4. HTTP form testing

Hydra can test an HTML login form when the request method, field names, target
path, and failure condition are known.

```bash
hydra -l testuser -P test-passwords.txt \
  <target> http-post-form \
  "/login:username=^USER^&password=^PASS^:F=invalid credentials"
```

The module syntax is:

```text
"/path:request-body:failure-or-success-condition"
```

Placeholder meanings:

| Placeholder | Meaning |
|---|---|
| `^USER^` | Substitute the current username |
| `^PASS^` | Substitute the current password |

Use `F=` to indicate text returned when authentication fails:

```bash
hydra -l testuser -P test-passwords.txt \
  <target> http-post-form \
  "/login:username=^USER^&password=^PASS^:F=Login failed"
```

Use `S=` instead when a successful response contains known text:

```bash
hydra -l testuser -P test-passwords.txt \
  <target> http-post-form \
  "/login:username=^USER^&password=^PASS^:S=Welcome"
```

For HTTPS:

```bash
hydra -l testuser -P test-passwords.txt \
  <target> https-post-form \
  "/login:username=^USER^&password=^PASS^:F=invalid credentials"
```

Additional practical controls include:

- use a dedicated test account;
- capture one browser request to identify the correct path and fields;
- account for CSRF tokens, rate limiting, redirects, and cookies;
- verify failure text is unique and not present on page-wide errors;
- stop before lockout thresholds are reached.

Do not copy CAPTCHA bypasses or authentication workarounds unless they are
explicitly included in the authorization and test plan.

---

## 5. SSH testing

Before testing SSH, confirm that the account and source address are approved.

```bash
hydra -l testuser -P test-passwords.txt -t 4 -W 3 <target> ssh
```

Use conservative task and wait settings, especially for Internet-facing or
production systems. SSH throttling and account lockout can affect availability.

Keys are usually preferable to passwords. After testing, disable or remove
temporary accounts and validate SSH hardening:

- disable password authentication where appropriate;
- require multi-factor authentication;
- restrict allowed users;
- use an allowlist for source addresses;
- enforce fail2ban or equivalent controls;
- monitor authentication logs.

---

## 6. Other common protocols

Examples:

```bash
hydra -l testuser -P test-passwords.txt <target> ftp
hydra -l testuser -P test-passwords.txt <target> rdp
hydra -L users.txt -P test-passwords.txt <target> smb
hydra -l testuser -P test-passwords.txt <target> mysql
hydra -l testuser -P test-passwords.txt <target> postgres
```

Use a service module only when it is part of the written scope. Protocol
support and module names depend on the installed Hydra build.

View modules or usage for a protocol:

```bash
hydra -U <service>
```

---

## 7. Performance and safety

### Limit concurrent tasks

```bash
hydra -t 1 -l testuser -P test-passwords.txt <target> ssh
hydra -t 4 -l testuser -P test-passwords.txt <target> http-post-form \
  "/login:username=^USER^&password=^PASS^:F=invalid"
```

Lower values reduce service impact but make testing slower.

### Add response and connection delays

```bash
hydra -l testuser -P test-passwords.txt -w 10 -W 5 <target> ssh
```

- `-w` controls response wait timeout behavior.
- `-W` adds a delay between connecting tasks.

The exact behavior varies by module, so start conservatively and monitor the
target.

### Stop after success

```bash
hydra -l testuser -P test-passwords.txt -f <target> ssh
```

Use `-f` to stop after the first valid combination. This minimizes unnecessary
attempts and evidence collection.

### Verbose auditing

```bash
hydra -l testuser -P test-passwords.txt -V <target> ssh
hydra -l testuser -P test-passwords.txt -vV <target> ssh
```

Verbose mode is useful for confirming that Hydra is matching the correct
failure or success condition. It may expose credentials in terminal history or
captured logs, so treat output as sensitive.

---

## 8. Output and resume

Write successful results and run details to a protected file:

```bash
hydra -l testuser -P test-passwords.txt -o hydra-results.txt <target> ssh
```

Hydra may retain resume information for interrupted tasks. Use an isolated
workspace and remove generated files when they are no longer required.

Do not disable resume behavior unless the test plan requires it:

```bash
hydra -I -l testuser -P test-passwords.txt <target> ssh
```

Keep output files:

- outside source control;
- access-controlled;
- encrypted when stored;
- limited to the approved assessment team;
- deleted on the agreed retention schedule.

---

## 9. Defensive validation

After the assessment, confirm that controls worked as approved:

1. Review authentication and lockout logs.
2. Verify rate limiting or throttling activated as intended.
3. Confirm no account was locked beyond the agreed threshold.
4. Validate MFA and password policy behavior.
5. Remove test users and temporary credentials.
6. Record the exact scope, duration, attempts, and findings.
7. Report remediations and re-test only as authorized.

Recommended report fields include:

- target and authorization reference;
- source address;
- protocol and service;
- test account;
- wordlist hash or identifier;
- request or attempt count;
- first successful attempt, if authorized;
- lockout and alert behavior;
- service impact;
- remediation and retest status.
