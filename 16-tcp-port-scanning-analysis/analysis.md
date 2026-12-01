# TCP Port Scanning Detection and Analysis

## 1. Objective

To understand how TCP port scanning works and how network monitoring tools such as Wireshark can identify port-scanning activity by analyzing TCP packet flags and responses.

## 2. Tools Used

- Windows 11
- Windows PowerShell 5.1
- Nmap 7.993
- Wireshark 4.6.10
- Npcap 1.90

## 3. Lab Environment

- Target IP Address: 127.0.0.1 (localhost)
- Scan Type: TCP SYN Scan
- Scan Command: nmap -sS -p 5006-5008 127.0.0.1
- Open TCP Ports: 5006, 5007
- Closed TCP Port: 5008

Two local TCP test servers were created using PowerShell on ports 5006 and 5007. Port 5008 was left without a listening service to demonstrate a closed port.

## 4. Nmap Port Scan

The following command was executed:

    nmap -sS -p 5006-5008 127.0.0.1

Nmap returned the following results:

| Port | State | Service Label |
|------|-------|---------------|
| 5006/tcp | Open | wsm-server |
| 5007/tcp | Open | wsm-server-ssl |
| 5008/tcp | Closed | synapsis-edge |

Note: The service labels are Nmap's conventional port-to-service mappings. They do not confirm the actual application running on these ports.

## 5. Wireshark Packet Analysis

The following display filter was used:

    tcp.port >= 5006 && tcp.port <= 5008

The capture showed the following TCP packets:

| Packet No. | Source Port | Destination Port | TCP Flags | Observation |
|------------|-------------|------------------|-----------|-------------|
| 33 | 35285 | 5006 | SYN | Initial scan probe |
| 34 | 5006 | 35285 | SYN, ACK | Open port response |
| 35 | 35285 | 5006 | RST | Scanner resets connection |
| 36 | 35285 | 5007 | SYN | Initial scan probe |
| 37 | 5007 | 35285 | SYN, ACK | Open port response |
| 38 | 35285 | 5007 | RST | Scanner resets connection |
| 39 | 35285 | 5008 | SYN | Initial scan probe |
| 40 | 5008 | 35285 | RST, ACK | Closed port response |

### TCP Flag Analysis

**SYN:**
The SYN flag is used to initiate a TCP connection. Nmap sends SYN packets to the target ports to determine their states.

**SYN-ACK:**
An open TCP port responds with SYN-ACK, indicating that a service is listening.

**RST:**
During a TCP SYN scan, Nmap sends a reset after receiving a SYN-ACK instead of completing the normal three-way handshake.

**RST-ACK:**
A closed TCP port responds with RST-ACK, indicating that no service is listening on that port.

## 6. How to Detect TCP Port Scanning

Possible indicators of TCP port scanning include:

- Multiple SYN packets sent to different destination ports.
- Repeated connection probes from the same source IP address.
- SYN-ACK responses from open ports.
- RST or RST-ACK responses from closed ports.
- A high number of connection attempts within a short period.

These indicators can help security analysts identify potentially suspicious scanning activity.

## 7. Findings

The controlled scan successfully identified two open TCP ports and one closed TCP port.

Wireshark captured the TCP SYN probes and the corresponding responses. The packet sequence demonstrated how a SYN scan identifies open and closed ports without completing a normal TCP three-way handshake.

The experiment was performed exclusively against the local machine (127.0.0.1).

## 8. Conclusion

This practical exercise demonstrated TCP port scanning using Nmap and packet-level analysis using Wireshark.

It improved my understanding of TCP flags, port states, SYN scanning, and network reconnaissance detection.

Port scanning can be used for legitimate network administration and security testing, but unauthorized scanning may indicate reconnaissance activity. Detection should consider traffic patterns and context rather than relying on a single packet.

## 9. Screenshots

### Screenshot 1: Nmap Port Scan and Wireshark Packet Evidence

![Wireshark packet evidence](screenshots/01-nmap-port-scan-wireshark-evidence.png)

### Screenshot 2: Nmap Scan Results

![Nmap scan results](screenshots/02-nmap-scan-results.png)
