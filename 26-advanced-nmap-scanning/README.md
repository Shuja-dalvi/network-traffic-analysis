# Lab 26 - Advanced Nmap Scanning Techniques

## Overview

This project explores advanced Nmap scanning techniques in a controlled local testing environment. The purpose is to understand how different scan types work, how Nmap identifies services and operating systems, and how timing options and scripts affect network assessment.

**Experiments 1-10 completed.**

## Objectives

- Understand different TCP scanning techniques.
- Compare SYN scans and TCP Connect scans.
- Analyse FIN, NULL, and XMAS scans.
- Understand ACK scanning and firewall filtering.
- Perform service and version detection.
- Perform operating system detection.
- Explore aggressive scanning.
- Compare Nmap timing templates.
- Understand Nmap Scripting Engine (NSE).
- Save scan results and document findings.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Windows 10 Pro (64-bit) |
| Terminal | Windows PowerShell 5.1 |
| Nmap | 7.993 |
| Wireshark | 4.6.10 |
| Npcap | 1.90 |
| Target | 127.0.0.1 (localhost) |
| TCP Test Port | 5050 |
| Additional Ports | 135, 445, 7070 |

## Project Structure

```text
26-advanced-nmap-scanning/
|
|-- captures/
|
|-- screenshots/
|
\-- README.md
```


### Experiment 1 - SYN Scan vs TCP Connect Scan

**Objective:** Compare TCP SYN scanning with TCP Connect scanning.

**Commands:**

```powershell
nmap -sS -Pn -p 5050 127.0.0.1
nmap -sT -Pn -p 5050 127.0.0.1
```

**Observations:**

- Both scans identified port `5050/tcp` as open.
- SYN scan uses a half-open TCP connection technique.
- TCP Connect scan completes the TCP connection using the operating system's connect function.
- Wireshark was used to observe the TCP handshake behaviour.

**Evidence:**

- `captures/01-syn-scan-capture.pcapng`
- `captures/02-tcp-connect-capture.pcapng`
- `screenshots/01-syn-scan-packets.png`
- `screenshots/02-tcp-connect-packets.png`

### Experiment 2 - FIN, NULL and XMAS Scans

**Objective:** Understand TCP scans that use unusual flag combinations.

**Commands:**

```powershell
nmap -sF -Pn -p 5050 127.0.0.1
nmap -sN -Pn -p 5050 127.0.0.1
nmap -sX -Pn -p 5050 127.0.0.1
```

**Observations:**

- FIN scan sends a TCP packet with the FIN flag set.
- NULL scan sends a TCP packet without TCP flags set.
- XMAS scan sets FIN, PSH and URG flags.
- All three scans reported port `5050/tcp` as closed in this Windows localhost test.
- The results demonstrate that responses to unusual TCP probes can depend on the target operating system.

**Evidence:**

- `captures/03-fin-scan-capture.pcapng`
- `captures/04-null-scan-capture.pcapng`
- `captures/05-xmas-scan-capture.pcapng`
- `screenshots/03-fin-scan-packets.png`
- `screenshots/04-null-scan-packets.png`
- `screenshots/05-xmas-scan-packets.png`

### Experiment 3 - TCP ACK Scan

**Objective:** Understand how an ACK scan helps investigate packet filtering.

**Command:**

```powershell
nmap -sA -Pn -p 5050 127.0.0.1
```

**Observation:**

- Nmap reported port `5050/tcp` as unfiltered.
- An ACK scan helps determine whether probes are filtered.
- An unfiltered result means that the ACK probe received a response.
- An ACK scan cannot determine whether a port is open or closed.

**Evidence:**

- `captures/06-ack-scan-capture.pcapng`
- `screenshots/06-ack-scan-packets.png`

### Experiment 4 - Service and Version Detection

**Objective:** Identify services and attempt to determine their versions.

**Commands:**

```powershell
nmap -sV -Pn -p 5050 127.0.0.1
nmap -sV --version-intensity 9 -Pn -p 5050 127.0.0.1
```

