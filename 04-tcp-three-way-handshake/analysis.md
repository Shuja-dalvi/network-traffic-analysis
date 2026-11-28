# TCP Three-Way Handshake Analysis

## Project Overview

This exercise demonstrates the TCP three-way handshake using Wireshark. The purpose is to understand how a TCP connection is established between a client and a server before data communication begins.

## Objectives

- Understand the TCP three-way handshake.
- Capture TCP connection establishment packets using Wireshark.
- Identify SYN, SYN-ACK, and ACK flags.
- Examine source and destination IP addresses.
- Understand TCP source and destination ports.
- Analyse the sequence of packets involved in establishing a TCP connection.

## Tools and Technologies

- **Wireshark:** Network protocol analyser used to capture and inspect TCP packets.
- **Windows 11:** Operating system used for the practical exercise.
- **Windows PowerShell:** Used to generate TCP traffic.
- **GitHub:** Used to document and maintain the project.

## Practical Implementation

### 1. Capturing Network Traffic

Started a live packet capture using the Wi-Fi network interface in Wireshark.

### 2. Generating TCP Traffic

Used the following PowerShell command to generate HTTP traffic:

```powershell
curl.exe http://example.com
```

This generated TCP traffic that was captured in Wireshark.

### 3. Applying Wireshark Display Filters

Used the following display filters:

| Display Filter | Purpose |
|---|---|
| `tcp.flags.syn == 1` | Displays TCP packets with the SYN flag set |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | Displays TCP SYN-ACK packets |
| `tcp.port == 64184 && tcp.port == 443` | Displays traffic involving the identified TCP connection |

### 4. Analysing the TCP Three-Way Handshake

The following three packets were identified:

**Packet 1 – SYN**

- Source: `10.174.232.201`
- Destination: `204.79.197.222`
- Source Port: `64184`
- Destination Port: `443`
- TCP Flag: SYN

The client sends a SYN packet to request a TCP connection.

**Packet 2 – SYN-ACK**

- Source: `204.79.197.222`
- Destination: `10.174.232.201`
- Source Port: `443`
- Destination Port: `64184`
- TCP Flags: SYN, ACK

The server acknowledges the client's request and responds with a SYN-ACK packet.

**Packet 3 – ACK**

- Source: `10.174.232.201`
- Destination: `204.79.197.222`
- Source Port: `64184`
- Destination Port: `443`
- TCP Flag: ACK

The client acknowledges the server's response, completing the TCP three-way handshake.

## TCP Three-Way Handshake Process

1. **SYN:** Client requests a connection.
2. **SYN-ACK:** Server acknowledges the request.
3. **ACK:** Client acknowledges the server's response.

After these three steps, the TCP connection is established.

## Screenshots

### 1. TCP Three-Way Handshake

The screenshot shows the SYN, SYN-ACK, and ACK packets captured using Wireshark.

![TCP Three-Way Handshake](screenshots/01-tcp-three-way-handshake.png)

## Key Findings

- TCP uses a three-way handshake to establish connections.
- SYN, SYN-ACK, and ACK flags are essential parts of the connection establishment process.
- Source and destination ports help identify individual TCP connections.
- Wireshark can be used to inspect and analyse TCP connection establishment.

## Learning Outcomes

Through this practical exercise, I learned how TCP connections are established, how to identify the three handshake packets, and how to analyse TCP communication using Wireshark.

## Conclusion

The TCP three-way handshake was successfully captured and analysed using Wireshark. This exercise improved my understanding of TCP connection establishment and practical network traffic analysis.