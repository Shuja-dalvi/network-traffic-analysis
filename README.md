# Network Traffic Analysis

## Project Overview

This repository documents practical network traffic analysis exercises performed using Wireshark. It demonstrates packet capture, protocol identification, DNS analysis, display filtering, and network traffic investigation.

The purpose of this project is to develop practical knowledge of network protocols and understand how network traffic can be captured, filtered, and analysed for cybersecurity purposes.

## Objectives

- Capture and inspect network packets.
- Understand common network protocols.
- Analyse DNS queries and responses.
- Identify TCP, UDP, QUIC, ICMP, and HTTPS-related traffic.
- Practise Wireshark display filters.
- Understand source and destination IP addresses and port numbers.
- Document network traffic observations with screenshots.
- Develop practical network analysis skills.

## Tools and Technologies

- **Wireshark:** Network protocol analyser.
- **Windows 11:** Operating system used for practical exercises.
- **Windows PowerShell:** Used to generate and test network traffic.
- **Git:** Version control.
- **GitHub:** Project documentation and portfolio hosting.

## Practical Activities

### 1. Basic Wi-Fi Packet Capture â€“ QUIC Analysis

This exercise focused on capturing Wi-Fi network traffic and examining QUIC packets using Wireshark.

**Activities performed:**

- Captured live Wi-Fi network traffic.
- Inspected captured packets in Wireshark.
- Identified QUIC protocol traffic.
- Examined packet details.
- Analysed the protocol hierarchy.
- Reviewed the protocol distribution of the captured traffic.

**Screenshots:**

1. QUIC packet list  
   ![QUIC Packet List](01-basic-wifi-packet-capture/screenshots/01-quic-packet-list.png)

2. QUIC packet details  
   ![QUIC Packet Details](01-basic-wifi-packet-capture/screenshots/02-quic-packet-details.png)

3. Protocol hierarchy  
   ![Protocol Hierarchy](01-basic-wifi-packet-capture/screenshots/03-protocol-hierarchy.png)

4. Full capture protocol hierarchy  
   ![Full Capture Protocol Hierarchy](01-basic-wifi-packet-capture/screenshots/04-protocol-hierarchy-full-capture.png)

**Project folder:** `01-basic-wifi-packet-capture/`

Detailed documentation: `01-basic-wifi-packet-capture/analysis.md`

---

### 2. DNS Packet Analysis

This exercise focused on identifying and analysing DNS traffic using Wireshark.

**Activities performed:**

- Captured network traffic containing DNS packets.
- Applied the `dns` display filter.
- Identified DNS query and response packets.
- Inspected DNS packet details.
- Examined source and destination information.
- Reviewed DNS communication between the client and DNS server.

**Screenshots:**

1. DNS filtered packet list  
   ![DNS Filter Packet List](02-dns-packet-analysis/Screenshots/01-dns-filter-packet-list.png)

2. DNS query packet  
   ![DNS Query Packet](02-dns-packet-analysis/Screenshots/02-dns-query-packet-239.png)

3. DNS response packet  
   ![DNS Response Packet](02-dns-packet-analysis/Screenshots/03-dns-response-packet-240.png)

**Project folder:** `02-dns-packet-analysis/`

Detailed documentation: `02-dns-packet-analysis/analysis.md`

---

### 3. Wireshark Display Filters

This exercise focused on using Wireshark display filters to identify and inspect specific network traffic.

**Activities performed:**

- Applied DNS, TCP, UDP, QUIC, and ICMP display filters.
- Filtered network traffic using IPv4 addresses.
- Examined TCP traffic involving port 443.
- Combined filters using AND (`&&`) and OR (`||`) operators.
- Generated ICMP traffic using Windows PowerShell.
- Inspected ICMP Echo Request and Echo Reply packets.
- Documented practical observations with screenshots.

**Display filters practised:**

| Display Filter | Purpose |
|---|---|
| `dns` | Displays DNS traffic |
| `tcp` | Displays TCP traffic |
| `udp` | Displays UDP traffic |
| `quic` | Displays QUIC traffic |
| `icmp` | Displays ICMP traffic |
| `ip.addr == 34.107.243.93` | Filters traffic involving a specific IP address |
| `tcp.port == 443` | Displays TCP traffic involving port 443 |
| `tcp && ip.addr == 34.107.243.93` | Displays TCP traffic involving the specified IP address |

**Combined OR filter:**

`dns || quic` â€” Displays DNS or QUIC traffic.

**ICMP traffic generation:**

The following PowerShell command was used to generate ICMP traffic:

```powershell
ping 8.8.8.8
```

The ping test completed successfully with four packets sent, four received, and zero packet loss.

**Project folder:** `03-wireshark-display-filters/`

Detailed documentation: `03-wireshark-display-filters/analysis.md`

**Screenshots:**

1. TCP packet analysis
2. UDP packet analysis
3. QUIC display filter
4. IP address filter
5. HTTPS port filter
6. Combined DNS and QUIC filter
7. TCP and IP combined filter
8. ICMP packet analysis

Screenshot files are available in `03-wireshark-display-filters/screenshots/`.

## Project Findings

Through these practical exercises, the following concepts were explored:

- Network packets can be captured and inspected using Wireshark.
- Different protocols can be identified through packet headers and protocol fields.
- DNS queries and responses help explain name resolution.
- TCP analysis reveals connection establishment, communication, and termination.
- UDP and QUIC traffic provide insight into connectionless and modern transport protocols.
- Display filters make targeted traffic investigation more efficient.
- SMB configuration and Intel AMT service exposure can be examined using Nmap.

---

## Lab 27 – SMB and Intel AMT Security Assessment

This assessment examined local SMB configuration and Intel Active Management Technology (AMT) service exposure using Nmap and Windows configuration evidence.

**Activities performed:**

- Examined SMB1 and SMB2 protocol configuration.
- Investigated SMB signing settings and negotiated security information.
- Reviewed SMB encryption configuration and an active local SMB session.
- Performed SMB service detection and protocol enumeration.
- Examined available SMB share and user enumeration results.
- Identified Intel AMT-related services and inspected their exposed ports.
- Reviewed Windows version and installed hotfix evidence.

**Key observations:**

- SMB1 was disabled and SMB2 was enabled.
- SMB2 dialect 3.1.1 was identified.
- SMB signing configuration evidence and Nmap's negotiated security result require further reconciliation.
- SMB encryption was not enabled in the examined configuration and session evidence.
- Intel AMT-related services were detected on TCP ports 623 and 16992.
- UDP port 623 was reported closed.
- The assessment did not establish successful exploitation or unauthorized access.

**Tools:** Nmap 7.993, Windows PowerShell.

**Project folder:** `27-nmap-vulnerability-detection/`

Detailed documentation: `27-nmap-vulnerability-detection/analysis.md`

Evidence files: `27-nmap-vulnerability-detection/scans/`

**Scope:** Local educational security assessment. Findings should not be interpreted as proof of remote exploitability or a complete security audit.

