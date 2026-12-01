# TCP Keep-Alive Analysis



## 1. Objective



To analyze TCP Keep-Alive behavior using Wireshark and understand how TCP maintains idle connections by periodically sending probe packets to check whether the remote endpoint is still reachable.



## 2. Tools Used



- Wireshark

- Windows 11

- Windows PowerShell 5.1

- Npcap Loopback Traffic Capture

- .NET TCP Client and TCP Listener



## 3. Lab Environment



- Network Interface: Adapter for loopback traffic capture

- Protocol: TCP

- Server IP: 127.0.0.1

- Client IP: 127.0.0.1

- Server Port: 5004

- Client Port: 59757

- Keep-Alive Idle Time: 10 seconds

- Keep-Alive Probe Interval: 1 second



## 4. Procedure



1. Created a TCP listener on 127.0.0.1 using PowerShell.

2. Established a TCP client connection to server port 5004.

3. Verified that the TCP connection was successfully established.

4. Enabled the TCP Keep-Alive socket option on the client.

5. Configured the Keep-Alive idle time to 10 seconds and the probe interval to 1 second using the Windows socket IOControl method.

6. Started packet capture using the Adapter for loopback traffic capture interface in Wireshark.

7. Applied the display filter `tcp.port == 5004`.

8. Observed TCP Keep-Alive and TCP Keep-Alive ACK packets.



## 5. Wireshark Observations



The following packet types were observed:



- TCP Keep-Alive: A probe packet sent to check whether an idle TCP connection is still active.

- TCP Keep-Alive ACK: An acknowledgment from the remote endpoint indicating that it is responding to the probe.



The capture demonstrated that the TCP connection remained active while Keep-Alive probes were exchanged.



## 6. Key Findings



- TCP Keep-Alive helps detect unresponsive or unreachable endpoints during idle connections.

- Keep-Alive probes can help identify connections that may no longer be usable.

- The receiving endpoint can respond with an acknowledgment to confirm that the connection is still responsive.

- Wireshark can identify Keep-Alive probes and acknowledgments during packet analysis.



## 7. Screenshots



1. 01-tcp-keep-alive-probe.png

2. 02-tcp-keep-alive-ack.png

3. 03-tcp-keep-alive-packet-details.png



## 8. Conclusion



In this practical exercise, TCP Keep-Alive functionality was enabled and configured on a local TCP client connection. Wireshark was used to capture and analyze Keep-Alive probes and their acknowledgments.



This exercise provided practical experience with TCP connection maintenance, socket configuration, and network packet analysis.


