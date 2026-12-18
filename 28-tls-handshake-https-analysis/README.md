# Lab 28: TLS Handshake and HTTPS Analysis

## Objective
Analyze HTTPS traffic and investigate TLS handshake negotiation, TLS versions, cipher suites, Server Name Indication (SNI), and encrypted application data.

## Environment
- OS: Windows 11, build 26300 (TShark runtime)
- Wireshark/TShark: 4.6.10
- Npcap: 1.90
- Capture interface: Wi-Fi 2
- Capture filter: tcp port 443
- Capture duration: 60 seconds

## Verified Results
- Total captured packets: 2,651
- Client Hello packets: 27
- Server Hello packets: 27
- TLS 1.3 Server Hello packets: 27
- Encrypted application-data records: 232
- Unique SNI hostnames: 13
- TLS_AES_128_GCM_SHA256: 18 selections
- TLS_AES_256_GCM_SHA384: 9 selections
- Capture file size: 2,213,644 bytes

## Key Findings
1. TLS 1.3 negotiation was confirmed through supported version 0x0304.
2. Both AES-128-GCM and AES-256-GCM cipher suites were observed.
3. SNI exposed requested hostnames during the observed Client Hello messages.
4. TLS application-data records were observed, confirming encrypted application traffic.
5. Both IPv4 and IPv6 traffic were present in the capture.

## Security Observations
- HTTPS protects application data through encryption.
- SNI may expose requested hostnames in conventional TLS handshakes.
- A packet capture alone does not establish the security of the complete TLS implementation.

## Evidence
See ANALYSIS-REPORT.md and the local evidence directory.

The original PCAPNG is excluded from GitHub because it contains personal browsing metadata.

## Scope and Limitations
This was a 60-second observation of ordinary browser and system HTTPS traffic. It was not a comprehensive TLS security assessment. No application payload decryption or certificate validation assessment was performed.

## Tools
- Wireshark
- TShark
- Npcap
- Windows PowerShell

## Status
Practical capture and initial TLS analysis completed.
