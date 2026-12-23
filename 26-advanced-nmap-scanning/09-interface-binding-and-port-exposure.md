# Experiment 9 – Network Interface Binding and Port Exposure

## Objective

To understand how binding a TCP service to different network interfaces affects port accessibility and network exposure, using Nmap.

## Lab Environment

- Operating System: Windows 10 Pro (64-bit)
- Scanning Tool: Nmap 7.993
- Shell: Windows PowerShell 5.1
- Protocol: TCP
- Test Port: 5051
- Localhost IP: 127.0.0.1
- Laptop Wi-Fi IP: 10.59.66.201

## Test 1 – Localhost-Only Listener

A TCP listener was configured to listen only on the loopback interface.

**PowerShell command:**

```powershell
$listener9 = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Loopback, 5051)
$listener9.Start()
```

**Nmap command:**

```powershell
nmap -sT -Pn -p 5051 127.0.0.1
```

**Result:**

- Target: 127.0.0.1
- Port: 5051/tcp
- State: Open

## Test 2 – Scan Through Wi-Fi Interface

The same localhost-only listener was tested using the laptop's Wi-Fi IP address.

**Nmap command:**

```powershell
nmap -sT -Pn -p 5051 10.59.66.201
```

**Result:**

- Target: 10.59.66.201
- Port: 5051/tcp
- State: Closed

**Analysis:**

The listener was bound exclusively to 127.0.0.1. Therefore, it did not accept connections through the laptop's Wi-Fi interface.

## Test 3 – Listener Bound to All IPv4 Interfaces

The localhost-only listener was stopped and replaced with a listener bound to all IPv4 interfaces.

**PowerShell commands:**

```powershell
$listener9.Stop()

$listener9 = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Any, 5051)
$listener9.Start()
```

**Verification command:**

```powershell
Get-NetTCPConnection -LocalPort 5051 -State Listen
```

The listener was verified as 0.0.0.0:5051.

## Test 4 – Scan Through Wi-Fi Interface with All-Interface Binding

**Nmap command:**

```powershell
nmap -sT -Pn -p 5051 10.59.66.201
```

**Result:**

- Target: 10.59.66.201
- Port: 5051/tcp
- State: Open

## Comparison of Results

| Listener Configuration | Scan Target | Result |
|---|---|---|
| 127.0.0.1 | 127.0.0.1 | Open |
| 127.0.0.1 | 10.59.66.201 | Closed |
| 0.0.0.0 | 10.59.66.201 | Open |

## Security Analysis

The experiment demonstrated that the network interface selected by an application affects its network exposure.

- Binding to 127.0.0.1 restricts the service to local loopback connections.
- Binding to 0.0.0.0 allows the service to listen on all local IPv4 interfaces.
- Services listening on unnecessary network interfaces can increase the attack surface.
- Nmap can help identify accessible TCP ports and verify listening configurations.

An open port on the laptop's own Wi-Fi IP does not independently establish that another device can reach it. Remote accessibility also depends on Windows Firewall rules, network routing and hotspot client isolation.

## Ethical Considerations

All scans were performed against the author's own laptop and locally configured test service.

No third-party systems or networks were targeted.

## Conclusion

This experiment demonstrated the practical difference between localhost-only and all-interface TCP binding.

Restricting services to the interfaces they actually require is an important network security practice that helps reduce unnecessary exposure.

## Evidence

- 17-firewall-baseline.txt
- 18-firewall-wifi-scan.txt
- 19-firewall-all-interfaces.txt
- screenshots/17-firewall-baseline.png
- screenshots/18-firewall-wifi-scan.png
- screenshots/19-firewall-all-interfaces.png

**Experiment Status: Completed**
