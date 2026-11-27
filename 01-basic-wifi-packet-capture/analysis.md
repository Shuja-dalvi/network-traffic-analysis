## 5. Protocol Hierarchy Analysis

### Objective
To examine the protocol distribution in the captured Wi-Fi traffic using Wireshark's Protocol Hierarchy statistics.

### Procedure
1. Opened the saved packet capture in Wireshark.
2. Applied the display filter `quic`.
3. Opened **Statistics → Protocol Hierarchy**.
4. Examined the displayed protocol distribution.

### Observations

The Protocol Hierarchy window showed:

| Protocol / Metric | Result |
|---|---:|
| Displayed frames | 6,480 |
| Ethernet packets | 6,480 |
| IPv6 packets | 6,480 |
| UDP packets | 6,480 |
| QUIC IETF packets | 6,480 |
| QUIC data bytes | 5,748,509 |
| QUIC percentage of displayed bytes | 93.2% |
| 802.1Q VLAN packets | 4,829 |

### Analysis

- The displayed traffic consisted of IPv6 packets carried over Ethernet.
- UDP was used as the transport protocol for the displayed QUIC traffic.
- QUIC accounted for 93.2% of the displayed bytes.
- The capture also showed 802.1Q VLAN information.

**Important:** The `quic` display filter was active during this analysis. Therefore, these statistics represent the filtered packets, not the complete original capture.

### Conclusion

The analysis demonstrated how Wireshark's Protocol Hierarchy feature can be used to examine network protocols and their traffic distribution. The captured traffic provided practical evidence of QUIC communication over UDP.

### Evidence

- `01-quic-packet-list.png`
- `02-quic-packet-details.png`
- `03-protocol-hierarchy.png`

## 6. Complete Capture Protocol Hierarchy Analysis

### Objective
To examine the protocol distribution across the entire Wi-Fi packet capture without applying a display filter.

### Procedure
1. Opened `01-basic-wifi-packet-capture.pcapng` in Wireshark.
2. Cleared the `quic` display filter.
3. Opened **Statistics → Protocol Hierarchy**.
4. Examined the complete capture statistics.

### Observations

| Protocol / Metric | Packets | Percentage |
|---|---:|---:|
| Total Frames | 10,258 | 100% |
| Ethernet | 10,258 | 100% |
| IPv6 | 2,411 | 23.5% |
| IPv4 | 2,239 | 21.8% |
| UDP under IPv6 | 1,674 | 16.3% |
| TCP under IPv6 | 727 | 7.1% |
| UDP under IPv4 | 105 | 1.0% |
| TCP under IPv4 | 2,134 | 20.8% |
| 802.1Q Virtual LAN | 5,604 | 54.6% |

Other protocols observed included:

- QUIC IETF
- Domain Name System (DNS)
- Transport Layer Security (TLS)
- Hypertext Transfer Protocol (HTTP)
- Internet Control Message Protocol version 6 (ICMPv6)

### Analysis

- The complete capture contained 10,258 frames.
- Both IPv4 and IPv6 traffic were present.
- UDP and TCP were both used for network communication.
- QUIC traffic was observed over UDP.
- DNS traffic appeared under UDP and TCP.
- TLS traffic was observed under TCP.
- Wireshark identified 5,604 frames containing 802.1Q VLAN information.

### Filtered vs Complete Capture

The earlier Protocol Hierarchy analysis used the `quic` display filter and showed 6,480 displayed packets.

This analysis was performed without a display filter and showed all 10,258 captured frames.

The two sets of statistics must be interpreted separately.

### Conclusion

The complete capture demonstrated multiple network protocols operating together, including IPv4, IPv6, TCP, UDP, DNS, TLS and QUIC. Wireshark's Protocol Hierarchy feature provided a useful overview of the traffic distribution and protocol relationships.

### Evidence

- `04-protocol-hierarchy-full-capture.png`