# Zeek

Zeek is a network analysis framework that turns observed traffic into structured
protocol logs. It is useful for network visibility and retrospective analysis.

## Common outputs

| Log | Content |
|---|---|
| `conn.log` | Network connections, endpoints, bytes, duration, and state |
| `dns.log` | DNS queries and responses |
| `http.log` | HTTP method, host, URI, status, and headers |
| `ssl.log` | TLS metadata and certificates |
| `smtp.log` | Mail protocol details |
| `files.log` | Observed files and hash information |
| `notice.log` | Zeek-detected notable activity |

## Common SOC uses

- Identify unusual outbound connections.
- Build domain and host history.
- Review TLS certificate and server details.
- Correlate network flows with endpoint process activity.
- Generate behavioral detections from structured data.

## Investigation workflow

1. Define the time range and known source or destination.
2. Start with connection and protocol logs.
3. Pivot to DNS, HTTP, TLS, or file logs.
4. Correlate the network record with endpoint and identity data.
5. Verify whether a domain or host belongs to an approved service.
6. Preserve relevant log lines and query parameters.

> [!IMPORTANT]
> Deploy Zeek only on authorized capture points and protect generated logs as
> potentially sensitive network evidence.
