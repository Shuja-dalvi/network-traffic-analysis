# Nmap UDP Service Version Detection Analysis

## 1. Objective

To analyze UDP services using Nmap service/version detection and Wireshark. The lab investigates UDP port states, service identification, UDP probes, and application-level request-response communication.

## 2. Tools and Environment

- Windows 11
- Windows PowerShell 5.1
- Nmap 7.993
- Wireshark 4.6.10
- Npcap Loopback Adapter
- UDP test server using PowerShell
- Target: 127.0.0.1
- UDP test port: 5013

## 3. Nmap UDP Scan

Command:

    nmap -sU -Pn -p 5013 127.0.0.1

Result:

- Port: 5013/udp
- State: open|filtered
- Service label: fmpro-v6

The open|filtered state means Nmap could not determine whether the UDP port was open or filtered because it did not receive a response to its probe.

## 4. UDP Service Version Detection

Command:

    nmap -sU -sV -Pn -p 5013 127.0.0.1

Result:

- Port: 5013/udp
- State: open|filtered
- Service label: fmpro-v6
- No application version was identified.
- Scan duration: approximately 105.28 seconds.

The fmpro-v6 label is a service association from Nmap's service database. It does not confirm that this application was running on the target port.

## 5. Wireshark UDP Probe Analysis

Display filter:

    udp.port == 5013

During the Nmap UDP scan, Wireshark captured outbound UDP probes directed to port 5013.

The captured probes did not show a corresponding server response.

## 6. Application-Level UDP Communication Test

A PowerShell UDP server was created and bound to port 5013.

The client sent a test message:

    WIRESHARK-LAB24

The server received the message and returned:

    UDP Service Detection Response

The client successfully received the server response.

This confirmed that application-level UDP communication was working between the client and server on localhost.

## 7. Wireshark Request-Response Analysis

Display filter:

    udp.port == 5013

Two UDP packets were captured:

1. Client-to-server UDP request.
2. Server-to-client UDP response.

The packet capture demonstrated bidirectional UDP communication over the loopback interface.

## 8. Key Observations

- UDP does not establish a TCP-style connection before transmitting data.
- UDP applications can exchange messages without a handshake.
- Nmap may report open|filtered when it receives no response to a UDP probe.
- Service labels do not necessarily confirm the actual application.
- Nmap service/version detection did not identify a version for this test port.
- Wireshark helped distinguish Nmap scan probes from successful application-level communication.

## 9. Conclusion

This lab demonstrated UDP port scanning, service/version detection, and packet-level analysis using Nmap and Wireshark.

The results showed why UDP scan states can be ambiguous and why application-level testing and packet capture are useful for validating UDP communication.