**Observations:**

- Nmap identified port `5050/tcp` as open.
- The service was reported as `mmcc?`.
- Nmap could not confirm the exact service version.
- Increasing version intensity causes Nmap to perform more service probes.
- The test listener did not provide a recognisable service banner.

**Evidence:**

- `07-service-version-default.txt`
- `08-service-version-intensity9.txt`
- `screenshots/07-service-version-default.png`
- `screenshots/08-service-version-intensity9.png`

### Experiment 5 - Operating System Detection

**Objective:** Identify the target operating system using Nmap OS detection.

**Command:**

```powershell
nmap -O -Pn 127.0.0.1
```

**Observations:**

- Nmap identified the operating system as Microsoft Windows 11.
- The reported OS details were an estimate covering Windows 11 24H2-25H2.
- The network distance was reported as zero hops.
- OS detection uses TCP/IP stack fingerprinting.
- The detected OS should be treated as an estimate rather than exact proof of the installed build.

**Evidence:**

- `09-os-detection.txt`
- `screenshots/09-os-detection-result.png`

### Experiment 6 - Aggressive Scan

**Objective:** Explore Nmap's aggressive scan option and the information it can collect.

**Command:**

```powershell
nmap -A -Pn -p 135,445,5050,7070 127.0.0.1
```

**Observations:**

- Port `135/tcp` was identified as Microsoft Windows RPC.
- Port `445/tcp` was identified as Microsoft-DS.
- Port `5050/tcp` was identified as `mmcc?`.
- Port `7070/tcp` was identified as `realserver?`.
- Nmap estimated the operating system as Windows 11.
- A TLS certificate on port `7070` showed the common name `AnyDesk Client`.
- SMB 3.1.1 message signing was reported as enabled and required.
- Nmap displayed a warning that OS detection might be unreliable because it could not find at least one open and one closed port.

**Learning:**

The `-A` option enables several advanced detection features, including OS detection, version detection, script scanning and traceroute. Service names marked with a question mark are uncertain identifications. A certificate by itself does not establish that a service is vulnerable.

**Evidence:**

- `10-aggressive-scan.txt`
- `screenshots/10-aggressive-scan-result.png`

### Experiment 7 - Timing and Performance

**Objective:** Compare Nmap timing templates and understand how scan timing affects scanning performance.

**Commands:**

```powershell
nmap -T2 -Pn -p 135,445,5050,7070 127.0.0.1 -oN .\11-timing-T2.txt

nmap -T3 -Pn -p 135,445,5050,7070 127.0.0.1 -oN .\12-timing-T3.txt

nmap -T4 -Pn -p 135,445,5050,7070 127.0.0.1 -oN .\13-timing-T4.txt
```

**Timing Templates:**

| Template | Name | Description |
|---|---|---|
| -T0 | Paranoid | Very slow scanning |
| -T1 | Sneaky | Slow scanning |
| -T2 | Polite | Reduced network impact |
| -T3 | Normal | Default timing |
| -T4 | Aggressive | Faster scanning |
| -T5 | Insane | Very fast scanning |

**Results:**

| Scan | Timing Template | Observed Duration |
|---|---|---|
| First scan | T2 - Polite | 3.33 seconds |
| Second scan | T3 - Normal | 1.83 seconds |
| Third scan | T4 - Aggressive | 1.89 seconds |

**Observations:**

- All three scans identified ports `135`, `445`, `5050` and `7070` as open.
- T2 took the longest time in this test.
- T3 completed in 1.83 seconds.
- T4 completed in 1.89 seconds.
- T4 was slightly slower than T3 in this particular localhost test.
- Scan duration can vary because of timing, system activity and network conditions.

**Learning:**

Nmap timing templates control how quickly Nmap sends probes and waits for responses. More aggressive timing does not guarantee faster results in every situation. The appropriate timing option depends on the target environment and scanning requirements.

**Evidence:**

