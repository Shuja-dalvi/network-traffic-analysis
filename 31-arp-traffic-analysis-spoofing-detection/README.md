\# Lab 31 – ARP Traffic Analysis and ARP Spoofing Detection



\## Objective

Analyse Address Resolution Protocol (ARP) traffic using Wireshark and TShark. Examine ARP requests, replies, IP-to-MAC mappings, gratuitous ARP indicators, and Ethernet/ARP MAC consistency to identify potential ARP spoofing indicators.



\## Tools Used

\- Wireshark

\- TShark

\- Windows PowerShell

\- Windows NetAdapter and NetNeighbor cmdlets



\## Lab Environment

\- Operating System: Windows 10 Pro

\- Network Interface: Wi-Fi 2

\- Network Adapter: Intel(R) Wi-Fi 6 AX200 160MHz

\- Local IPv4 Address: 10.232.9.201

\- Capture Interface: Wi-Fi 2 (TShark interface 5)

\- Capture Filter: `arp`

\- Capture Duration: 60 seconds



\## Capture Details

Capture file: `captures/arp-traffic-capture.pcapng`



The capture contains:

\- Total ARP packets: 4

\- ARP requests: 2

\- ARP replies: 2

\- Captured bytes: 168

\- Time between first and last packets: approximately 30 seconds



The raw PCAPNG file is excluded from Git through the existing `\*.pcapng` rule in `.gitignore`.



\## ARP Traffic Analysis



Two request/reply exchanges were observed.



\### ARP Request

\- Sender IP: `10.232.9.205`

\- Sender MAC: `fe:38:23:3d:2e:a9`

\- Target IP: `10.232.9.201`

\- Target hardware address: `00:00:00:00:00:00`

\- Opcode: 1 (Request)



\### ARP Reply

\- Sender IP: `10.232.9.201`

\- Sender MAC: `6c:6a:77:75:5d:aa`

\- Target IP: `10.232.9.205`

\- Target MAC: `fe:38:23:3d:2e:a9`

\- Opcode: 2 (Reply)



The same exchange was repeated approximately 30 seconds later.



\## MAC Address Verification

The Windows Wi-Fi adapter reported:



`6C-6A-77-75-5D-AA`



This matches the MAC address advertised in the ARP replies for `10.232.9.201`.



\## IP-to-MAC Mapping Analysis

Two unique mappings were identified:



| IP Address | MAC Address |

|---|---|

| 10.232.9.201 | 6c:6a:77:75:5d:aa |

| 10.232.9.205 | fe:38:23:3d:2e:a9 |



No IP address was observed with multiple MAC addresses in this capture.



\## Gratuitous ARP Investigation

The filter `arp.src.proto\_ipv4 == arp.dst.proto\_ipv4` returned no matching packets.



No gratuitous ARP packets were observed in the captured traffic.



\## Ethernet and ARP MAC Consistency

The filter `arp \&\& eth.src != arp.src.hw\_mac` returned no matching packets.



No Ethernet source MAC and ARP sender MAC mismatches were observed.



\## Windows ARP Neighbour Cache

Windows reported the following relevant neighbour entry:



| IP Address | MAC Address | State |

|---|---|---|

| 10.232.9.205 | FE-38-23-3D-2E-A9 | Reachable |



This matches the sender mapping observed in the packet capture.



\## Security Findings

\- Normal ARP request/reply exchanges were observed.

\- The local Wi-Fi MAC address matched the ARP reply.

\- No duplicate IP-to-MAC mapping was observed.

\- No gratuitous ARP packets were observed.

\- No Ethernet/ARP MAC mismatches were observed.

\- No evidence of ARP spoofing was identified in the captured packets.



These findings apply only to the limited capture. They do not establish that the wider network is free from ARP spoofing.



\## Evidence Screenshots

1\. `screenshots/01-arp-traffic-overview.png`

2\. `screenshots/02-windows-arp-neighbor-cache.png`



\## Scope and Limitations

This investigation used passive ARP traffic capture on the local Wi-Fi interface. No ARP spoofing, poisoning, or network disruption was performed.



The four-packet capture represents a limited observation period. It cannot rule out intermittent attacks, activity outside the capture window, or malicious behaviour elsewhere on the network.



\## Conclusion

The captured traffic showed two consistent ARP request/reply exchanges between `10.232.9.205` and `10.232.9.201`. The observed IP-to-MAC mappings were consistent with the Windows adapter and neighbour-cache information. No ARP spoofing indicators were identified in the available capture.



\## Skills Demonstrated

\- ARP protocol analysis

\- Wireshark and TShark packet filtering

\- IP-to-MAC mapping investigation

\- Gratuitous ARP inspection

\- Ethernet and ARP MAC consistency checks

\- Windows ARP neighbour-cache inspection

\- Network security evidence documentation

