# Wireshark Display Filters – Network Traffic Analysis

## 1. Project Overview

This practical exercise focuses on using Wireshark display filters to identify, isolate, and analyse different types of network traffic.

Display filters help network analysts examine specific protocols, IP addresses, and port numbers without changing the original packet capture.

## 2. Objectives

- Understand how Wireshark display filters work.
- Identify TCP, UDP, DNS, QUIC, and ICMP traffic.
- Filter packets using IP addresses.
- Analyse TCP traffic involving port 443.
- Practise combining multiple display filters.
- Generate ICMP traffic using Windows PowerShell.
- Inspect ICMP Echo Request and Echo Reply packets.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | Network packet capture and analysis |
| Windows 11 | Operating system |
| Windows PowerShell | Generate network traffic |
| GitHub | Project documentation |

## 4. Practical Activities

### 4.1 TCP Traffic Analysis

**Display filter:**

```wireshark
tcp
```

**Observation:**

Applied the TCP filter to identify TCP packets in the captured network traffic. Examined packet information and protocol details.

**Screenshot:** `01-tcp-packet-analysis.png`

### 4.2 UDP Traffic Analysis

**Display filter:**

```wireshark
udp
```

**Observation:**

Applied the UDP filter to isolate User Datagram Protocol traffic and inspect the captured packets.

**Screenshot:** `02-udp-packet-analysis.png`

### 4.3 QUIC Traffic Analysis

**Display filter:**

```wireshark
quic
```

**Observation:**

Used the QUIC display filter to identify QUIC packets in the network capture and inspect their packet details.

**Screenshot:** `03-quic-display-filter.png`

### 4.4 IP Address Filtering

**Display filter:**

```wireshark
ip.addr == 34.107.243.93
```

**Observation:**

Filtered packets involving the specified IPv4 address. This helped identify network communication associated with that address.

**Screenshot:** `04-ip-address-filter.png`

### 4.5 HTTPS Port Filtering

**Display filter:**

```wireshark
tcp.port == 443
```

**Observation:**

Used the filter to identify TCP traffic where either the source or destination port was 443. Port 443 is commonly used for HTTPS communication.

**Screenshot:** `05-https-port-filter.png`

### 4.6 Combined DNS and QUIC Filtering

**Display filter:**

```wireshark
dns || quic
```

**Observation:**

Combined DNS and QUIC filters using the OR (`||`) operator. This displayed packets matching either condition.

**Screenshot:** `06-combined-dns-quic-filter.png`

### 4.7 Combined TCP and IP Address Filtering

**Display filter:**

```wireshark
tcp && ip.addr == 34.107.243.93
```

**Observation:**

Combined the TCP protocol filter with an IP address filter using the AND (`&&`) operator. This displayed TCP packets involving the specified IP address.

**Screenshot:** `07-tcp-and-ip-combined-filter.png`

### 4.8 ICMP Packet Analysis

**Display filter:**

```wireshark
icmp
```

**Traffic generation command:**

Executed the following command in Windows PowerShell:

```powershell
ping 8.8.8.8
```

**Observation:**

Generated ICMP traffic by sending ping requests to Google's public DNS IP address (8.8.8.8).

The ping test completed successfully:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%

Inspected ICMP Echo Request and Echo Reply packets in Wireshark.

**Screenshot:** `08-icmp-packet-analysis.png`

## 5. Display Filters Summary

| Display Filter | Purpose |
|---|---|
| `tcp` | Identify TCP traffic |
| `udp` | Identify UDP traffic |
| `quic` | Identify QUIC traffic |
| `dns` | Identify DNS traffic |
| `icmp` | Identify ICMP traffic |
| `ip.addr == 34.107.243.93` | Filter traffic involving a specific IP address |
| `tcp.port == 443` | Identify TCP traffic involving port 443 |
| `dns || quic` | Display DNS or QUIC packets |
| `tcp && ip.addr == 34.107.243.93` | Display TCP packets involving the specified IP address |

## 6. Key Learnings

Through this practical exercise, I learned:

1. How to apply Wireshark display filters.
2. How to identify different network protocols.
3. How to filter traffic using IPv4 addresses.
4. How to analyse TCP traffic involving port 443.
5. How to combine filters using AND (`&&`) and OR (`||`) operators.
6. How to generate ICMP traffic using PowerShell.
7. How to inspect ICMP Echo Request and Echo Reply packets.
8. How display filters simplify network traffic investigation.

## 7. Conclusion

This exercise provided practical experience in filtering and analysing network traffic using Wireshark.

I gained a better understanding of TCP, UDP, QUIC, DNS, and ICMP protocols, along with the use of IP addresses and port numbers during network communication.

These skills are useful for network troubleshooting, cybersecurity monitoring, and security investigations.

## 8. Project Information

**Project:** Network Traffic Analysis

**Exercise:** Wireshark Display Filters

**Author:** Shuja Mukhtar Dalvi

**Platform:** Windows 11

**Tool:** Wireshark