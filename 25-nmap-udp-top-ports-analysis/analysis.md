# Nmap UDP Top Ports Scanning and Service Enumeration

## 1. Objective

To scan the most common UDP ports using Nmap, investigate ports reported as open or filtered, perform UDP service/version detection, and analyze the resulting network traffic in Wireshark.

## 2. Tools and Environment

- Windows 11
- Windows PowerShell 5.1
- Nmap 7.993
- Wireshark 4.6.10
- Npcap Loopback Adapter
- Target: 127.0.0.1 (localhost)

## 3. UDP Top 20 Port Scan

Command:

    nmap -sU -Pn --top-ports 20 127.0.0.1

The scan identified most of the tested UDP ports as closed. Ports 137, 1900, and 4500 were reported as open|filtered.

## 4. Targeted UDP Port Scan

Command:

    nmap -sU -Pn -p 137,1900,4500 127.0.0.1

All three ports remained in the open|filtered state.

This result means Nmap did not receive a response sufficient to distinguish an open UDP port from one filtered by a firewall or packet-filtering mechanism.

## 5. UDP Service and Version Detection

Command:

    nmap -sU -sV -Pn --version-light -p 137,1900,4500 127.0.0.1

Nmap displayed the probable service labels:

- UDP 137: netbios-ns
- UDP 1900: upnp
- UDP 4500: nat-t-ike

No specific application version was identified. These service labels are based on Nmap's service database and port associations; they do not confirm that the corresponding services are running.

## 6. Wireshark Packet Analysis

Capture interface: Npcap Loopback Adapter

Display filter:

    udp.port == 137 || udp.port == 1900 || udp.port == 4500

UDP traffic involving the selected ports was observed. One inspected packet used source port 62405 and destination port 1900.

The capture provided packet-level evidence of UDP traffic associated with the scan. The presence of a packet alone does not prove that a UDP service is open or identify the application behind it.

## 7. Key Findings

- Nmap successfully scanned the top 20 common UDP ports on localhost.
- Ports 137, 1900, and 4500 were reported as open|filtered.
- Targeted scanning produced the same port states.
- Lightweight service detection did not identify specific application versions.
- Wireshark captured UDP traffic involving the selected ports.
- UDP scanning can be inconclusive when services do not respond to probes.

## 8. Conclusion

This lab demonstrated UDP top-port scanning, targeted port investigation, lightweight service/version detection, and packet analysis with Wireshark.

The results highlight the limitations of UDP scanning: an open|filtered result is inconclusive and requires additional evidence before a service can be confirmed.
