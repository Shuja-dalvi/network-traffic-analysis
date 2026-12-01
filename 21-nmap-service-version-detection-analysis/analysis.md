\# Nmap Service and Version Detection Analysis



\## 1. Objective



To identify services and their versions running on open TCP ports using Nmap service detection. This lab also uses Wireshark to inspect network traffic generated during service and version detection and understand how Nmap communicates with services during reconnaissance.



\## 2. Tools and Environment



\- Nmap 7.993

\- Wireshark 4.6.10

\- Windows 11

\- Windows PowerShell 5.1

\- Npcap Loopback Adapter

\- Target: Local Windows machine (10.59.66.201)

\- Scan type: TCP service and version detection (`-sV`)



\## 3. Initial Service and Version Detection Scan



An Nmap service detection scan was performed against selected open TCP ports identified in the previous lab.



\*\*Command used:\*\*



```bash

nmap -sV -Pn -p 135,139,445,623,902,912 10.59.66.201

```



\*\*Scan results:\*\*



| Port | State | Service | Version / Identification |

|---|---|---|---|

| 135/tcp | Open | msrpc | Microsoft Windows RPC |

| 139/tcp | Open | netbios-ssn | Microsoft Windows netbios-ssn |

| 445/tcp | Open | microsoft-ds? | Version not identified |

| 623/tcp | Open | oob-ws-http? | Intel AMT response fingerprint |

| 902/tcp | Open | ssl/vmware-auth | VMware Authentication Daemon 1.10 |

| 912/tcp | Open | vmware-auth | VMware Authentication Daemon 1.0 |



Nmap also identified the operating system as Windows.



\*\*Observation:\*\*



Nmap successfully identified several services, including Microsoft Windows RPC, NetBIOS, and VMware Authentication Daemon. However, it could not confidently identify the services on ports 445 and 623.



The response from port 623 contained the server identification:



`Intel(R) Active Management Technology 12.0.96.2562`



\## 4. High-Intensity Service Detection



A second scan was performed using the highest Nmap service-detection intensity to investigate ports 445 and 623.



\*\*Command used:\*\*



```bash

nmap -sV --version-intensity 9 -Pn -p 445,623 10.59.66.201

```



\*\*Results:\*\*



| Port | State | Service |

|---|---|---|

| 445/tcp | Open | microsoft-ds? |

| 623/tcp | Open | oob-ws-http? |



The scan completed in approximately 44.58 seconds.



\*\*Observations:\*\*



\- Increasing the service-detection intensity did not improve the service identification for ports 445 and 623.

\- Port 623 continued to return an HTTP response.

\- The response contained Intel Active Management Technology server information.

\- Nmap continued to classify the service as unrecognized.



\*\*Finding:\*\*



Higher version-detection intensity does not guarantee successful identification of every service. Some services may return responses that Nmap cannot confidently match to its service database.



\## 5. Wireshark Analysis of VMware Service on Port 902



Wireshark was used with the Npcap Loopback Adapter to inspect TCP traffic generated during the Nmap service-detection scan.



\*\*Capture details:\*\*



\- Capture interface: Npcap Loopback Adapter

\- Display filter: `tcp.port == 902`

\- Target port: 902/tcp

\- Identified service: VMware Authentication Daemon



\*\*Observed TCP packets:\*\*



\- SYN

\- SYN retransmission

\- SYN, ACK

\- RST

\- PSH, ACK



\*\*Packet details:\*\*



| Field | Observed value |

|---|---|

| TCP header length | 20 bytes |

| TCP segment payload length | 137 bytes |

| TCP data | 137 bytes |



\*\*Analysis:\*\*



The SYN and SYN-ACK packets demonstrated TCP connection activity between Nmap and the target service. A reset packet was also observed.



A PSH, ACK packet containing 137 bytes of TCP payload was inspected. This demonstrated that application data was exchanged during the captured communication.



\*\*Finding:\*\*



Wireshark provided packet-level visibility into communication involving the VMware Authentication Daemon on port 902. The capture demonstrated TCP connection activity and application data transfer.



\## 6. Wireshark Analysis of Intel AMT Service on Port 623



A separate Wireshark investigation was performed against TCP port 623.



\*\*Capture details:\*\*



\- Capture interface: Npcap Loopback Adapter

\- Display filter: `tcp.port == 623`

\- Target port: 623/tcp

\- Service identification: Intel Active Management Technology



\*\*Observed TCP packets:\*\*



\- SYN

\- SYN, ACK

\- RST



A separate service-detection capture also showed application data.



\*\*Observed HTTP response:\*\*



```text

HTTP/1.1 400 Bad Request

```



Nmap's service fingerprint also identified the server:



```text

Intel(R) Active Management Technology 12.0.96.2562

```



\*\*Packet detail:\*\*



\- TCP segment payload length observed: 33 bytes in the selected packet.



\*\*Analysis:\*\*



The HTTP 400 response indicated that the service received a request it could not process as a valid HTTP request. Although the response represented a bad request, it exposed useful information about the server software.



\*\*Finding:\*\*



The captured HTTP response supported the identification of Intel Active Management Technology on port 623.



\## 7. Key Findings



1\. Nmap successfully identified Windows RPC, NetBIOS, and VMware Authentication Daemon services.

2\. VMware Authentication Daemon was identified on TCP ports 902 and 912.

3\. Intel Active Management Technology information was identified from the response on TCP port 623.

4\. Increasing version-detection intensity did not improve identification of ports 445 and 623.

5\. Wireshark captured TCP connection activity and application data involving port 902.

6\. Wireshark revealed an HTTP 400 Bad Request response from port 623.

7\. Service detection can reveal useful information even when Nmap cannot confidently identify a service.



\## 8. Conclusion



This practical exercise demonstrated how Nmap service and version detection can identify services running on open TCP ports.



The initial scan successfully identified Microsoft Windows RPC, NetBIOS, and VMware Authentication Daemon services. Further investigation of ports 445 and 623 demonstrated that increasing service-detection intensity does not always guarantee accurate service identification.



Wireshark provided additional visibility into TCP communication and application-level responses. The investigation of port 902 demonstrated TCP data exchange, while the investigation of port 623 revealed an HTTP 400 Bad Request response containing Intel Active Management Technology server information.



Overall, this lab improved practical understanding of network reconnaissance, service identification, version detection, TCP communication, and packet-level traffic analysis.



\## 9. Screenshots and Evidence



The following screenshots document the practical work:



1\. `01-nmap-service-version-detection.png` - Initial Nmap service and version detection results.

2\. `02-high-intensity-service-detection.png` - High-intensity service detection results.

3\. `03-wireshark-vmware-port-902-data.png` - Wireshark analysis of VMware service traffic on port 902.

4\. `04-wireshark-intel-amt-port-623.png` - Wireshark analysis of the HTTP response on port 623.



All screenshots are stored in the `screenshots` directory of this lab.

