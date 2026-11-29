# TCP Window Size Analysis

## 1. Objective

To analyze TCP Window Size using Wireshark and understand how TCP flow control manages the amount of data a receiver can accept.

## 2. Tools Used

- Wireshark
- Windows 11
- Windows PowerShell
- Npcap
- TCP protocol

## 3. Traffic Generation

The following PowerShell command was used to generate TCP traffic:

```powershell
Test-NetConnection google.com -Port 443
```

The network traffic was captured using Wireshark on the active Wi-Fi network interface.

## 4. Wireshark Display Filters

The following display filters were used to identify and inspect TCP packets.

**TCP traffic:**

```wireshark
tcp.port == 443
```

**TCP SYN packets:**

```wireshark
tcp.flags.syn == 1
```

**TCP stream analysis:**

```wireshark
tcp.stream eq 9
```

## 5. Observations

TCP packets were inspected during the connection establishment and established communication phases.

### 5.1 TCP Handshake Observations

| Parameter | Client SYN | Server SYN-ACK |
|---|---:|---:|
| Source port | 58461 | 443 |
| Destination port | 443 | 58461 |
| TCP Window Value | 65535 | 65535 |
| Window Scale | 8 | 8 |
| Window Scale Multiplier | 256 | 256 |
| MSS | 1440 bytes | 1275 bytes |
| SACK Permitted | Yes | Yes |

Both endpoints advertised a Window Scale factor of 8 during the TCP handshake.

### 5.2 Established TCP Window Observations

| Parameter | Packet 1 | Packet 2 |
|---|---:|---:|
| Advertised Window Value | 255 | 1052 |
| Window Scale Multiplier | 256 | 256 |
| Calculated Window Size | 65,280 bytes | 269,312 bytes |

## 6. Analysis

TCP Window Size is used for flow control. It indicates how much additional data the receiver is advertising that it can accept.

The Window Scale option allows TCP to advertise receive windows larger than the standard 16-bit window field permits.

The Window Scale factor observed during the handshake was 8.

The scaling multiplier is calculated as:

\[
2^8 = 256
\]

### 6.1 Window Size Calculation

For the first established TCP packet:

\[
255 \times 256 = 65,280\text{ bytes}
\]

For the second established TCP packet:

\[
1052 \times 256 = 269,312\text{ bytes}
\]

The advertised receive window increased from 65,280 bytes to 269,312 bytes.

This demonstrates that the advertised receive window can change during TCP communication depending on the receiver's available buffer space.

**Important:** The Window Scale multiplier is not applied to the window values in SYN and SYN-ACK packets. It applies to subsequent window advertisements after window scaling has been negotiated.

## 7. TCP Flow Control Importance

TCP flow control helps prevent a sender from overwhelming the receiver with more data than it can handle.

- A larger receive window allows more unacknowledged data to be transmitted.
- A smaller receive window limits the amount of data the sender can transmit.
- A zero window indicates that the receiver is temporarily unable to accept additional data.

Understanding TCP Window Size helps network administrators investigate communication efficiency and receiver-side flow control.

## 8. Screenshots

The following screenshots demonstrate the practical analysis:

1. TCP window size packet 1.
2. TCP window size packet 2.
3. TCP window size details and calculated receive window.

## 9. Conclusion

Wireshark was used to inspect TCP Window Size and understand its role in TCP flow control.

This practical exercise demonstrated how TCP packets advertise receive window values, how window scaling works, and how the effective receive window can change during an established TCP connection.

It improved my understanding of TCP flow control, receive window advertisements, and Wireshark-based network traffic analysis.