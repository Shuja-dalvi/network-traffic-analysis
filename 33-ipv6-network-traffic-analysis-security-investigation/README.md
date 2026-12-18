# Lab 33 - IPv6 Network Traffic Analysis and Security Investigation

## Overview

This lab investigates IPv6 network communication using Wireshark and TShark. It focuses on IPv6 packet structure, address analysis, ICMPv6 Neighbor Discovery, DNS communication, protocol behavior and security observations.

All packet collection and analysis were performed in an authorized local environment.

## Objectives

- Examine IPv6 packet headers and Next Header values.
- Analyze IPv6 addresses and Hop Limit values.
- Identify ICMPv6 Neighbor Solicitation and Advertisement messages.
- Investigate IPv6 DNS queries and responses.
- Review Router Discovery and DHCPv6 observations.
- Inspect fragmentation, extension headers and multicast traffic.
- Interpret Wireshark Expert Information warnings.
- Document findings and investigation limitations.

## Environment and Tools

- Operating system: Windows
- Wireshark: 4.6.10
- TShark: 4.6.10
- Npcap: 1.90
- Capture interface: Wi-Fi 2
- Collection method: Passive local packet capture

## Lab Activities

1. IPv6 traffic capture and protocol identification.
2. IPv6 address and header analysis.
3. ICMPv6 Neighbor Discovery investigation.
4. Focused ICMPv6 traffic analysis.
5. IPv6 DNS query and response analysis.
6. Router Discovery configuration review.
7. DHCPv6 traffic inspection.
8. IPv6 fragmentation and extension-header checks.
9. IPv6 multicast and ICMPv6 error-message checks.
10. Hop Limit distribution analysis.
11. Wireshark Expert Information review.
12. Consolidated security findings.

## Directory Structure

- `captures/` - Local packet capture files.
- `evidence/` - Text-based analysis results and investigation evidence.
- `screenshots/` - Visual evidence, where collected.

## Key Findings

- IPv6 TCP, UDP and ICMPv6 traffic was observed.
- Neighbor Solicitation and Neighbor Advertisement messages were identified.
- Five DNS queries and five corresponding responses were analyzed in the dedicated DNS capture.
- No IPv6 Fragment Header packets were identified in the analyzed DNS capture.
- No multicast destination traffic was identified in that capture.
- Wireshark reported TCP sequence and QUIC decryption warnings that require contextual interpretation.
- No confirmed IPv6 attack or successful exploitation was established.

## Security and Ethical Scope

This work was conducted using passive observation of authorized local network traffic. No unauthorized scanning, exploitation, spoofing or denial-of-service activity was performed.

## Limitations

Results are limited to the captured traffic, selected interface and observation periods. Absence of a protocol or packet type in a capture does not prove that it is disabled or absent from the wider network.

QUIC decryption was not possible because session secrets were unavailable.

## Evidence

Detailed results are stored in the `evidence/` directory. The consolidated investigation is documented in:

`evidence/ipv6-consolidated-security-findings.txt`

## Conclusion

This lab demonstrates practical IPv6 traffic analysis, ICMPv6 Neighbor Discovery inspection, DNS investigation, IPv6 header analysis and evidence-based security assessment using Wireshark and TShark.