- `11-timing-T2.txt`
- `12-timing-T3.txt`
- `13-timing-T4.txt`
- `screenshots/11-timing-T2.png`
- `screenshots/12-timing-T3.png`
- `screenshots/13-timing-T4.png`


8. NSE Script Scanning
9. Scan Output and Reporting
10. Combined Network Assessment


## Experiment 8 - NSE Script Scanning

### Objective
Use selected Nmap Scripting Engine (NSE) scripts to gather additional information about services running on the local system.

All tests were performed against `127.0.0.1` in a controlled local environment.

### Test 1 - SMB Security Detection

**Command:**
```powershell
nmap --script smb-security-mode,smb2-security-mode -Pn -p 445 127.0.0.1 -oN .\14-smb-security-scan.txt
```

**Results:**
- Port: 445/tcp
- State: Open
- Service: microsoft-ds
- SMB dialect detected: 3.1.1
- Message signing: Enabled and required

**Analysis:**

The `smb2-security-mode` NSE script identified the SMB 3.1.1 security configuration. Message signing was both enabled and required, helping protect SMB communications against tampering.

**Evidence:**
- `14-smb-security-scan.txt`
- `screenshots/14-smb-security-scan.png`

### Test 2 - TLS Certificate Detection

**Command:**
```powershell
nmap -sV --script ssl-cert -Pn -p 7070 127.0.0.1 -oN .\15-ssl-cert-scan.txt
```

**Results:**
- Port: 7070/tcp
- State: Open
- Service identification: realserver? (uncertain)
- Certificate common name: AnyDesk Client
- Certificate issuer: AnyDesk Client
- Public key: RSA 2048-bit
- Signature algorithm: SHA-256 with RSA
- Valid from: 20 May 2026
- Valid until: 7 May 2076

**Analysis:**

The `ssl-cert` NSE script successfully retrieved the TLS certificate details from port 7070.

The certificate subject and issuer were identical, indicating a self-issued certificate. Certificate information alone does not establish whether a service is vulnerable.

**Evidence:**
- `15-ssl-cert-scan.txt`
- `screenshots/15-ssl-cert-scan.png`

### Test 3 - Banner Detection

**Command:**
```powershell
nmap -sV --script banner -Pn -p 5050 127.0.0.1 -oN .\16-banner-scan.txt
```

**Results:**
- Port: 5050/tcp
- State: Open
- Service identification: mmcc? (uncertain)
- Readable service banner: Not returned
- Scan duration: 29.17 seconds

**Analysis:**

The banner NSE script did not retrieve a readable service banner from the test listener.

Nmap still identified the port as open, but the uncertain service label does not confirm the actual application or protocol running on the port.

**Evidence:**
- `16-banner-scan.txt`
- `screenshots/16-banner-scan.png`

### Experiment 8 - Key Learnings

- NSE scripts extend Nmap's capabilities beyond basic port scanning.
- SMB security scripts can identify SMB message-signing configurations.
- The `ssl-cert` script retrieves TLS certificate information.
- The `banner` script attempts to retrieve service banners.
- An open port does not necessarily reveal a readable banner.
- NSE results must be interpreted carefully; service guesses and certificate details do not independently prove vulnerabilities.

**Experiment Status:** Completed.



## Experiment 9 – Network Interface Binding and Port Exposure

### Objective

To understand how binding a TCP service to different network interfaces affects port accessibility and network exposure.

### Test 1 – Localhost-Only Binding

A TCP listener was configured on 127.0.0.1 using port 5051.

**Nmap command:**
```powershell
nmap -sT -Pn -p 5051 127.0.0.1
```

**Result:** Port 5051/tcp was open.

### Test 2 – Wi-Fi Interface Scan

The same localhost-only listener was scanned using the laptop's Wi-Fi IP.

**Nmap command:**
```powershell
nmap -sT -Pn -p 5051 10.59.66.201
```

**Result:** Port 5051/tcp was closed.

### Test 3 – All-Interface Binding

The listener was restarted using 0.0.0.0, allowing it to listen on all local IPv4 interfaces.

### Test 4 – Wi-Fi Scan with All-Interface Binding

