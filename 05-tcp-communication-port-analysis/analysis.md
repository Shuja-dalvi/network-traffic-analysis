

\# Exercise 05: TCP Communication and Port Analysis



\## 1. Objective



The objective of this exercise is to understand TCP communication, identify commonly used TCP ports, and analyse client-server communication using Wireshark.



\## 2. Tools Used



\- Wireshark

\- Windows 11

\- PowerShell

\- curl



\## 3. Practical Activities



\### 3.1 HTTP Traffic Analysis (TCP Port 80)



Generated HTTP traffic using the following PowerShell command:



```powershell

curl.exe http://example.com

```



Applied the following Wireshark display filter:



```wireshark

tcp.port == 80

```



\*\*Observation:\*\*



\- Successfully captured TCP traffic using port 80.

\- Identified the client-side source port as 50581 in the inspected packet.

\- Identified destination port 80 as the HTTP service port.

\- Observed the SYN flag during TCP connection establishment.



\### 3.2 TCP Three-Way Handshake



Identified the three stages of TCP connection establishment:



1\. SYN – Client requests a TCP connection.

2\. SYN-ACK – Server acknowledges the client's request.

3\. ACK – Client acknowledges the server's response.



The three packets demonstrate successful TCP connection establishment.



\### 3.3 HTTPS Traffic Analysis (TCP Port 443)



Generated HTTPS traffic using:



```powershell

curl.exe https://example.com

```



Applied the following Wireshark display filter:



```wireshark

tcp.port == 443

```



\*\*Observation:\*\*



\- Successfully captured HTTPS-related TCP traffic.

\- Identified TCP port 443 as the HTTPS server port.

\- Observed source port 443 and destination port 60259 in the selected packet.

\- Observed TCP ACK flags.

\- Identified TLS 1.2 in other packets displayed in the capture.



\### 3.4 SSH Traffic Analysis (TCP Port 22)



Applied the following display filter:



```wireshark

tcp.port == 22

```



\*\*Observation:\*\*



No matching packets were found in the current capture. No SSH communication was observed during this exercise.



\### 3.5 FTP Traffic Analysis (TCP Port 21)



Applied the following display filter:



```wireshark

tcp.port == 21

```



\*\*Observation:\*\*



No matching packets were found in the current capture. No FTP communication was observed during this exercise.



\## 4. Common TCP Ports



| Port | Service | Purpose |

|---|---|---|

| 21 | FTP | File Transfer Protocol |

| 22 | SSH | Secure remote access |

| 80 | HTTP | Web communication |

| 443 | HTTPS | Encrypted web communication |



\## 5. Screenshots



The following screenshots document the practical activities:



1\. `01-http-tcp-port-80.png` – HTTP traffic analysis.

2\. `02-https-tcp-port-443.png` – HTTPS traffic analysis.



\## 6. Capture File



The Wireshark packet capture is saved as:



`05-tcp-communication-port-analysis.pcapng`



\## 7. Conclusion



In this exercise, TCP communication and commonly used TCP ports were analysed using Wireshark.



HTTP traffic on port 80 and HTTPS traffic on port 443 were successfully captured and inspected. The TCP three-way handshake was identified, including SYN, SYN-ACK, and ACK packets.



SSH traffic on port 22 and FTP traffic on port 21 were also investigated, but no matching packets were present in the capture.



This exercise improved practical understanding of TCP communication, client-server connections, port identification, and network traffic analysis.



