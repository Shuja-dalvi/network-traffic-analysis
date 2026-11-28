\# TCP Retransmission Analysis



\## 1. Objective



The objective of this exercise was to identify and investigate TCP retransmission packets using Wireshark.



\## 2. Introduction



TCP (Transmission Control Protocol) provides reliable data transmission between devices.



When a TCP segment is not acknowledged within the expected time, the sender may retransmit the segment to ensure reliable communication.



TCP retransmissions can occur due to packet loss, network congestion, transmission delays, or packet delivery problems.



\## 3. Tools Used



\- Wireshark

\- Windows 11

\- Web browser



\## 4. Procedure



1\. Opened Wireshark.

2\. Selected the active network interface.

3\. Started capturing network traffic.

4\. Generated network traffic by visiting websites.

5\. Stopped the packet capture.

6\. Applied the following display filter:



```wireshark

tcp.analysis.retransmission

```



7\. Identified TCP retransmission packets.

8\. Inspected the TCP packet details, including sequence numbers and acknowledgment numbers.

9\. Captured screenshots for documentation.



\## 5. Wireshark Display Filter



```wireshark

tcp.analysis.retransmission

```



This filter displays packets that Wireshark identifies as TCP retransmissions.



\## 6. Observations



\- TCP retransmission packets were identified in the packet capture.

\- Wireshark highlighted retransmission events using its TCP analysis functionality.

\- Sequence numbers and acknowledgment numbers were inspected.

\- Retransmissions indicate that TCP is attempting to maintain reliable data delivery.



\## 7. Security and Network Analysis Importance



TCP retransmission analysis helps network administrators and security analysts:



\- Investigate packet loss.

\- Identify possible network congestion.

\- Troubleshoot unreliable network connections.

\- Understand TCP communication behavior.

\- Investigate network performance issues.



\## 8. Screenshots



The following screenshots demonstrate the practical analysis:



1\. TCP retransmission display filter and packet list.

2\. TCP retransmission packet details.



\## 9. Conclusion



This exercise provided practical experience in identifying and analyzing TCP retransmission packets using Wireshark.



It improved my understanding of TCP reliability, packet loss, sequence numbers, acknowledgment numbers, and network troubleshooting techniques.

