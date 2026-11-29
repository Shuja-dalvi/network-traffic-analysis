# TCP Retransmission Analysis

## 1. Objective

The objective of this exercise was to identify and investigate TCP retransmission packets using Wireshark and understand how TCP maintains reliable data transmission.

## 2. Introduction

TCP (Transmission Control Protocol) provides reliable data transmission between devices.

When a TCP segment is not acknowledged as expected, the sender may retransmit the segment to ensure reliable communication.

TCP retransmissions can occur due to packet loss, network congestion, transmission delays, or packet delivery problems.

Wireshark provides TCP analysis features that help identify retransmissions, duplicate acknowledgments, and other TCP communication events.

## 3. Tools Used

- Wireshark
- Windows 11
- PowerShell
- Npcap
- Web browser

## 4. Procedure

1. Opened Wireshark.
2. Selected the active Wi-Fi network interface.
3. Started capturing network traffic.
4. Generated network traffic by accessing websites.
5. Stopped the packet capture.
6. Applied the following display filter:

   ```wireshark
   tcp.analysis.retransmission
   ```

7. Identified TCP retransmission packets.
8. Inspected TCP packet details, including sequence numbers, acknowledgment numbers, and segment length.
9. Identified the relevant TCP conversation using its stream index.
10. Applied additional filters to investigate duplicate acknowledgments and retransmission events.
11. Captured screenshots for documentation.

## 5. Wireshark Display Filters

**TCP retransmissions:**

```wireshark
tcp.analysis.retransmission
```

**TCP stream identification:**

```wireshark
tcp.stream eq 7
```

**Packets with a specific TCP sequence number:**

```wireshark
tcp.stream eq 7 && tcp.seq == 30494
```

**Duplicate acknowledgments:**

```wireshark
tcp.stream eq 7 && tcp.analysis.duplicate_ack
```

These filters helped identify retransmission events and investigate the TCP communication between the client and server.

## 6. Observations

The following observations were made during the Wireshark packet analysis:

- TCP retransmission packets were identified.
- Duplicate acknowledgment packets were observed in TCP stream 7.
- Wireshark identified multiple duplicate ACK events.
- A retransmission event was identified in packet number 252.
- The retransmitted packet had a sequence number of 30494.
- The acknowledgment number was 73039.
- The TCP segment length was 1255 bytes.
- A duplicate ACK packet (packet 231) had acknowledgment number 30494 and a TCP segment length of 0 bytes.

### 6.1 Duplicate ACK Analysis

The duplicate acknowledgment packets showed that the client repeatedly acknowledged the same expected sequence number.

This behavior can indicate that TCP data has not arrived in the expected order or that a segment may be missing.

### 6.2 TCP Retransmission Analysis

Wireshark identified packet 252 as a TCP retransmission.

The packet contained:

| Field | Observed value |
|---|---|
| TCP stream | 7 |
| Source port | 443 |
| Destination port | 53081 |
| Sequence number | 30494 |
| Acknowledgment number | 73039 |
| TCP segment length | 1255 bytes |

The retransmission and duplicate acknowledgment events demonstrate TCP's mechanisms for handling potentially missing or delayed data.

**Note:** The original transmission corresponding to packet 252 was not confirmed in the available capture. Therefore, the exact cause of the retransmission cannot be established from this capture alone.

## 7. Security and Network Analysis Importance

TCP retransmission analysis helps network administrators and security analysts:

- Investigate possible packet loss.
- Identify network congestion.
- Troubleshoot unreliable network connections.
- Understand TCP communication behavior.
- Investigate network performance issues.
- Recognize abnormal or inefficient network communication patterns.

## 8. Screenshots

The following screenshots demonstrate the practical analysis:

1. TCP retransmission display filter and packet list.
2. TCP retransmission packet details.
3. Additional retransmission details from the new capture.
4. Duplicate acknowledgment packet details.
5. TCP retransmission conversation overview.

## 9. Conclusion

This exercise provided practical experience in identifying and analyzing TCP retransmission packets using Wireshark.

The analysis included TCP retransmission identification, duplicate acknowledgment investigation, sequence number inspection, acknowledgment number analysis, and TCP stream filtering.

It improved my understanding of TCP reliability mechanisms and how Wireshark can be used to investigate network communication and troubleshoot network performance issues.