# Lab 29 – DNS Traffic Analysis and DNS Security Investigation

## 1. Executive Summary

A 60-second DNS traffic capture was collected and analyzed using Wireshark and TShark in an authorized educational environment.

The capture contained 34 DNS packets: 17 queries and 17 responses. Both UDP and TCP DNS traffic were observed. All 17 decoded DNS responses had the response code NOERROR.

The investigation identified multiple DNS record types, including A, AAAA, MX, TXT, and HTTPS. No confirmed DNS tunnelling or malicious DNS activity was established by this limited capture.

## 2. Objectives

- Capture DNS traffic from the active network interface.
- Identify DNS queries and corresponding responses.
- Analyze DNS record types and answer counts.
- Examine DNS response codes and TTL values.
- Compare DNS traffic over UDP and TCP.
- Inspect TXT records and identify potential information disclosure through DNS metadata.
- Preserve evidence while avoiding publication of raw network traffic.

## 3. Tools and Environment

| Component | Version / Detail |
|---|---|
| Operating system | Windows |
| Wireshark | 4.6.10 |
| TShark | 4.6.10 |
| Npcap | 1.90 |
| Shell | PowerShell |
| Capture interface | Wi-Fi |

## 4. Capture Methodology

A 60-second capture was performed using TShark with the capture filter:

`port 53`

The resulting PCAPNG file was saved locally:

`captures/dns-traffic-capture.pcapng`

The capture was subsequently analyzed using Wireshark display filters and TShark field extraction.

## 5. Capture Statistics

| Metric | Observed |
|---|---:|
| Total DNS packets | 34 |
| DNS queries | 17 |
| DNS responses | 17 |
| UDP DNS packets | 26 |
| TCP DNS packets | 8 |
| Successful response codes (NOERROR) | 17 |

## 6. DNS Query Analysis

The deliberately generated lookups covered three test domains:

- example.com
- cloudflare.com
- wikipedia.org

A, AAAA, MX, and TXT queries were generated for these domains.

Additional background queries were observed during the capture, including:

- p2p-bom2.discovery.steamserver.net – A query
- chatgpt.com – HTTPS, AAAA, and A queries
- An additional cloudflare.com TXT query

These background requests demonstrate that DNS captures can contain application and browsing metadata beyond the traffic intentionally generated for a test.

## 7. DNS Record Analysis

The following record types were observed:

| Record type | Numeric type | Purpose |
|---|---:|---|
| A | 1 | IPv4 address |
| MX | 15 | Mail exchange |
| TXT | 16 | Text-based DNS information |
| AAAA | 28 | IPv6 address |
| HTTPS | 65 | HTTPS service information |

### 7.1 Address Records

A and AAAA responses contained IPv4 and IPv6 addresses for the queried domains.

### 7.2 Mail Exchange Records

MX responses were observed for the three deliberately tested domains. These records identify mail-exchange destinations.

### 7.3 TXT Records

TXT responses contained SPF policies and domain/service verification information.

Observed answer counts included:

- example.com: 2 TXT answers.
- cloudflare.com: an initial response with zero answers, followed by a separate TCP response with 30 TXT answers.
- wikipedia.org: 3 TXT answers.

The cloudflare.com response with zero answers had NOERROR status. This indicates that the DNS response itself was successful, even though it contained no answers.

TXT records can expose publicly queryable configuration and verification information. Their presence alone does not establish a security vulnerability.

### 7.4 HTTPS Record

An HTTPS-type DNS response (type 65) was observed for chatgpt.com.

## 8. DNS Response-Code Analysis

All 17 observed DNS responses returned:

`RCODE 0 – NOERROR`

No NXDOMAIN or other DNS error response was identified in the decoded response-code output.

A separate detailed inspection of frame 69 confirmed that the chatgpt.com A response had RCODE 0 and contained two IPv4 answers.

## 9. DNS Transport Analysis

The capture contained:

- 26 DNS packets over UDP.
- 8 DNS packets over TCP.

DNS-over-TCP traffic included a cloudflare.com TXT exchange and chatgpt.com DNS exchanges.

The cloudflare.com TCP TXT response contained 30 answers. The observed traffic confirms that DNS communication in this capture was not limited to UDP.

## 10. TTL Analysis

DNS response TTL values varied across the observed records.

Examples included:

- example.com A records: 180 seconds.
- cloudflare.com MX records: 1800 seconds.
- wikipedia.org TXT records: 600 seconds.
- chatgpt.com A records: 8 seconds.

TTL values determine how long DNS answers may remain cached. Different values can reflect the DNS provider's record configuration and caching strategy.

## 11. Security and Privacy Observations

### 11.1 DNS Metadata Exposure

DNS queries reveal requested domain names to systems that can observe the DNS traffic. Such metadata can disclose application and browsing activity.

### 11.2 TXT Record Information

TXT responses can expose SPF policies and domain-verification information. Security teams should review published records and remove obsolete verification entries where appropriate.

### 11.3 Background Traffic

The capture included unrelated application-generated DNS requests. This is an important reason to inspect capture scope and protect raw packet files.

### 11.4 DNS Tunnelling

No confirmed evidence of DNS tunnelling was established. A short capture cannot rule out DNS tunnelling or other DNS-based threats in a broader environment.

### 11.5 Encrypted DNS Limitations

The capture used a port 53 filter. It therefore does not provide a comprehensive assessment of DNS-over-HTTPS or DNS-over-TLS traffic.

## 12. Evidence Collected

