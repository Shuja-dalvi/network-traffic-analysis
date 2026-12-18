# IPv6 Network Traffic Analysis and Security Investigation
## Detailed Analysis Report - Lab 33

## 1. Executive Summary

This investigation examined IPv6 network traffic using Wireshark and TShark. The work covered IPv6 packet headers, address observations, Hop Limit values, ICMPv6 Neighbor Discovery, DNS transactions, protocol configuration and selected security-related packet characteristics.

The investigation was passive and restricted to authorized local network traffic. No confirmed IPv6 attack or successful exploitation was established.

## 2. Scope and Objectives

The investigation aimed to:

- Identify IPv6 traffic and protocol distribution.
- Examine IPv6 source and destination addresses.
- Analyze Hop Limit values and Next Header fields.
- Identify ICMPv6 Neighbor Solicitation and Advertisement messages.
- Examine DNS queries and responses over IPv6.
- Review Router Discovery and DHCPv6 observations.
- Check for fragmentation, extension headers, multicast traffic and ICMPv6 errors.
- Interpret Wireshark Expert Information output.

## 3. Tools and Environment

| Component | Version / Configuration |
|---|---|
| Operating system | Windows |
| Wireshark | 4.6.10 |
| TShark | 4.6.10 |
| Npcap | 1.90 |
| Network interface | Wi-Fi 2 |
| Collection method | Passive packet capture |

## 4. IPv6 Traffic Collection

Multiple local captures were collected for general IPv6 traffic, focused ICMPv6 analysis and DNS investigation.

The dedicated DNS capture contained 894 packets. A separate focused ICMPv6 capture contained 24 ICMPv6 packets.

The captures were analyzed independently. Findings from one capture are not assumed to represent all network activity.

## 5. IPv6 Header and Protocol Analysis

The dedicated DNS capture contained the following base IPv6 Next Header values:

| Next Header value | Protocol | Packets |
|---:|---|---:|
| 6 | TCP | 780 |
| 17 | UDP | 110 |
| 58 | ICMPv6 | 4 |

The capture also contained VLAN-encapsulated and untagged IPv6 traffic.

No IPv6 Fragment Header packets were identified in the dedicated DNS capture.

## 6. IPv6 Address and Hop Limit Analysis

IPv6 source and destination addresses were examined to identify local and remote communication endpoints.

The observed Hop Limit distribution was:

| Hop Limit | Packets |
|---:|---:|
| 57 | 565 |
| 63 | 261 |
| 58 | 21 |
| 64 | 20 |
| 59 | 15 |
| 255 | 4 |
| 50 | 4 |
| 117 | 1 |
| 121 | 1 |
| 115 | 1 |
| 113 | 1 |

Values 57 and 63 were the most frequently observed. The original Hop Limit values and complete network paths could not be determined from this capture alone.

## 7. ICMPv6 Neighbor Discovery

Neighbor Discovery messages were observed in the DNS capture:

| ICMPv6 Type | Message | Count |
|---:|---|---:|
| 135 | Neighbor Solicitation | 2 |
| 136 | Neighbor Advertisement | 2 |

The separate focused ICMPv6 capture also contained Echo Request and Echo Reply traffic.

The observations demonstrate Neighbor Discovery and IPv6 reachability activity during the collection periods. No malicious Neighbor Discovery behavior was confirmed.

## 8. IPv6 DNS Investigation

The dedicated DNS capture contained:

- Total DNS packets: 10
- Queries: 5
- Responses: 5
- Query types: A, AAAA and HTTPS
- Response status: NOERROR for all 10 DNS packets
- Unsolicited responses identified: 0
- Retransmissions identified: 0

The average observed DNS request-response time was approximately 483.08 ms, with a minimum of 44.03 ms and a maximum of 742.38 ms.

These timing values apply only to the five observed DNS transactions.

## 9. Router Discovery and DHCPv6

The Wi-Fi 2 interface configuration reported:

- Router Discovery: Enabled
- Advertising: Disabled
- Forwarding: Disabled

Router Solicitation and Router Advertisement messages were not observed in the dedicated DNS capture.

DHCPv6 traffic was also not observed in that capture. These observations do not establish that Router Discovery messages or DHCPv6 are disabled on the wider network.

## 10. Extension Headers, Fragmentation and Multicast

The following IPv6 extension-header categories were checked:

- Hop-by-Hop Options
- Routing Header
- Fragment Header
- Destination Options

No matching packets were identified for these categories in the dedicated DNS capture.

No IPv6 multicast destination traffic was identified in that capture. No ICMPv6 error messages were identified in the same capture.

These are capture-specific observations, not network-wide guarantees.

## 11. Wireshark Expert Information

Wireshark Expert Information reported 18 warnings:

| Warning | Count |
|---|---:|
| TCP D-SACK sequence | 4 |
| QUIC decryption context unavailable | 13 |
| TCP connection reset | 1 |

A total of 431 notes were reported, mostly related to TCP sequence and acknowledgement behavior.

QUIC application-level decryption was unavailable because session secrets were not present.

These diagnostic observations were not independently established as malicious activity.

## 12. Security Assessment

The investigation documented normal IPv6 communication, DNS exchanges and Neighbor Discovery activity.

It also identified diagnostic warnings and areas requiring additional observation. No confirmed IPv6 exploitation, successful attack or malicious Neighbor Discovery activity was established.

The results should not be interpreted as proof that the network is free from IPv6 security risks.

## 13. Recommendations

- Maintain IPv6 firewall policies consistent with the network security requirements.
- Review Router Advertisement and Neighbor Discovery trust boundaries.
- Monitor unexpected IPv6 DNS and ICMPv6 activity.
- Investigate repeated TCP resets and unusual sequence behavior when supported by broader evidence.
- Preserve packet captures and analysis evidence for future comparison.
- Perform authorized configuration reviews and controlled validation where required.

## 14. Limitations

- The investigation used passive local captures.
- Capture periods were limited.
- Results do not represent all network traffic or all devices.
- QUIC application data could not be decrypted.
- No controlled IPv6 attack simulation was performed.
- No network-wide configuration or compliance assessment was conducted.
- Absence of a packet type in a capture does not prove that the corresponding protocol is disabled.

## 15. Conclusion

The lab demonstrates practical IPv6 network traffic analysis using Wireshark and TShark. It covers IPv6 headers, address and Hop Limit analysis, ICMPv6 Neighbor Discovery, DNS investigation, configuration observations and diagnostic warning interpretation.

The findings are evidence-based and limited to the collected captures and examined interface configuration.

## 16. Evidence Location

Supporting evidence is stored in:

- `captures/`
- `evidence/`
- `screenshots/`

The README and individual evidence files provide additional details about the methodology and observed results.
