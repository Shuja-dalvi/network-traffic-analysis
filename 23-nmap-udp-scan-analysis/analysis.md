\# Nmap UDP Scan Analysis



\## 1. Objective



To understand how Nmap performs UDP port scanning, identify open and closed UDP ports, analyze `open|filtered` results, and inspect UDP traffic and ICMP error responses using Wireshark.



\## 2. Tools and Environment



\- Operating System: Windows 11

\- Nmap: 7.993

\- Wireshark: 4.6.10

\- PowerShell: Windows PowerShell 5.1

\- Packet capture: Npcap Loopback Adapter

\- Test interface IPv4 address: `10.59.66.201`

\- Loopback address: `127.0.0.1`



\## 3. UDP Echo Server Setup



A custom UDP echo server was created using PowerShell on localhost, listening on UDP port `5009`.



The server received UDP datagrams and returned the response:



`UDP Echo Response`



A separate PowerShell client sent the message:



`UDP Lab 23 Test`



The client successfully received the server response. Wireshark captured the UDP request and response using the display filter:



`udp.port == 5009`



This demonstrated successful UDP communication without a connection-establishment handshake.



\## 4. Nmap UDP Scan of an Open Port



Command:



```powershell

nmap -sU -Pn -p 5009 127.0.0.1

```



\*\*Observation:\*\*



Nmap reported:



\- Port: `5009/udp`

\- State: `open`

\- Service label: `winfs`



The custom UDP echo server was running on port 5009 and responding to requests. The successful application-level response confirmed that the UDP service was reachable.



Note: `winfs` is Nmap's service-name label for the port and does not establish that the actual application is Windows File Server.



\## 5. Nmap UDP Scan of a Closed Port



Command:



```powershell

nmap -sU -Pn -p 5010 127.0.0.1

```



\*\*Observation:\*\*



Nmap reported:



\- Port: `5010/udp`

\- State: `closed`



No UDP application was listening on this test port.



Wireshark inspection showed an ICMP Destination Unreachable response with:



\- ICMP Type: `3` — Destination Unreachable

\- ICMP Code: `3` — Port Unreachable



This ICMP response explains why Nmap classified UDP port 5010 as closed.



\## 6. Comparison of Open and Closed UDP Ports



Command:



```powershell

nmap -sU -Pn -p 5009,5010 127.0.0.1

```



\*\*Observation:\*\*



| Port | Protocol | Nmap State | Explanation |

|---|---|---|---|

| 5009 | UDP | Open | Custom UDP echo server responded |

| 5010 | UDP | Closed | ICMP Port Unreachable response received |



This comparison demonstrated how UDP application responses and ICMP error messages help Nmap determine port states.



\## 7. UDP Scan of the Local Network Interface



Command:



```powershell

nmap -sU -Pn -p 161 10.59.66.201

```



\*\*Observation:\*\*



Nmap reported UDP port `161` as closed.



This indicates that the scan received a response consistent with a closed UDP port on the tested local interface.



\## 8. Scan of Common UDP Ports



Command:



```powershell

nmap -sU -Pn -p 53,67,68,69,123,137,138,161,500,1900,4500,5353 10.59.66.201

```



\*\*Observed results:\*\*



| Port | Service label | Nmap State |

|---|---|---|

| 53 | domain | closed |

| 67 | dhcps | closed |

| 68 | dhcpc | closed |

| 69 | tftp | closed |

| 123 | ntp | open\\|filtered |

| 137 | netbios-ns | open\\|filtered |

| 138 | netbios-dgm | open\\|filtered |

| 161 | snmp | closed |

| 500 | isakmp | closed |

| 1900 | upnp | open\\|filtered |

| 4500 | nat-t-ike | open\\|filtered |

| 5353 | zeroconf | open\\|filtered |



\*\*Analysis:\*\*



The scan returned a mixture of `closed` and `open|filtered` states.



The `open|filtered` state means Nmap did not receive a response that could distinguish an open UDP service from a filtered port. It does not prove that a service is running or that a firewall is blocking the port.



The service names displayed by Nmap are port-based labels and should not be treated as proof of the actual applications running.



\## 9. Wireshark Analysis of UDP and ICMP



The following display filter was used:



```text

icmp || udp.port == 5010

```



The capture showed the UDP probe sent to port 5010 and an ICMP Destination Unreachable response.



The ICMP packet contained:



\- Type 3: Destination Unreachable

\- Code 3: Port Unreachable



\*\*Analysis:\*\*



When a UDP datagram reaches a host where no application is listening on the destination port, the host can respond with an ICMP Port Unreachable message.



Nmap uses this response as evidence that the UDP port is closed.



\## 10. Important Concepts Learned



\### UDP Scanning



UDP is connectionless and does not use the TCP three-way handshake. Nmap sends UDP probes and analyzes application responses, ICMP errors, or the absence of responses to determine port states.



\### UDP Port States



\- `open`: A UDP application responded to the probe.

\- `closed`: An ICMP Port Unreachable response indicates no application is listening on the destination port.

\- `open|filtered`: Nmap cannot determine whether the port is open or filtered because it received no conclusive response.



\### ICMP Port Unreachable



ICMP Type 3, Code 3 indicates that the destination port is unreachable because no application is listening on that UDP port.



\### UDP and TCP Differences



TCP establishes a connection through a three-way handshake. UDP sends datagrams without establishing a connection, so UDP scanning often depends on application responses and ICMP error messages.



\## 11. Screenshots



The following screenshots document the practical work:



1\. `01-udp-echo-request-response.png` — UDP echo request and response captured in Wireshark.

2\. `02-nmap-udp-open-port.png` — Nmap scan showing UDP port 5009 open.

3\. `03-nmap-udp-closed-port.png` — Nmap scan showing UDP port 5010 closed.

4\. `04-nmap-udp-open-vs-closed.png` — Comparison of open and closed UDP ports.

5\. `05-nmap-udp-open-filtered-analysis.png` — Scan of common UDP ports and their states.

6\. `06-wireshark-udp-icmp-port-unreachable.png` — ICMP Type 3, Code 3 response for the closed UDP port.



\## 12. Conclusion



This practical exercise demonstrated how Nmap performs UDP scanning and how different responses affect port-state classification.



A custom UDP echo server was used to verify an open UDP port, while an unused port produced an ICMP Type 3, Code 3 Port Unreachable response and was classified as closed.



Scanning common UDP ports also demonstrated the `open|filtered` state, highlighting the limitations of UDP scanning when no conclusive response is received.



Wireshark provided packet-level evidence to understand the relationship between UDP probes and ICMP error messages.



The lab improved practical understanding of UDP communication, Nmap port-state detection, ICMP behavior, and network traffic analysis.

