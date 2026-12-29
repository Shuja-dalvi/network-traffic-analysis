# Lab 29 – DNS Traffic Analysis and DNS Security Investigation

## Objective
Analyze DNS traffic in an authorized local network capture to understand DNS queries, responses, record types, transport protocols, response codes, answer counts, and TTL values.

## Tools and Environment
- Wireshark 4.6.10
- TShark 4.6.10
- Npcap 1.90
- Windows
- PowerShell

## Capture Summary
- Capture duration: 60 seconds
- Total DNS packets: 34
- DNS queries: 17
- DNS responses: 17
- UDP DNS packets: 26
- TCP DNS packets: 8

## DNS Record Types Observed
The capture included:
- A (IPv4 address)
- AAAA (IPv6 address)
- MX (mail exchange)
- TXT (text records)
- HTTPS (DNS record type 65)

## Key Findings
1. All 17 observed DNS responses had response code NOERROR.
2. IPv4 and IPv6 address answers were observed.
3. MX and TXT records were returned for the tested domains.
4. A TCP DNS exchange returned 30 TXT answers for cloudflare.com.
5. One cloudflare.com TXT response had zero answers despite a NOERROR response; a separate TCP response contained 30 TXT answers.
6. DNS response TTL values varied across records.
7. The capture also contained background DNS lookups unrelated to the deliberately tested domains.

## Security Observations
- DNS TXT records can reveal SPF policies and domain/service verification information.
- DNS traffic metadata can reveal domain lookups made by applications and browsing activity.
- The capture contained unrelated application and browsing metadata. The raw capture is therefore excluded from Git tracking.
- No DNS tunnelling or malicious DNS activity was confirmed by this limited capture.
- This investigation covers observed DNS traffic on port 53. It does not assess DNS-over-HTTPS or DNS-over-TLS traffic.

## Evidence
Screenshots are stored in the `screenshots` directory:

1. `01-dns-queries-and-responses.png`
2. `02-dns-query-types.png`
3. `03-dns-over-tcp.png`

## Capture File
The original PCAPNG file is stored locally in `captures/` and is excluded from Git using the repository `.gitignore` rules.

## Scope and Limitations
This was a short, controlled educational traffic-analysis exercise. Findings apply only to the packets captured during this session. It is not a comprehensive DNS infrastructure security assessment.

## Skills Practiced
- DNS packet analysis
- DNS record-type identification
- DNS response-code analysis
- UDP and TCP traffic inspection
- TTL and answer analysis
- TShark command-line filtering and extraction
- Network metadata and privacy awareness
- Evidence collection and documentation

## Advanced DNS Threat Hunting

Additional analysis examined query repetition, queried-name length, response sizes, answer counts, and DNS response codes.

Key observations:
- 17 DNS queries and 17 responses were examined.
- All responses returned NOERROR.
- The longest queried name was 34 characters.
- The largest response was a Cloudflare TXT response with 30 answers and a frame length of 1,190 bytes.
- No confirmed evidence of DNS tunnelling or malicious DNS activity was identified.

Detailed findings and limitations are available in `ANALYSIS-REPORT.md`, Section 15. Supporting output is stored in `evidence/advanced-dns-threat-hunting-2026-12-29.txt`.

