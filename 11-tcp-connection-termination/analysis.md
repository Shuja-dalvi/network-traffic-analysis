# TCP Connection Termination Analysis

## 1. Objective

The objective of this practical exercise was to understand how TCP connections are terminated using FIN and ACK flags and analyse the termination process using Wireshark.

## 2. Tools Used

- Windows PowerShell 5.1
- Wireshark
- Npcap Loopback Adapter
- .NET TCP Listener and TcpClient

## 3. Experimental Setup

A TCP server was created using PowerShell on the loopback IP address `127.0.0.1` and port `5001`.

A TCP client connected to the server using the same IP address and port.

Wireshark was used to capture and analyse the TCP packets.

**Wireshark Display Filter:**

```wireshark
tcp.port == 5001
```

## 4. TCP Connection Establishment

Before termination, the TCP connection was established through the three-way handshake:

1. SYN – The client initiated a TCP connection.
2. SYN, ACK – The server acknowledged the request.
3. ACK – The client acknowledged the server response.

## 5. TCP Connection Termination

TCP uses a graceful connection termination process involving FIN and ACK flags.

The captured four-way termination sequence was:

| Packet | TCP Flag | Description |
|---|---|---|
| 1173 | FIN, ACK | Client initiated connection termination. |
| 1174 | ACK | Server acknowledged the client's FIN. |
| 1249 | FIN, ACK | Server initiated its connection termination. |
| 1250 | ACK | Client acknowledged the server's FIN. |

This demonstrated the TCP four-way connection termination process.

## 6. Observations

- TCP uses FIN to initiate graceful connection termination.
- ACK confirms the receipt of TCP segments.
- Each endpoint independently closes its sending side.
- TCP connection termination normally involves four segments.
- A TCP RST packet indicates an abrupt connection reset rather than normal graceful termination.

## 7. Screenshots

The following screenshots provide practical evidence of the experiment:

1. `02-tcp-connection-termination-details.png`
2. `03-tcp-four-way-termination.png`

## 8. Conclusion

The practical experiment successfully demonstrated TCP connection termination using PowerShell and Wireshark.

The four-way termination sequence was captured and analysed, showing how the client and server exchange FIN and ACK packets to close a TCP connection gracefully.

This exercise improved practical understanding of TCP connection management and packet-level network traffic analysis.