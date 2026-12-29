# Lab 34 — TCP SYN Flood Detection Analysis Report

## 1. Objective
Analyze a controlled TCP connection to establish a baseline for identifying possible SYN flood indicators.

## 2. Test Environment
- Windows 10 Pro (64-bit)
- Wireshark / TShark 4.6.10
- Npcap 1.90
- Npcap Loopback Adapter
- 127.0.0.1:44444

## 3. Methodology
A temporary TCP listener was created on localhost port 44444. A single TCP client connection was initiated while TShark captured traffic for 20 seconds.

No SYN flood was generated.

## 4. Packet Analysis

| Metric | Observation |
|---|---|
| TCP conversations | 1 |
| Total frames | 7 |
| Total bytes | 332 |
| Client-to-server | 3 frames |
| Server-to-client | 4 frames |
| Duration | 0.2333 seconds |
| Initial SYN-only packets | 1 |
| SYN retransmissions | None observed |
| RST packets | 0 |
| TCP payload | 0 bytes |

### Handshake
- Frame 1: SYN
- Frame 2: SYN-ACK
- Frame 3: ACK

The three-way handshake completed.

### Connection Teardown
FIN flags appeared in frames 4 and 6. The observed teardown was irregular, so no claim of a clean connection close is made.

## 5. SYN Flood Detection Indicators
A real investigation should examine:
- High rates of SYN-only packets.
- Large numbers of incomplete handshakes.
- SYN-to-ACK response ratios.
- SYN retransmissions and timing patterns.
- Source-address distribution.
- Server connection backlog and resource utilization.

These indicators require a suitable network capture and server-side telemetry. They were not established by this baseline.

## 6. Security Assessment
The capture shows one completed localhost TCP handshake. It contains no evidence of a SYN flood.

This is a baseline exercise, not an attack simulation or a validation of SYN flood protection.

## 7. Limitations
- Single local connection.
- No external network traffic.
- Short capture period.
- No production server or backlog testing.
- No distributed-source analysis.
- No mitigation-control testing.

## 8. Conclusion
The exercise demonstrates how to identify the initial TCP three-way handshake and inspect basic packet-level indicators relevant to SYN flood investigations.

A larger, controlled and authorized test environment with server telemetry would be necessary to evaluate actual SYN flood behavior and defensive controls.

## 9. Evidence
- README.md
- evidence/tcp-handshake-baseline-2026-12-30.txt
- captures/localhost-tcp-test.pcapng (local capture; excluded from Git)
