\# TCP vs UDP Traffic Analysis



\## 1. Objective



The objective of this exercise is to capture and compare TCP and UDP traffic using Wireshark and understand their communication mechanisms.



\## 2. Tools Used



\- Wireshark

\- Windows 11

\- PowerShell

\- cURL

\- nslookup



\## 3. TCP Traffic Generation



TCP traffic was generated using the following command:



```powershell

curl.exe --http1.1 http://neverssl.com/

```



The TCP packets were captured and analysed using Wireshark.



\## 4. TCP Three-Way Handshake Analysis



The TCP three-way handshake was observed in Wireshark.



\### Step 1: SYN



\- SYN: Set

\- ACK: Not Set

\- Source Port: 65535

\- Destination Port: 80



\### Step 2: SYN-ACK



\- SYN: Set

\- ACK: Set



\### Step 3: ACK



\- SYN: Not Set

\- ACK: Set



The three packets demonstrate how TCP establishes a connection before data transmission.



\## 5. UDP Traffic Generation



UDP traffic was generated using:



```powershell

nslookup example.com

```



DNS packets were captured and analysed using Wireshark.



\## 6. UDP Packet Analysis



\### DNS Query



\- Source Port: 55433

\- Destination Port: 53

\- UDP Length: 37 bytes



\### DNS Response



\- Source Port: 53

\- Destination Port: 55433

\- UDP Length: 65 bytes



The DNS query and response demonstrate UDP communication between a client and a DNS server.



\## 7. TCP vs UDP Comparison



| Feature | TCP | UDP |

|---|---|---|

| Connection | Connection-oriented | Connectionless |

| Handshake | Three-way handshake | No TCP-style handshake |

| Reliability | Reliable delivery mechanisms | No delivery guarantee |

| Acknowledgement | Uses ACK flags | No TCP-style ACK |

| Header Size | Minimum 20 bytes | 8 bytes |

| Example | HTTP over TCP | DNS over UDP |



\## 8. Wireshark Display Filters



TCP filter:



```wireshark

tcp

```



UDP filter:



```wireshark

udp

```



\## 9. Screenshots



1\. TCP SYN packet

2\. TCP SYN-ACK packet

3\. TCP ACK packet

4\. UDP DNS query packet



\## 10. Conclusion



This exercise provided practical experience in capturing and analysing TCP and UDP traffic using Wireshark.



The TCP three-way handshake was successfully identified, and UDP DNS query and response packets were examined.



The exercise demonstrated the differences between TCP and UDP communication, including connection establishment, acknowledgement mechanisms, and packet structure.

