# TCP Zero Window Analysis



## 1. Objective



To analyze TCP Zero Window behavior using Wireshark and understand how TCP flow control works when a receiver temporarily cannot accept additional incoming data.



## 2. Tools Used



- Wireshark

- Windows 11

- Windows PowerShell 5.1

- Npcap Loopback Adapter

- TCP protocol



## 3. Lab Environment



A controlled TCP client-server connection was created locally using PowerShell.



| Parameter | Value |

|---|---|

| Server IP | 127.0.0.1 |

| Client IP | 127.0.0.1 |

| Server Port | 5003 |

| Client Port | 62683 |

| Server Receive Buffer | 4096 bytes |

| Capture Interface | Adapter for loopback traffic capture |



The server application initially accepted the connection but did not read incoming data. The client then transmitted a large amount of data to create receiver-side buffer pressure.



## 4. Wireshark Display Filters



The following filters were used during the practical.



**TCP traffic on the test port:**



```wireshark

tcp.port == 5003

```



**TCP Zero Window:**



```wireshark

tcp.analysis.zero_window

```



**TCP Zero Window Probe:**



```wireshark

tcp.analysis.zero_window_probe

```



**TCP Window Update:**



```wireshark

tcp.analysis.window_update

```



## 5. Observations



### 5.1 TCP Connection Establishment



The TCP three-way handshake was observed:



1. Client sent SYN.

2. Server replied with SYN-ACK.

3. Client sent ACK.



This confirmed that the local TCP connection was established successfully.



### 5.2 TCP Zero Window Detection



Wireshark identified a TCP Zero Window packet.



| Parameter | Observed Value |

|---|---|

| Source Port | 5003 |

| Destination Port | 62683 |

| Direction | Server to Client |

| TCP Flags | ACK |

| Window Value | 0 |

| Calculated Window Size | 0 bytes |

| Payload Length | 0 bytes |



The server advertised a receive window of zero bytes while its application was not reading incoming data, indicating that the receiver had no available TCP receive-window space.



### 5.3 TCP Zero Window Probe



Wireshark also identified a TCP Zero Window Probe.



| Parameter | Observed Value |

|---|---|

| Source Port | 62683 |

| Destination Port | 5003 |

| Direction | Client to Server |

| TCP Flags | ACK |

| TCP Payload Length | 1 byte |



The client sent a one-byte probe to check whether the server's advertised receive window had reopened.



### 5.4 Receiver Reads Incoming Data



The server application was subsequently configured to read incoming data.



PowerShell displayed:



```text

Received 8192 bytes

```



This confirmed that the server application consumed some queued incoming data.



However, the latest inspected server packet still advertised a zero window. A separate TCP Window Update was not identified in this capture.



## 6. Analysis



TCP Zero Window is a flow-control condition that occurs when a receiver advertises that it currently has no available receive-window space for additional data.



When the receiver's buffer becomes full:



- The receiver advertises a TCP Window Size of zero.

- The sender stops transmitting normal application data.

- The sender may use Zero Window Probes to check whether the receiver can accept data again.

- When sufficient receive-buffer space becomes available, the receiver can advertise a non-zero window.



This mechanism prevents a sender from overwhelming a receiver with incoming data.



## 7. TCP Zero Window vs Zero Window Probe



| TCP Zero Window | TCP Zero Window Probe |

|---|---|

| Advertised by the receiver | Sent by the sender |

| Indicates zero available receive-window space | Checks whether the receive window has reopened |

| Usually contains no application payload | Can contain a small probe payload |



## 8. Screenshots



The following screenshots provide practical evidence:



1. `01-tcp-zero-window-details.png` — Zero Window packet details.

2. `02-tcp-zero-window-probe.png` — Zero Window Probe packet details.

3. `03-tcp-zero-window-traffic-overview.png` — Overall TCP traffic and packet overview.



## 9. Conclusion



This practical demonstrated TCP Zero Window behavior using a controlled local client-server connection.



Wireshark was used to identify a Zero Window advertisement with a calculated window size of zero bytes and a one-byte Zero Window Probe sent by the client.



The exercise improved my understanding of TCP flow control, receiver buffer limitations, and how TCP handles situations in which a receiver temporarily cannot accept more incoming data.