The screenshots are stored in the `screenshots` directory:

1. `01-dns-queries-and-responses.png`
2. `02-dns-query-types.png`
3. `03-dns-over-tcp.png`

The original PCAPNG file is retained locally in `captures/`. The repository `.gitignore` excludes `.pcap` and `.pcapng` files to reduce accidental exposure of network metadata.

## 13. Conclusion

This practical investigation demonstrated DNS query and response analysis, record-type identification, response-code verification, TTL inspection, and UDP/TCP transport analysis.

The results also highlighted the privacy implications of DNS metadata and the importance of protecting packet captures. No confirmed malicious DNS activity was identified within the limited scope of the captured traffic.

## 14. Skills Demonstrated

- DNS traffic capture and analysis
- Wireshark display filtering
- TShark command-line analysis
- DNS record identification
- DNS response-code interpretation
- UDP and TCP protocol analysis
- TTL and DNS answer inspection
- TXT record security awareness
- Network evidence collection
- Technical documentation and reporting

## 15. Advanced DNS Threat Hunting

### 15.1 Query Pattern Analysis

An additional review of the 17 DNS queries identified the following repeated query counts:

| Queried domain | Query count |
|---|---:|
| cloudflare.com | 5 |
| wikipedia.org | 4 |
| example.com | 4 |
| chatgpt.com | 3 |
| p2p-bom2.discovery.steamserver.net | 1 |

The longest queried name was `p2p-bom2.discovery.steamserver.net`, with 34 characters. The repeated queries were consistent with the deliberate record-type tests and observed background traffic. Repetition alone does not establish malicious activity.

### 15.2 DNS Response Size and Answer Analysis

All 17 DNS responses returned RCODE 0 (NOERROR).

The largest observed response was a Cloudflare TXT response containing 30 answers and measuring 1,190 bytes at the captured frame level. Other responses contained between zero and four answers.

The Steam discovery response contained two answers and measured 126 bytes. ChatGPT responses contained one or two answers.

The larger Cloudflare TXT response may be legitimate. Response size and answer count alone are insufficient to establish DNS tunnelling or malicious activity.

### 15.3 Security Assessment

- No NXDOMAIN or SERVFAIL responses were observed.
- No clearly suspicious repeated-query pattern was established.
- No confirmed evidence of DNS tunnelling was identified.
- No malware attribution can be made from this capture.

### 15.4 Investigation Limitations

This assessment is limited to the available 60-second capture. The observations must not be generalized to network activity outside the capture window.

Further investigation using longer captures, endpoint telemetry, DNS resolver logs, and additional contextual evidence would be required to assess potential DNS-based threats more comprehensively.

Detailed command output and findings are documented in `evidence/advanced-dns-threat-hunting-2026-12-29.txt`.


## 15. Advanced DNS Threat Hunting

### 15.1 Query Pattern Analysis

| Queried domain | Query count |
|---|---:|
| cloudflare.com | 5 |
| wikipedia.org | 4 |
| example.com | 4 |
| chatgpt.com | 3 |
| p2p-bom2.discovery.steamserver.net | 1 |

The longest queried name was `p2p-bom2.discovery.steamserver.net` (34 characters). Repeated queries were consistent with deliberate record-type testing and observed background traffic.

### 15.2 DNS Response Analysis

All 17 DNS responses returned RCODE 0 (NOERROR).

The largest response was a Cloudflare TXT response containing 30 answers and measuring 1,190 bytes. Other responses contained zero to four answers.

The Steam discovery response contained two answers and measured 126 bytes. ChatGPT responses contained one or two answers.

### 15.3 Security Assessment

- No NXDOMAIN or SERVFAIL responses were observed.
- No confirmed DNS tunnelling was identified.
- No malware attribution can be made from this capture.
- Response size and query repetition alone do not establish malicious activity.

### 15.4 Investigation Limitations

This assessment is limited to the available 60-second capture. Findings cannot be generalized beyond the capture window.

Further investigation would require longer captures, endpoint telemetry, and DNS resolver logs.

Detailed findings are documented in `evidence/advanced-dns-threat-hunting-2026-12-29.txt`.


## 15. Advanced DNS Threat Hunting

### 15.1 Query Pattern Analysis

| Queried domain | Query count |
|---|---:|
| cloudflare.com | 5 |
| wikipedia.org | 4 |
| example.com | 4 |
| chatgpt.com | 3 |
| p2p-bom2.discovery.steamserver.net | 1 |

The longest queried name was `p2p-bom2.discovery.steamserver.net` (34 characters). Repeated queries were consistent with deliberate record-type testing and observed background traffic.

### 15.2 DNS Response Analysis

All 17 DNS responses returned RCODE 0 (NOERROR).

The largest response was a Cloudflare TXT response containing 30 answers and measuring 1,190 bytes. Other responses contained zero to four answers.

The Steam discovery response contained two answers and measured 126 bytes. ChatGPT responses contained one or two answers.

### 15.3 Security Assessment

- No NXDOMAIN or SERVFAIL responses were observed.
- No confirmed DNS tunnelling was identified.
- No malware attribution can be made from this capture.
- Response size and query repetition alone do not establish malicious activity.

### 15.4 Investigation Limitations

This assessment is limited to the available 60-second capture. Findings cannot be generalized beyond the capture window.

Further investigation would require longer captures, endpoint telemetry, and DNS resolver logs.

Detailed findings are documented in `evidence/advanced-dns-threat-hunting-2026-12-29.txt`.

