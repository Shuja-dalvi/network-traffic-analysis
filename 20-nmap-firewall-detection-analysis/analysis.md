# Nmap Firewall Detection and Analysis

## 1. Objective

To analyze TCP port states using Nmap and understand how firewalls or packet-filtering mechanisms can affect port scanning results. This lab also uses Wireshark to inspect TCP SYN packets and investigate ports that do not respond to scan probes.

## 2. Tools and Environment

- Nmap 7.993
- Wireshark 4.6.10
- Windows 11
- Windows PowerShell 5.1
- Npcap Loopback Adapter
- Target: Local Windows machine (10.59.66.201)
- Scan type: TCP SYN scan (`-sS`)

## 3. Initial TCP SYN Scan

A TCP SYN scan was performed against the local Windows machine to identify the states of TCP ports from 1 to 1000.

**Command used:**

```bash
nmap -sS -Pn -p 1-1000 10.59.66.201
```

**Scan results:**

| Port | State | Service |
|---|---|---|
| 135/tcp | Open | msrpc |
| 137/tcp | Filtered | netbios-ns |
| 139/tcp | Open | netbios-ssn |
| 445/tcp | Open | microsoft-ds |
| 623/tcp | Open | oob-ws-http |
| 902/tcp | Open | iss-realsecure |
| 912/tcp | Open | apex-mesh |

The scan reported 6 open ports, 1 filtered port, and 993 closed ports among the 1,000 scanned ports.

**Observation:**

Port 137 was reported as filtered because Nmap did not receive a response to its probe. The other identified ports were reported as open.

## 4. Filtered Port Investigation

A targeted TCP SYN scan was performed against TCP port 137 to investigate why Nmap classified it as filtered.

**Command used:**

```bash
nmap -sS -Pn -p 137 --reason 10.59.66.201
```

**Result:**

```text
137/tcp filtered netbios-ns no-response
```

**Observation:**

Nmap reported port 137 as filtered because no response was received. This behavior is consistent with silent packet filtering or dropping, but it does not independently prove that Windows Firewall caused the result.

## 5. Wireshark TCP SYN Packet Analysis

Wireshark was used to inspect TCP traffic generated during the port 137 investigation.

**Capture details:**

- Capture interface: Npcap Loopback Adapter
- Display filter: `tcp.port == 137`
- Protocol analyzed: TCP
- Packet flag examined: SYN

**Observations:**

- Multiple TCP SYN packets were observed.
- No corresponding SYN-ACK or RST response was observed in the captured packets.
- The repeated SYN packets were consistent with Nmap retransmitting probes after receiving no response.

**Finding:**

The packet capture supports the observation that the port 137 probes received no visible response during this test. However, the capture alone does not identify the exact filtering mechanism.

## 6. Localhost Port Investigation

A separate TCP SYN scan was performed against the localhost address to investigate the filtered port behavior.

**Command used:**

```bash
nmap -sS -Pn -p 137 --reason 127.0.0.1
```

**Result:**

```text
137/tcp filtered netbios-ns no-response
```

**Observations:**

- Port 137 was also reported as filtered on localhost.
- Nmap did not receive a response to its SYN probe.
- The same no-response behavior occurred during the localhost test.
- This result does not establish which filtering mechanism caused the behavior.

## 7. Findings and Analysis

The practical exercise demonstrated different TCP port states reported by Nmap.

**Key findings:**

1. Nmap identified 6 open TCP ports, 1 filtered TCP port, and 993 closed TCP ports during the initial scan.
2. TCP port 137 was reported as filtered on both the target network address and localhost.
3. Wireshark captured multiple TCP SYN probes without visible SYN-ACK or RST responses.
4. The observed no-response behavior is consistent with packet filtering or silent packet dropping.
5. The exact mechanism responsible for the filtered result could not be independently confirmed.

**Understanding TCP port states:**

- **Open:** A service is listening and responds to connection attempts.
- **Closed:** The target responds to indicate that no service is listening on the port.
- **Filtered:** Nmap cannot determine whether the port is open or closed because probes receive no response or an error prevents a reliable determination.

## 8. Conclusion

This practical exercise demonstrated how Nmap TCP SYN scanning can identify open, closed, and filtered ports. Wireshark provided packet-level visibility into TCP SYN probes and helped investigate the behavior of a filtered port.

The investigation of TCP port 137 showed how a lack of response can lead Nmap to classify a port as filtered. The packet capture supported this observation, although it did not conclusively identify the specific firewall or filtering mechanism.

Overall, this lab improved practical understanding of Nmap scanning, TCP communication, Wireshark packet analysis, and firewall-related network behavior.

## 9. Screenshots and Evidence

The following screenshots document the practical work:

1. `01-initial-nmap-scan.png` – Initial Nmap TCP SYN scan results.
2. `02-filtered-port-137.png` – Targeted scan showing port 137 as filtered.
3. `03-loopback-syn-packets.png` – Wireshark capture showing TCP SYN probes.
4. `04-localhost-filtered-result.png` – Localhost scan showing port 137 as filtered.
5. `05-tcp-port-scan-results.png` – Additional TCP port scan results.

All screenshots are stored in the `screenshots` directory of this lab.