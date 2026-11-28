

\# Exercise 06: UDP Traffic Analysis



\## 1. Objective



The objective of this exercise is to understand UDP communication, analyse DNS traffic, inspect UDP packet headers, and identify QUIC traffic using Wireshark.



\## 2. Tools Used



\- Wireshark

\- Windows 11

\- PowerShell

\- nslookup



\## 3. Practical Activities



\### 3.1 DNS Traffic Analysis Using UDP



Generated DNS traffic using the following PowerShell command:



```powershell

nslookup example.com

```



Applied the following Wireshark display filter:



```wireshark

dns

```



\*\*Observation:\*\*



\- Successfully captured DNS query and response packets.

\- Identified UDP as the transport protocol.

\- Observed DNS communication using destination port 53.



\### 3.2 DNS Query Analysis



Inspected the DNS query packet for `example.com`.



\*\*Observed packet details:\*\*



| Field | Value |

|---|---|

| Packet Number | 162 |

| Source Port | 50062 |

| Destination Port | 53 |

| Transaction ID | 0x0002 |

| Query Name | example.com |

| Query Type | A |

| Query Class | IN |



\*\*Observation:\*\*



The client sent a DNS query from a temporary source port to destination port 53.



The A record query requested the IPv4 address associated with `example.com`.



\### 3.3 DNS Response Analysis



Inspected the corresponding DNS response packet.



\*\*Observed packet details:\*\*



| Field | Value |

|---|---|

| Packet Number | 163 |

| Source Port | 53 |

| Destination Port | 50062 |

| Transaction ID | 0x0002 |

| Response Status | No error |

| Answer Records | 2 |

| Response Time | 69.532800 ms |



\*\*Returned IPv4 addresses:\*\*



\- 104.20.23.154

\- 172.66.147.243



\*\*Observation:\*\*



The DNS server returned two IPv4 addresses in response to the client's query.



The matching transaction ID helped identify the corresponding query and response.



\### 3.4 UDP Packet Header Analysis



Applied the following Wireshark display filter:



```wireshark

udp

```



Inspected a UDP packet and observed the following details:



| Field | Value |

|---|---|

| Packet Number | 161 |

| Source Port | 53 |

| Destination Port | 50061 |

| UDP Length | 129 bytes |

| Checksum | 0xb64e |

| Payload Length | 121 bytes |



\*\*Observation:\*\*



The selected packet was a DNS response transported over UDP.



\### 3.5 QUIC Traffic Analysis



Inspected QUIC traffic using the UDP display filter.



Selected packet number 221.



\*\*Observed packet details:\*\*



| Field | Value |

|---|---|

| Packet Number | 221 |

| Protocol | QUIC |

| IP Version | IPv6 |

| Source Port | 55150 |

| Destination Port | 443 |

| UDP Length | 1238 bytes |

| UDP Payload Length | 1230 bytes |

| Checksum | 0xdb6a |



\*\*Observation:\*\*



QUIC uses UDP as its transport protocol. The selected packet used destination port 443, commonly associated with QUIC-based HTTPS communication.



\## 4. Wireshark Display Filters Used



| Display Filter | Purpose |

|---|---|

| `dns` | Display DNS packets |

| `udp` | Display UDP packets |



\## 5. Screenshots



The following screenshots document the practical activities:



1\. `01-udp-dns-query.png` – DNS query analysis.

2\. `02-udp-dns-response.png` – DNS response analysis.

3\. `03-quic-over-udp.png` – QUIC traffic over UDP.



\## 6. Capture File



The Wireshark packet capture is saved locally as:



`06-udp-traffic-analysis.pcapng`



\## 7. Conclusion



In this exercise, UDP communication was analysed using Wireshark.



DNS queries and responses for `example.com` were successfully captured and inspected. UDP source and destination ports, packet length, checksum, DNS transaction ID, and returned IPv4 addresses were identified.



QUIC traffic over UDP was also analysed, demonstrating the use of UDP for modern encrypted web communication.



This exercise improved practical understanding of UDP packet structure, DNS communication, and QUIC traffic analysis.



