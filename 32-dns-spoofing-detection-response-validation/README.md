# Lab 32: DNS Spoofing Detection and DNS Response Validation

## Objective

Analyze DNS traffic to identify potential DNS spoofing indicators and validate DNS responses using transaction IDs, query names, query types, response sources, response codes, and response timing.

## Lab Environment

- Operating System: Windows 10 Pro
- Packet Analyzer: Wireshark / TShark
- Network Interface: Wi-Fi 2 (Intel Wi-Fi 6 AX200)
- Local IPv4 Address: `10.232.9.201/24`
- Configured IPv4 DNS Resolver: `10.232.9.205`
- Configured IPv6 DNS Resolver: `2401:4900:4e23:d3a8::61`
- Capture Interface: TShark interface index 5
- Capture Duration: 90 seconds
- Capture Type: Passive DNS traffic monitoring

## Lab Structure

- `captures/` - DNS packet capture (PCAPNG)
- `evidence/` - DNS statistics and validation outputs
- `README.md` - Lab documentation
- `ANALYSIS-REPORT.md` - Detailed findings and conclusions

## Methodology

1. Identified the active Wi-Fi network interface and configured DNS resolvers.
2. Captured DNS traffic passively using TShark with UDP and TCP port 53 capture filters.
3. Cleared the Windows DNS client cache before performing test queries.
4. Queried `example.com`, `cloudflare.com`, and `wikipedia.org` for A records, and `example.com` for an AAAA record.
5. Examined DNS query and response packets, including transaction IDs, query names, query types, response sources, and destination addresses.
6. Checked DNS response codes, response timing, and unsolicited responses.
7. Generated DNS protocol statistics and saved the results as evidence.

## Key Findings

- The capture contained 24 DNS packets: 12 queries and 12 responses.
- All 12 observed responses had corresponding queries with matching transaction IDs, query names, and query types.
- The observed DNS responses reported NOERROR.
- No unsolicited DNS responses were identified.
- No DNS retransmissions were reported in the protocol statistics.
- The observed response sources matched the configured IPv4 and IPv6 DNS resolvers.
- DNS response times ranged from approximately 27.79 ms to 222.01 ms, with an average of 138.53 ms.
- The four manually initiated DNS test queries resolved successfully.

## Security Assessment

No clear DNS spoofing indicators were identified in the captured traffic. Query-response matching, expected resolver sources, successful responses, and the absence of unsolicited responses support the consistency of the observed DNS exchanges.

This assessment applies only to the captured traffic and test conditions. It does not prove that DNS spoofing is impossible or that all returned DNS records were cryptographically authenticated.

## Limitations

- The exercise used passive monitoring and did not generate DNS spoofing traffic.
- The capture covered a limited time window and a single network connection.
- Background DNS traffic from applications was also present.
- DNSSEC validation was not independently performed.
- The lab did not assess DNS security across the entire network or other devices.

## Evidence Files

- `evidence/dns-protocol-statistics.txt`
- `evidence/dns-response-validation.txt`
- `evidence/dns-response-timing.txt`
- `captures/dns-traffic-capture.pcapng`

## Conclusion

The captured DNS exchanges were consistent with expected query-response behavior. No unsolicited responses, retransmissions, or clear spoofing indicators were identified during this limited observation. Further testing with controlled DNS security scenarios and independent DNSSEC validation would be required for a broader assessment.
