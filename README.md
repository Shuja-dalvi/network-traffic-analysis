
# Network Traffic Analysis

## Project Overview

This project documents practical network traffic analysis exercises performed using Wireshark.

The project focuses on capturing, inspecting and analysing network packets to understand network protocols, DNS communication, QUIC traffic and network behaviour.

It demonstrates practical knowledge of packet capture, protocol identification, traffic inspection and technical documentation.

## Objectives

- Capture and inspect network packets using Wireshark.
- Understand common network protocols.
- Analyse DNS queries and responses.
- Examine QUIC network traffic.
- Understand protocol hierarchy statistics.
- Apply Wireshark display filters.
- Identify useful information from packet details.
- Document practical observations and findings.

## Tools and Technologies

- Wireshark
- Windows 11
- Git
- GitHub
- Network packet capture files (PCAP/PCAPNG)

## Practical Activities

### 1. Basic Wi-Fi Packet Capture – QUIC Analysis

This exercise involved capturing Wi-Fi network traffic and examining QUIC packets using Wireshark.

#### QUIC Packet List

![QUIC Packet List](01-basic-wifi-packet-capture/screenshots/01-quic-packet-list.png)

#### QUIC Packet Details

![QUIC Packet Details](01-basic-wifi-packet-capture/screenshots/02-quic-packet-details.png)

#### Protocol Hierarchy

![Protocol Hierarchy](01-basic-wifi-packet-capture/screenshots/03-protocol-hierarchy.png)

#### Full Capture Protocol Hierarchy

![Full Capture Protocol Hierarchy](01-basic-wifi-packet-capture/screenshots/04-protocol-hierarchy-full-capture.png)

**Activities performed:**

- Captured and inspected Wi-Fi network traffic.
- Examined QUIC traffic.
- Reviewed protocol hierarchy statistics.
- Analysed protocol distribution in the complete capture.
- Documented observations with screenshots.

Folder: `01-basic-wifi-packet-capture/`

### 2. DNS Packet Analysis

This exercise focused on identifying and examining DNS queries and responses using Wireshark.

#### DNS Packet List

![DNS Filter Packet List](02-dns-packet-analysis/Screenshots/01-dns-filter-packet-list.png)

#### DNS Query Packet

![DNS Query Packet](02-dns-packet-analysis/Screenshots/02-dns-query-packet-239.png)

#### DNS Response Packet

![DNS Response Packet](02-dns-packet-analysis/Screenshots/03-dns-response-packet-240.png)

**Activities performed:**

- Captured DNS traffic using Wireshark.
- Applied DNS display filters.
- Examined DNS query packets.
- Inspected DNS response packets.
- Identified DNS query types and port information.
- Documented observations and findings.

Folder: `02-dns-packet-analysis/`

### 3. Wireshark Display Filters

This exercise focuses on using Wireshark display filters to identify and inspect specific network traffic.

**Activities:**

- Applying display filters.
- Filtering DNS and other protocol traffic.
- Inspecting relevant packets.
- Understanding how filters simplify network traffic analysis.

Folder: `03-wireshark-display-filters/`

## Project Findings

Practical observations and findings are being documented as the packet analysis exercises progress.

The findings will be updated with verified observations from the captured network traffic.

## Security Considerations

- Analyse only authorised network traffic.
- Do not capture or publish other people's private communications.
- Avoid sharing credentials, session tokens or sensitive information.
- Protect packet capture files that may contain private network information.

### Security Recommendations

- Use HTTPS to protect web communication.
- Avoid transmitting sensitive information over unsecured networks.
- Monitor unusual network traffic patterns.
- Use secure DNS configurations where appropriate.
- Capture and analyse traffic only with proper authorisation.

## Learning Outcomes

- Improved understanding of network protocols.
- Practical experience with Wireshark packet analysis.
- Better understanding of DNS queries and responses.
- Experience examining QUIC traffic.
- Understanding of protocol hierarchy statistics.
- Improved network troubleshooting knowledge.
- Experience documenting technical findings.
- Practical experience using Git and GitHub for project management.

## Repository Structure

```text
network-traffic-analysis/
│
├── README.md
│
├── 01-basic-wifi-packet-capture/
│   ├── analysis.md
│   ├── 01-basic-wifi-packet-capture.pcapng
│   └── screenshots/
│       ├── 01-quic-packet-list.png
│       ├── 02-quic-packet-details.png
│       ├── 03-protocol-hierarchy.png
│       └── 04-protocol-hierarchy-full-capture.png
│
├── 02-dns-packet-analysis/
│   ├── analysis.md
│   └── Screenshots/
│       ├── 01-dns-filter-packet-list.png
│       ├── 02-dns-query-packet-239.png
│       └── 03-dns-response-packet-240.png
│
└── 03-wireshark-display-filters/
    └── screenshots/
```

## Project Status

**Status:** In Progress

New practical exercises, screenshots and verified findings will be added as the project develops.

## Author

**Shuja Mukhtar Dalvi**

Cybersecurity Student | Network Security | Wireshark | Packet Analysis
