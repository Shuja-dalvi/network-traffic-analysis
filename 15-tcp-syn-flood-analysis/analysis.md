# TCP SYN Flood Detection and Analysis



## 1. Objective



To understand TCP SYN flood attacks, examine normal TCP three-way handshake behavior, and learn how suspicious SYN traffic patterns can be identified using Wireshark.



## 2. Tools Used



- Wireshark 4.6.10

- Windows 11

- Windows PowerShell 5.1

- Npcap

- TCP localhost test server



## 3. Lab Environment



- Source IP: 127.0.0.1

- Destination IP: 127.0.0.1

- Server port: 5005

- Client port: 57134

- Network interface: Adapter for loopback traffic capture



## 4. Normal TCP Three-Way Handshake



A controlled TCP connection was established between a localhost client and server.



The following packets were captured:



1. SYN - Client initiated the connection.

2. SYN-ACK - Server acknowledged the connection request.

3. ACK - Client completed the handshake.



### Observed TCP Flags



| Packet | SYN | ACK |

|---|---:|---:|

| Client SYN | 1 | 0 |

| Server SYN-ACK | 1 | 1 |

| Client ACK | 0 | 1 |



The capture confirmed that the TCP three-way handshake completed successfully.



## 5. Wireshark Display Filters



Initial SYN packets:



```text

tcp.flags.syn == 1 && tcp.flags.ack == 0

```



SYN-ACK packets:



```text

tcp.srcport == 5005 && tcp.flags.syn == 1 && tcp.flags.ack == 1

```



Final ACK packets for the test connection:



```text

tcp.stream eq 3 && tcp.srcport == 57134 && tcp.dstport == 5005 && tcp.flags.syn == 0 && tcp.flags.ack == 1

```



## 6. Baseline Traffic Observations



| Indicator | Observed |

|---|---:|

| Initial SYN packets | 1 |

| SYN-ACK responses | 1 |

| Final ACK packets | 1 |

| Incomplete handshake | 0 |

| Repeated SYN requests | 0 observed |



These observations represent normal TCP connection behavior in the controlled test.



## 7. Understanding SYN Flood Detection



A TCP SYN flood is a denial-of-service technique that exploits the TCP connection establishment process.



Potential indicators include:



- An unusually high volume of initial SYN packets.

- Many SYN requests without corresponding final ACK packets.

- Repeated connection requests.

- An unusually high rate of connection attempts.

- A large number of half-open TCP connections.



These indicators require further investigation and are not individually conclusive proof of an attack.



## 8. Illustrative SYN Flood Traffic Pattern



The following is a hypothetical example for understanding detection logic. It was not generated or captured during this lab.



| Packet | Source | Destination | TCP Flags |

|---|---|---|---|

| 1 | 192.168.1.10 | Server | SYN |

| 2 | 192.168.1.11 | Server | SYN |

| 3 | 192.168.1.12 | Server | SYN |

| 4 | 192.168.1.13 | Server | SYN |

| 5 | Server | 192.168.1.10 | SYN-ACK |

| 6 | Server | 192.168.1.11 | SYN-ACK |



This example illustrates multiple connection requests without showing completed handshakes. Such a pattern may warrant investigation.



## 9. Conclusion



This lab demonstrated the normal TCP three-way handshake using Wireshark and a controlled localhost connection.



The analysis helped identify the SYN, SYN-ACK, and ACK flags and understand how incomplete handshakes and unusually high SYN traffic volumes can indicate a potential SYN flood.



No actual SYN flood or denial-of-service attack was performed. The suspicious traffic pattern was studied using an illustrative offline example.




