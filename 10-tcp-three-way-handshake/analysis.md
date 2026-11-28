\# TCP Three-Way Handshake Analysis



\## 1. Objective



The objective of this exercise was to understand and analyze the TCP three-way handshake process using Wireshark.



\## 2. Introduction



TCP (Transmission Control Protocol) is a connection-oriented protocol that establishes a reliable connection between a client and a server before transferring data.



TCP uses a three-way handshake to establish a connection.



The three stages are:



1\. SYN (Synchronize)

2\. SYN-ACK (Synchronize-Acknowledgment)

3\. ACK (Acknowledgment)



\## 3. Tools Used



\- Wireshark

\- Windows 11

\- PowerShell

\- curl



\## 4. Practical Procedure



1\. Opened Wireshark.

2\. Selected the active network interface.

3\. Started capturing network traffic.

4\. Generated a TCP connection using:



```powershell

curl.exe https://example.com

```



5\. Stopped the packet capture.

6\. Applied the following display filter:



```wireshark

tcp.flags.syn == 1

```



7\. Selected a SYN packet and followed its TCP stream.

8\. Identified TCP stream number 1.

9\. Applied the stream filter:



```wireshark

tcp.stream eq 1

```



10\. Identified the three TCP handshake packets.



\## 5. TCP Three-Way Handshake



\### Stage 1: SYN



The client sends a SYN packet to the server to request a TCP connection.



\### Stage 2: SYN-ACK



The server responds with a SYN-ACK packet, acknowledging the client's request and sending its own synchronization request.



\### Stage 3: ACK



The client sends an ACK packet to acknowledge the server's response.



After these three steps, the TCP connection is established.



\## 6. Observations



\- The SYN packet was identified.

\- The SYN-ACK response was identified.

\- The final ACK packet was identified.

\- All three packets belonged to the same TCP stream.

\- TCP sequence numbers and acknowledgment numbers were inspected.



\## 7. Importance in Network Security



Understanding TCP handshakes is useful for cybersecurity professionals because it helps with:



\- Network traffic analysis.

\- Understanding connection establishment.

\- Investigating TCP SYN flood attacks.

\- Identifying unusual connection patterns.

\- Troubleshooting TCP communication problems.



\## 8. Screenshots



The following screenshots demonstrate the practical analysis:



1\. TCP three-way handshake packet list.

2\. TCP SYN packet details.

3\. TCP SYN-ACK packet details.



\## 9. Conclusion



This exercise provided practical experience in analyzing the TCP three-way handshake using Wireshark.



It improved my understanding of TCP connection establishment, SYN and ACK flags, sequence numbers, acknowledgment numbers, and network traffic investigation.

