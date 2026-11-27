# DNS Packet Analysis Using Wireshark

## 1. Objective

To capture and analyse DNS queries and responses using Wireshark without connecting to a VPN.

## 2. Lab Environment

- Operating System: Windows 11
- Network Interface: Wi-Fi 2
- Tool: Wireshark
- Display Filter: dns
- Test Domain: example.com
- VPN: Disconnected

## 3. Commands Used

Clear DNS cache:

```cmd
ipconfig /flushdns
```

Generate DNS traffic:

```cmd
nslookup example.com
```

## 4. Observed Protocols

- DNS
- UDP
- IPv4

## 5. DNS Packet Analysis

Selected Packet: 239

| Field | Observed Value |
|---|---|
| Source IP | [Private IP redacted] |
| Destination IP | [Private IP redacted] |
| Source Port | 50826 |
| Destination Port | 53 |
| Protocol | DNS |
| Query Type | A |
| Domain | example.com |
| Packet Length | 71 bytes |
| Transaction ID | 0x0002 |

## 6. Observations

- DNS queries and responses were successfully captured.
- A and AAAA DNS queries were observed.
- DNS uses port 53 in the inspected packet.
- The capture included requests for example.com.

## 7. Conclusion

Successfully captured and analysed DNS traffic using Wireshark over Wi-Fi without connecting to a VPN.

Identified DNS queries, responses, source and destination addresses, and DNS query types.

## 8. Evidence

Screenshots are stored in the `Screenshots/` folder:

- `01-dns-filter-packet-list.png`
- `02-dns-query-packet-239.png`
- `03-dns-response-packet-240.png`
## 9. Privacy Note

Review screenshots and packet captures for personal browsing information, internal IP addresses, and other sensitive data before publishing them publicly on GitHub.