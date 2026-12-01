# TCP SYN Scan vs TCP Connect Scan Analysis

## 1. Objective

To compare TCP SYN scanning and TCP Connect scanning using Nmap and understand how their packet sequences differ through practical analysis in Wireshark.

## 2. Tools Used

- Windows 11
- Windows PowerShell 5.1
- Nmap 7.993
- Wireshark 4.6.10
- Npcap 1.90

## 3. Lab Environment

- Target IP Address: 127.0.0.1 (localhost)
- Open TCP Port: 5010
- SYN Scan: nmap -sS -p 5010 127.0.0.1
- TCP Connect Scan: nmap -sT -p 5010 127.0.0.1
- Wireshark Display Filter: tcp.port == 5010

A local TCP test server was created using PowerShell and configured to listen on port 5010.

## 4. TCP SYN Scan (-sS)

The following command was executed:

    nmap -sS -p 5010 127.0.0.1

Nmap identified the port as open:

    5010/tcp open

### Packet Analysis

Wireshark captured the following relevant packets:

| Packet No. | Source Port | Destination Port | TCP Flags | Observation |
|------------|-------------|------------------|-----------|-------------|
| 66 | 61469 | 5010 | SYN | Nmap sends initial probe |
| 67 | 5010 | 61469 | SYN, ACK | Server responds; port is open |
| 68 | 61469 | 5010 | RST | Nmap resets the connection |

### Observation

The SYN scan does not complete the normal TCP three-way handshake. After receiving a SYN-ACK response, Nmap sends a reset packet.

This is commonly called a half-open or stealth SYN scan.

## 5. TCP Connect Scan (-sT)

The following command was executed:

    nmap -sT -p 5010 127.0.0.1

Nmap identified the port as open:

    5010/tcp open

### Packet Analysis

Wireshark captured the following packets:

| Packet No. | Source Port | Destination Port | TCP Flags | Observation |
|------------|-------------|------------------|-----------|-------------|
| 9 | 43218 | 5010 | SYN | Client initiates connection |
| 10 | 5010 | 43218 | SYN, ACK | Server accepts connection request |
| 11 | 43218 | 5010 | ACK | Client completes handshake |
| 12 | 43218 | 5010 | RST, ACK | Client resets the connection |

### Observation

The TCP Connect scan completes the normal TCP three-way handshake before terminating the connection.

Unlike a SYN scan, it establishes a full TCP connection.

## 6. Comparison Between SYN Scan and TCP Connect Scan

| Feature | SYN Scan (-sS) | TCP Connect Scan (-sT) |
|---------|----------------|-----------------------|
| Initial packet | SYN | SYN |
| Server response | SYN-ACK | SYN-ACK |
| Completes handshake | No | Yes |
| Final observed packet | RST | RST, ACK |
| Connection establishment | Half-open | Full connection |
| Packet sequence | SYN, SYN-ACK, RST | SYN, SYN-ACK, ACK, RST-ACK |

## 7. Detection and Security Analysis

Security analysts can look for the following indicators:

### SYN Scan Indicators

- SYN packets sent to target ports.
- SYN-ACK responses from open ports.
- RST packets sent before completing the handshake.
- Multiple connection attempts within a short time.

### TCP Connect Scan Indicators

- Complete TCP three-way handshakes.
- Multiple established connections to different ports.
- Connection termination shortly after establishment.
- Repeated connection attempts from the same source.

These indicators can help identify possible reconnaissance activity. They should be evaluated with traffic volume, timing and network context.

## 8. Findings

Both scanning techniques successfully identified TCP port 5010 as open.

The SYN scan generated a three-packet sequence consisting of SYN, SYN-ACK and RST.

The TCP Connect scan generated a four-packet sequence consisting of SYN, SYN-ACK, ACK and RST-ACK.

Wireshark made it possible to observe the differences between the two scanning methods at packet level.

The experiment was performed exclusively against the local machine (127.0.0.1).

## 9. Conclusion

This practical exercise demonstrated the differences between TCP SYN scanning and TCP Connect scanning.

It improved my understanding of Nmap scanning techniques, TCP connection establishment, TCP flags and network reconnaissance detection.

These concepts are useful for cybersecurity professionals, penetration testers and SOC analysts when investigating network scanning activity.

## 10. Screenshots

### Screenshot 1: TCP SYN Scan Evidence

![TCP SYN Scan](screenshots/01-tcp-syn-scan-evidence.png)

### Screenshot 2: TCP Connect Scan Evidence

![TCP Connect Scan](screenshots/02-tcp-connect-scan-evidence.png)

### Screenshot 3: Nmap Scan Results

![Nmap Results](screenshots/03-nmap-scan-results.png)
