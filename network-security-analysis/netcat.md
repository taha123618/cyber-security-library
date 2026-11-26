# Netcat (nc): Networking Reference

Netcat is a command-line networking utility for creating TCP or UDP
connections, starting listeners, transferring data, and diagnosing network
services. Available implementations include OpenBSD `nc`, GNU Netcat, Ncat,
and BusyBox `nc`; command support varies.

> [!IMPORTANT]
> Use Netcat only on systems and networks you own or have explicit permission
> to test. Do not expose listeners to public interfaces or use remote-shell
> features during unauthorized testing.

## Table of contents

1. [Installation and help](#1-installation-and-help)
2. [Create a listener](#2-create-a-listener)
3. [Connect to a service](#3-connect-to-a-service)
4. [TCP and UDP modes](#4-tcp-and-udp-modes)
5. [Test TCP ports](#5-test-tcp-ports)
6. [Test UDP services](#6-test-udp-services)
7. [Transfer files](#7-transfer-files)
8. [Network debugging](#8-network-debugging)
9. [Secure alternatives](#9-secure-alternatives)

---

## 1. Installation and help

Debian or Ubuntu:

```bash
sudo apt update
sudo apt install netcat-openbsd
```

Fedora:

```bash
sudo dnf install nc
```

macOS, using Homebrew:

```bash
brew install netcat
```

Check the installed implementation:

```bash
nc -h
nc -V
which nc
```

---

## 2. Create a listener

Listen on a local TCP port:

```bash
nc -l 127.0.0.1 -p 4444
```

Listen on a specific interface address:

```bash
nc -l 192.168.1.10 -p 4444
```

Listen on all local interfaces:

```bash
nc -l 0.0.0.0 -p 4444
```

Avoid binding to `0.0.0.0` unless every network interface is authorized. A
loopback or specific-interface listener is safer for local tests.

### Accept one connection

OpenBSD Netcat commonly exits after one connection:

```bash
nc -l 127.0.0.1 -p 4444
```

Ncat can keep a listener open for multiple sessions:

```bash
ncat -l 127.0.0.1 -p 4444 --keep-open
```

---

## 3. Connect to a service

Connect to a TCP service:

```bash
nc 192.168.1.10 80
```

Send an HTTP request:

```bash
printf 'GET / HTTP/1.1\r\nHost: 192.168.1.10\r\nConnection: close\r\n\r\n' |
  nc 192.168.1.10 80
```

Choose IPv4 or IPv6 explicitly:

```bash
nc -4 192.168.1.10 22
nc -6 2001:db8::10 22
```

Set a connection timeout:

```bash
nc -w 5 192.168.1.10 443
```

---

## 4. TCP and UDP modes

### TCP

TCP is the default in many Netcat implementations:

```bash
nc 192.168.1.10 443
```

Ncat provides an explicit TCP option:

```bash
ncat --tcp 192.168.1.10 443
```

### UDP

Use `-u` for UDP:

```bash
nc -u 192.168.1.10 53
```

Start a UDP listener:

```bash
nc -u -l 127.0.0.1 -p 5000
```

UDP has no connection handshake, so a successful send does not prove that an
application is listening. Successful service responses provide stronger
verification.

---

## 5. Test TCP ports

Test one port:

```bash
nc -zv 192.168.1.10 22
```

Test several ports:

```bash
nc -zv 192.168.1.10 22 80 443
```

Test a port range if supported:

```bash
nc -zv 192.168.1.10 20-25
```

Verbose port testing is useful for:

- confirming a firewall allow rule;
- checking NAT translation;
- validating a service after deployment;
- distinguishing a refused connection from a timeout.

Packet loss, filtering, routing, or service availability can produce an unclear
timeout. Correlate with firewall and application logs.

---

## 6. Test UDP services

Send a single UDP test packet:

```bash
printf 'test\n' | nc -u -w 2 192.168.1.10 5000
```

Because UDP does not guarantee delivery or acknowledgement, the receiving
system should record the packet or return a known application response.

For DNS troubleshooting, use a protocol-specific tool such as `dig`:

```bash
dig @192.168.1.53 example.com
```

---

## 7. Transfer files

### Sender and receiver

Start a receiver on the destination:

```bash
nc -l 127.0.0.1 -p 9000 > received-file.bin
```

Send a file from the source:

```bash
nc -w 3 127.0.0.1 9000 < source-file.bin
```

Netcat provides no encryption or authentication. Use it only on a trusted,
controlled network and verify the transfer.

Verify both copies:

```bash
sha256sum source-file.bin
sha256sum received-file.bin
```

On macOS or systems using `shasum`:

```bash
shasum -a 256 source-file.bin
shasum -a 256 received-file.bin
```

The hashes should match.

### Text exchange

Listener:

```bash
nc -l 127.0.0.1 -p 9001
```

Sender:

```bash
printf 'hello\n' | nc 127.0.0.1 9001
```

---

## 8. Network debugging

### Inspect local listeners

Linux:

```bash
ss -ltn
ss -lun
```

macOS:

```bash
netstat -an
```

Then test connectivity to the selected port with Netcat.

### Verbose connection testing

```bash
nc -v 192.168.1.10 22
```

### Capture received bytes

```bash
nc -l 127.0.0.1 -p 9002 > received.txt
```

### Send text from a file

```bash
nc -w 3 192.168.1.10 9002 < request.txt
```

---

## 9. Secure alternatives

Netcat is neither encrypted nor authenticated. For real data transfer, prefer:

```bash
# Copy a file over SSH
scp source-file.bin user@host:/secure/destination/

# Copy with rsync over SSH
rsync -avP -e ssh source-file.bin user@host:/secure/destination/

# Create an encrypted remote session
ssh user@host
```

For hardened listeners and additional features, use Ncat:

```bash
ncat --ssl -l 127.0.0.1 -p 4444
ncat --ssl 127.0.0.1 4444
```

TLS support improves transport security, but certificate validation, key
management, authentication, and firewall scope still require careful
configuration.

## Safe operational checklist

- bind listeners only to the required interface;
- close listeners after testing;
- prefer loopback for local demonstrations;
- use firewall rules and network segmentation;
- never transmit credentials or sensitive data without encryption;
- verify files with hashes;
- document source, destination, authorization, and timestamps;
- stop if traffic affects production availability.
