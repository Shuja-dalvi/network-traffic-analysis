\# Lab 31 – ARP Traffic Analysis and ARP Spoofing Detection



\## 1. Executive Summary



This lab analysed local ARP traffic to understand IP-to-MAC address resolution and identify potential indicators of ARP spoofing.



A 60-second passive capture was performed on the Wi-Fi 2 network interface. The capture contained four ARP packets: two requests and two replies. The observed ARP mappings were consistent with the local Windows neighbour cache and the network adapter configuration.



No duplicate IP-to-MAC mappings, gratuitous ARP packets, or Ethernet/ARP source MAC mismatches were identified in the captured traffic. These findings apply only to the limited capture and do not establish that the wider network is free from ARP spoofing.



\## 2. Objectives



\- Capture and inspect ARP traffic.

\- Identify ARP requests and replies.

\- Examine source and destination IP and MAC addresses.

\- Identify potential duplicate IP-to-MAC mappings.

\- Check for gratuitous ARP packets.

\- Compare Ethernet source MAC addresses with ARP sender MAC addresses.

\- Correlate packet-capture observations with the Windows neighbour cache.



\## 3. Lab Environment



| Component | Details |

|---|---|

| Operating System | Windows 10 Pro |

| Network Interface | Wi-Fi 2 |

| Network Adapter | Intel(R) Wi-Fi 6 AX200 160MHz |

| Local IPv4 Address | 10.232.9.201 |

| TShark Interface Index | 5 |

| Packet Analysis Tool | Wireshark / TShark |

| Additional Tool | Windows PowerShell |



\## 4. Capture Methodology



A passive ARP-only capture was performed using TShark on interface 5.



Capture filter:



`arp`



Capture duration:



`60 seconds`



Capture file:



`captures/arp-traffic-capture.pcapng`



The capture was inspected using TShark fields for frame number, timestamp, Ethernet source MAC, ARP opcode, sender IP, sender MAC, target IP, and target MAC.



The packet capture is retained locally as evidence. The repository's `.gitignore` rule `\*.pcapng` excludes the capture file from Git staging.



\## 5. Capture Statistics



| Metric | Observed Result |

|---|---:|

| ARP packets | 4 |

| ARP requests | 2 |

| ARP replies | 2 |

| Captured bytes | 168 |

| First-to-last packet span | Approximately 30 seconds |

| Capture command duration | 60 seconds |



The four packets consisted of two request-and-reply pairs.



\## 6. Packet-by-Packet Analysis



\### Frame 1 – ARP Request



\- Ethernet source MAC: `fe:38:23:3d:2e:a9`

\- ARP opcode: `1` (Request)

\- Sender IP: `10.232.9.205`

\- Sender MAC: `fe:38:23:3d:2e:a9`

\- Target IP: `10.232.9.201`

\- Target MAC: `00:00:00:00:00:00`



The device at `10.232.9.205` requested the MAC address associated with `10.232.9.201`.



\### Frame 2 – ARP Reply



\- Ethernet source MAC: `6c:6a:77:75:5d:aa`

\- ARP opcode: `2` (Reply)

\- Sender IP: `10.232.9.201`

\- Sender MAC: `6c:6a:77:75:5d:aa`

\- Target IP: `10.232.9.205`

\- Target MAC: `fe:38:23:3d:2e:a9`



The device at `10.232.9.201` replied with its MAC address.



\### Frame 3 – Repeated ARP Request



A second ARP request was observed from `10.232.9.205`, using the same sender MAC address and requesting the MAC address for `10.232.9.201`.



\### Frame 4 – Repeated ARP Reply



The device at `10.232.9.201` replied again using MAC address `6c:6a:77:75:5d:aa`.



The second request-and-reply pair was consistent with the first pair.



\## 7. IP-to-MAC Mapping Analysis



Two unique IP-to-MAC mappings were observed:



| IP Address | MAC Address |

|---|---|

| 10.232.9.201 | 6c:6a:77:75:5d:aa |

| 10.232.9.205 | fe:38:23:3d:2e:a9 |



No duplicate IP-to-MAC mapping was observed in the captured packets.



\## 8. Local Adapter MAC Verification



The Windows Wi-Fi adapter configuration reported:



`6C-6A-77-75-5D-AA`



The ARP reply for `10.232.9.201` contained:



`6c:6a:77:75:5d:aa`



The addresses match, confirming that the observed ARP reply used the local Wi-Fi adapter's MAC address.



\## 9. Gratuitous ARP Investigation



The following display filter was used:



`arp.src.proto\_ipv4 == arp.dst.proto\_ipv4`



No matching packets were returned.



Therefore, no gratuitous ARP packet was identified in this capture.



\## 10. Ethernet and ARP MAC Consistency



The following display filter was used:



`arp \&\& eth.src != arp.src.hw\_mac`



No matching packets were returned.



The captured ARP packets therefore showed no Ethernet source MAC and ARP sender MAC mismatch.



\## 11. Windows Neighbour Cache Correlation



The Windows neighbour cache contained the following entry:



| IP Address | Link-Layer Address | State |

|---|---|---|

| 10.232.9.205 | FE-38-23-3D-2E-A9 | Reachable |



This mapping matched the ARP request sender observed in the packet capture.



The correlation provides an additional consistency check between packet-capture evidence and the Windows neighbour table.



\## 12. Security Assessment



The captured traffic was examined for the following potential indicators:



| Security Check | Result |

|---|---|

| Duplicate IP-to-MAC mapping | Not observed |

| Gratuitous ARP packets | Not observed |

| Ethernet/ARP source MAC mismatch | Not observed |

| Inconsistent local adapter MAC | Not observed |

| Neighbour-cache mapping inconsistency | Not observed |



No ARP spoofing indicators were identified in the four captured packets.



However, the capture was small and limited in duration and scope. The results cannot rule out ARP spoofing elsewhere on the network or outside the capture period.



\## 13. Scope and Limitations



\- The exercise used passive packet capture and analysis.

\- No ARP spoofing, poisoning, or other active attack was performed.

\- Only four ARP packets were available for analysis.

\- The findings represent the observed traffic during this capture only.

\- No conclusion about the security of the entire network can be drawn from this limited sample.



\## 14. Evidence Inventory



| Evidence File | Description |

|---|---|

| `01-arp-traffic-overview.png` | Wireshark ARP packet overview and packet details |

| `02-windows-arp-neighbor-cache.png` | Windows neighbour-cache output |

| `arp-traffic-capture.pcapng` | Original local ARP packet capture |



The PCAPNG file is retained locally and excluded from Git by the repository's `\*.pcapng` ignore rule.



\## 15. Conclusion



This lab demonstrated how ARP requests and replies can be captured and analysed to examine local IP-to-MAC address resolution.



The observed mappings were consistent with the local network adapter configuration and Windows neighbour cache. No duplicate mappings, gratuitous ARP packets, or Ethernet/ARP source MAC mismatches were identified in the captured traffic.



The exercise provided practical experience in passive ARP monitoring, packet inspection, MAC address verification, and identifying potential ARP spoofing indicators while recognising the limitations of a small capture.



\## 16. Skills Demonstrated



\- ARP protocol analysis

\- Wireshark packet inspection

\- TShark command-line analysis

\- ARP request and reply identification

\- IP-to-MAC mapping verification

\- Gratuitous ARP detection checks

\- Ethernet and ARP MAC consistency checks

\- Windows neighbour-cache analysis

\- Network security investigation and evidence documentation

