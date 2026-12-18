\# Lab 30 – DHCP Traffic Analysis and Rogue DHCP Server Investigation



\## 1. Executive Summary



An isolated DHCP lab was configured using dnsmasq and a BusyBox DHCP client to investigate DHCP address allocation, DHCP server identification, and the four-stage DORA process.



A DHCP packet capture was collected and analyzed using Wireshark and TShark. The capture contained six DHCP packets, including two Discover messages, two Offer messages, one Request, and one ACK.



The client successfully obtained the IP address `192.0.2.149` from the configured DHCP server at `192.0.2.1`.



The packet capture, dnsmasq server log, and lease file were consistent. Both observed DHCP Offers originated from the same server MAC address. No competing DHCP server was observed in the captured lab traffic. Consequently, rogue DHCP server activity was not confirmed.



\## 2. Objectives



\- Configure an isolated DHCP server and client environment.

\- Understand the DHCP Discover, Offer, Request, and ACK process.

\- Capture and inspect DHCP packets.

\- Identify DHCP server and client IP and MAC addresses.

\- Examine DHCP lease duration and renewal timers.

\- Inspect server logs and lease information.

\- Understand indicators of unauthorized DHCP servers.

\- Preserve packet and server-side evidence.



\## 3. Tools and Environment



| Component | Version / Detail |

|---|---|

| Operating system | Kali Linux and Windows |

| DHCP server | dnsmasq 2.92 |

| DHCP client | BusyBox udhcpc 1.37.0 |

| Wireshark | 4.6.10 |

| TShark | 4.6.10 |

| Shell | Kali terminal and PowerShell |

| Server interface | dhcp-server0 |

| Client interface | dhcp-client0 |



\## 4. Lab Network Configuration



The exercise used isolated network namespaces to simulate DHCP communication without relying on a production network.



| Parameter | Value |

|---|---|

| DHCP address pool | 192.0.2.100–192.0.2.150 |

| DHCP server identifier | 192.0.2.1 |

| Subnet mask | 255.255.255.0 |

| Broadcast address | 192.0.2.255 |

| Lease duration | 3600 seconds |

| T1 renewal timer | 1800 seconds |

| T2 rebinding timer | 3150 seconds |



The dnsmasq service was configured with DNS disabled and DHCP bound exclusively to `dhcp-server0`.



\## 5. Capture Methodology



The DHCP server was started using dnsmasq with the configured address pool and one-hour lease duration.



A BusyBox DHCP client was executed through the isolated client network namespace.



The client initiated DHCP communication, and the resulting traffic was captured in PCAPNG format.



The original capture was saved as:



`evidence/kali/dhcp-dora-capture.pcapng`



The capture was subsequently inspected using Wireshark and TShark with the DHCP display filter:



`dhcp`



The following fields were extracted:



\- Frame number

\- DHCP message type

\- Client IP address

\- Offered IP address

\- DHCP server identifier

\- Ethernet source MAC address



\## 6. DHCP Capture Statistics



| Metric | Observed |

|---|---:|

| Total DHCP packets | 6 |

| DHCP Discover | 2 |

| DHCP Offer | 2 |

| DHCP Request | 1 |

| DHCP ACK | 1 |

| Distinct observed DHCP server MAC addresses | 1 |

| Distinct observed DHCP server identifiers | 1 |



The capture showed repeated Discover and Offer messages before the client completed the Request and ACK stages.



\## 7. DHCP DORA Process Analysis



DHCP uses the DORA sequence to allocate network configuration to clients.



\### 7.1 DHCP Discover



The client initially broadcast a DHCP Discover message to locate an available DHCP server.



Two Discover messages were observed in the capture.



\### 7.2 DHCP Offer



The configured DHCP server responded with an offer containing the address:



`192.0.2.149`



Both observed Offers advertised the server identifier `192.0.2.1` and originated from the same Ethernet source MAC:



`ba:9e:4b:56:96:a4`



\### 7.3 DHCP Request



The client requested the offered address:



`192.0.2.149`



The DHCP Request identified the selected server as `192.0.2.1`.



\### 7.4 DHCP ACK



The server acknowledged the client's request and confirmed the address allocation.



The successful ACK completed the observed DORA process.



\## 8. DHCP Lease Analysis



The dnsmasq lease file contained the following assignment:



| Parameter | Observed value |

|---|---|