**Nmap command:**
```powershell
nmap -sT -Pn -p 5051 10.59.66.201
```

**Result:** Port 5051/tcp was open.

### Comparison

| Configuration | Target | Result |
|---|---|---|
| 127.0.0.1 | 127.0.0.1 | Open |
| 127.0.0.1 | 10.59.66.201 | Closed |
| 0.0.0.0 | 10.59.66.201 | Open |

### Key Learnings

- Localhost binding restricts a service to loopback connections.
- Binding to 0.0.0.0 exposes the listening socket on all local IPv4 interfaces.
- Unnecessary network exposure can increase the attack surface.
- Firewall rules and network isolation also influence remote accessibility.

### Evidence

- 17-firewall-baseline.txt
- 18-firewall-wifi-scan.txt
- 19-firewall-all-interfaces.txt
- screenshots/17-firewall-baseline.png
- screenshots/18-firewall-wifi-scan.png
- screenshots/19-firewall-all-interfaces.png

**Experiment Status: Completed.**

## Experiment 10 – Combined Network Assessment

### Objective

To perform a combined Nmap assessment against the local Windows machine using TCP connect scanning, service/version detection, OS detection and port-state reasoning.

### Lab Environment

- Operating System: Windows 10 Pro
- Scanning Tool: Nmap 7.993
- Target: 127.0.0.1 (localhost)
- Scan Type: TCP Connect Scan
- Scope: 11 selected TCP ports

```powershell
nmap -sT -sV -O -Pn --reason -p 135,139,445,902,912,2179,3389,5040,7070,7680,16992 127.0.0.1
```
### Findings

The scan identified 10 open TCP ports and 1 closed TCP port.

| Port | State | Service |
|---|---|---|
| 135/tcp | Open | Microsoft Windows RPC |
| 139/tcp | Closed | NetBIOS Session Service |
| 445/tcp | Open | Microsoft-DS (tentative) |
| 902/tcp | Open | VMware Authentication Daemon 1.10 |
| 912/tcp | Open | VMware Authentication Daemon 1.0 |
| 2179/tcp | Open | vmrdp (tentative) |
| 3389/tcp | Open | Microsoft Terminal Services |
| 5040/tcp | Open | Unknown |
| 7070/tcp | Open | realserver (tentative) |
| 7680/tcp | Open | pando-pub (tentative) |
| 16992/tcp | Open | amt-soap-http (tentative) |

### Analysis

- Nmap identified 10 open ports and 1 closed port.
- Ports 902 and 912 were identified as VMware Authentication Daemon services.
- Port 3389 was identified as Microsoft Terminal Services.
- Some service identifications were uncertain and require further validation.
- Nmap identified Windows through service information but did not produce an exact OS fingerprint match.
- The `--reason` option provided the reason for each port state.

### Key Learnings

- Combining Nmap options provides a broader view of the target's exposed services.
- TCP Connect scanning establishes a full TCP connection.
- Service detection attempts to identify applications and versions.
- OS detection uses TCP/IP fingerprinting.
- Open ports do not automatically indicate vulnerabilities.
- Services should be reviewed and protected according to their intended use.

### Limitations

- The scan targeted localhost only.
- Only 11 selected TCP ports were examined.
- No vulnerability exploitation was performed.
- Some service identifications were tentative.
- Nmap did not determine an exact operating system fingerprint.

### Evidence

- `20-combined-network-assessment.txt`
- `screenshots/20-combined-network-assessment.png`

**Experiment Status:** Completed.

## Tools Used

- Nmap 7.993
- Wireshark 4.6.10
- Npcap 1.90
- Windows PowerShell 5.1

## Ethical Considerations

- Scanning was performed against the local machine (127.0.0.1).
- The assessment was conducted in a controlled learning environment.
- No external systems were scanned without authorization.
- No exploitation, disruption, or unauthorized access was attempted.

## Project Status

**Experiments 1-10 completed.**

## Author

Cybersecurity Learning and Practical Network Scanning Project
