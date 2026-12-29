# Lab 34 — TCP SYN Flood Detection and Analysis

## Objective
Establish a controlled TCP handshake baseline and document the network indicators used to investigate potential TCP SYN flood activity.

## Environment
- Operating System: Windows 10 Pro (64-bit)
- Packet analysis: Wireshark / TShark 4.6.10
- Capture driver: Npcap 1.90
- Interface: Npcap Loopback Adapter
- Test address: 127.0.0.1
- TCP service port: 44444

## Test Method
A temporary TCP listener was started on 127.0.0.1:44444. One TCP client connection was initiated while TShark captured loopback traffic for 20 seconds.

No flood traffic, high-rate traffic, or external-target testing was performed.

## Results
The capture contains one TCP conversation with:
- 7 frames
- 332 bytes
- 0.2333-second conversation duration
- 3 client-to-server frames
- 4 server-to-client frames

The initial handshake was observed:
1. Client SYN
2. Server SYN-ACK
3. Client ACK

One initial SYN-only packet was observed. No SYN retransmissions or RST packets were observed. No TCP payload was present.

FIN flags appeared in frames 4 and 6. The teardown activity was irregular and is not characterized as a clean, orderly connection close.

## SYN Flood Detection Concepts
Indicators that may warrant investigation include:
- Unusually high volumes of SYN-only packets.
- Many incomplete TCP handshakes.
- High SYN-to-completed-handshake ratios.
- Repeated SYN retransmissions.
- Unusual source-address distribution.
- Abnormal connection backlog or resource utilization.

These indicators were not demonstrated by this single-connection baseline.

## Security Assessment
The capture establishes a basic localhost TCP handshake baseline. It does not demonstrate a SYN flood, and no attack traffic was generated.

## Limitations
- One localhost connection only.
- Short capture duration.
- Loopback behavior is not representative of a production network.
- No connection-backlog exhaustion or mitigation testing.
- No assessment of distributed sources or real network attack rates.

## Evidence
See [TCP Handshake Baseline](evidence/tcp-handshake-baseline-2026-12-30.txt).

The PCAPNG capture is retained locally and excluded from Git.