| Assigned IP | 192.0.2.149 |

| Client MAC | a2:b0:cb:3f:fe:9f |

| Lease duration | 3600 seconds |

| Hostname | Not supplied |



The server log independently recorded the DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, and DHCPACK messages.



The packet capture and server-side records agreed on the assigned client IP and DHCP server identifier.



\## 9. DHCP Server Configuration Analysis



The dnsmasq server log confirmed:



\- dnsmasq version 2.92.

\- DHCP service enabled with DNS disabled.

\- Address allocation range from `192.0.2.100` to `192.0.2.150`.

\- DHCP service bound exclusively to `dhcp-server0`.

\- One-hour lease duration.

\- Subnet mask `255.255.255.0`.

\- Broadcast address `192.0.2.255`.

\- Router option `192.0.2.1`.

\- T1 renewal timer of 30 minutes.

\- T2 rebinding timer of 52 minutes and 30 seconds.



The server log also showed that the client requested DNS server information, but no DNS server option was supplied in the observed server response.



\## 10. Rogue DHCP Server Investigation



Unauthorized DHCP servers can provide incorrect network configuration to clients and potentially redirect network traffic.



A common indicator of competing DHCP servers is the presence of multiple Offers from different server identifiers or unexpected source MAC addresses.



\### 10.1 Observed Results



The six-packet capture contained two DHCP Offers.



Both Offers had:



\- Server identifier: `192.0.2.1`

\- Ethernet source MAC: `ba:9e:4b:56:96:a4`

\- Offered IP address: `192.0.2.149`



No competing server identity was observed.



\### 10.2 Security Assessment



The observed traffic was consistent with the configured DHCP server operating in the isolated lab.



No unauthorized DHCP server was identified from the available packet capture.



This does not prove that rogue DHCP servers are absent from other networks or that every possible rogue-server scenario has been tested.



\## 11. Security Recommendations



\- Enable DHCP snooping on managed network switches where supported.

\- Configure trusted DHCP server-facing switch ports.

\- Monitor DHCP Offer messages for unexpected server identifiers and MAC addresses.

\- Investigate conflicting DHCP configurations.

\- Restrict unauthorized access to network infrastructure.

\- Maintain DHCP server logs for incident investigation.

\- Validate gateway, DNS, subnet, and lease parameters distributed to clients.



\## 12. Evidence Collected



\### Screenshots



The following screenshots are stored in the `screenshots` directory:



1\. `01-dhcp-dora-overview.png`

2\. `02-dhcp-lab-evidence-183630.png`

3\. `03-dhcp-lab-evidence-185150.png`



\### Server-side evidence



The following files are stored in `evidence/kali/`:



\- `dhcp-dora-capture.pcapng`

\- `dnsmasq.log`

\- `dnsmasq.leases`



The original PCAPNG file is excluded from Git tracking through the repository `.gitignore` rule.



\## 13. Scope and Limitations



This investigation was conducted in a controlled educational environment using isolated DHCP network namespaces.



The exercise demonstrated DHCP address allocation, server identification, packet inspection, and lease verification.



The following limitations apply:



\- No competing or unauthorized DHCP server was confirmed.

\- The capture represents only the observed lab session.

\- No production network or enterprise DHCP infrastructure was assessed.

\- The investigation does not establish the absence of rogue DHCP servers elsewhere.

\- The results should not be interpreted as a complete network security assessment.



\## 14. Conclusion



The investigation successfully demonstrated DHCP DORA communication and address allocation in an isolated lab.



The client received `192.0.2.149` from the configured DHCP server at `192.0.2.1`. Packet-level evidence, dnsmasq logs, and the lease file provided consistent results.



The capture showed two Discover messages, two Offers, one Request, and one ACK. Both observed Offers originated from the same DHCP server identity.



No rogue DHCP server activity was confirmed in the captured traffic.



This exercise strengthened practical understanding of DHCP communication, server identification, lease management, packet analysis, and rogue DHCP detection concepts.



\## 15. Skills Demonstrated



\- DHCP protocol analysis

\- DHCP DORA process investigation

\- Wireshark packet inspection

\- TShark command-line analysis

\- DHCP server configuration

\- dnsmasq log analysis

\- DHCP lease investigation

\- IP and MAC address identification

\- Network namespace lab configuration

\- Rogue DHCP detection concepts

\- Security evidence preservation

\- Technical reporting and documentation

