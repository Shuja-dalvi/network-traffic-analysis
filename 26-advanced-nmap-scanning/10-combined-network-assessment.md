# Experiment 10 - Combined Network Assessment

## 1. Objective

To perform a combined Nmap assessment against the local Windows machine using TCP connect scanning, service/version detection, OS detection and port-state reasoning.

## 2. Lab Environment

- Operating System: Windows 10 Pro (64-bit)
- Scanning Tool: Nmap 7.993
- Target: 127.0.0.1 (localhost)
- Scan Type: TCP Connect Scan
- Scope: 11 selected TCP ports
- Network Distance: 0 hops

## 3. Nmap Command

```powershell
nmap -sT -sV -O -Pn --reason -p 135,139,445,902,912,2179,3389,5040,7070,7680,16992 127.0.0.1
```

## 4. Scan Findings

The scan identified 10 open TCP ports and 1 closed TCP port.

| Port | State | Service / Identification |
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

## 5. Service and Port Analysis

- Port 135: Associated with Microsoft Windows RPC.
- Port 139: NetBIOS Session Service was closed.
- Port 445: Associated with Microsoft-DS; identification was tentative.
- Ports 902 and 912: Identified as VMware Authentication Daemon services.
- Port 2179: Possible virtual machine remote desktop service.
- Port 3389: Identified as Microsoft Terminal Services.
- Ports 5040, 7070, 7680 and 16992: Service identification requires further validation.

An open port indicates that a service accepted the TCP connection during the scan. It does not independently establish a vulnerability.

## 6. OS Detection Analysis

- Service information indicated Windows.
- No exact operating system fingerprint match was obtained.
- Nmap generated a TCP/IP fingerprint.
- Network distance was reported as zero hops because the target was localhost.

The OS identification is therefore inconclusive.

## 7. Key Learnings

- Combining Nmap options provides a broader service assessment.
- TCP connect scanning establishes a full TCP connection.
- Service detection identifies possible applications and versions.
- OS detection uses TCP/IP fingerprinting.
- Open ports should be reviewed according to their intended purpose.

## 8. Limitations

- The assessment targeted localhost only.
- Only 11 selected TCP ports were examined.
- Some service identifications were tentative.
- No exact OS fingerprint match was obtained.
- No vulnerability exploitation was performed.

## 9. Evidence

- `20-combined-network-assessment.txt` â€“ Original Nmap scan output.
- `screenshots/20-combined-network-assessment.png` â€“ Scan screenshot.

## 10. Conclusion

This experiment demonstrated how multiple Nmap options can be combined to assess selected TCP ports, identify services and examine operating system fingerprint information.

The scan identified 10 open ports and 1 closed port among the 11 selected TCP ports. It also demonstrated the limitations of automated service identification and OS fingerprinting.

**Experiment Status: Completed.**

**Scope:** Results apply only to the local machine and selected ports examined during this assessment.
