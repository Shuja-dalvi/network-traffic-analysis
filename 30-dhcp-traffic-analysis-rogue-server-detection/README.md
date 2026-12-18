\# Lab 30 – DHCP Traffic Analysis and Rogue DHCP Server Investigation



\## Objective

Analyze DHCP traffic in an authorized isolated lab environment to understand the DHCP DORA process, address allocation, DHCP server identification, lease configuration, and potential indicators of unauthorized DHCP servers.



\## Tools and Environment

\- Kali Linux

\- dnsmasq 2.92

\- BusyBox udhcpc 1.37.0

\- Wireshark 4.6.10

\- TShark 4.6.10

\- Windows PowerShell

\- DHCP network namespaces



\## Lab Configuration

\- DHCP server interface: `dhcp-server0`

\- DHCP client interface: `dhcp-client0`

\- DHCP address pool: `192.0.2.100–192.0.2.150`

\- DHCP server identifier: `192.0.2.1`

\- Subnet mask: `255.255.255.0`

\- Lease duration: 3600 seconds (1 hour)



\## DHCP DORA Analysis

The packet capture contained six DHCP packets representing the following exchanges:



\- DHCP Discover

\- DHCP Offer

\- Repeated DHCP Discover and Offer

\- DHCP Request

\- DHCP ACK



The client successfully obtained the address `192.0.2.149`.



\## DHCP Lease Details

\- Assigned client IP: `192.0.2.149`

\- DHCP server IP: `192.0.2.1`

\- Client MAC address: `a2:b0:cb:3f:fe:9f`

\- DHCP server MAC address: `ba:9e:4b:56:96:a4`

\- Subnet mask: `255.255.255.0`

\- Broadcast address: `192.0.2.255`

\- Lease duration: 1 hour

\- T1 renewal timer: 30 minutes

\- T2 rebinding timer: 52 minutes 30 seconds



\## Key Findings

1\. The DHCP client successfully completed the DORA process.

2\. The DHCP server assigned the client address `192.0.2.149`.

3\. The DHCP server identifier was `192.0.2.1`.

4\. The packet capture contained two Discover messages and two corresponding Offer messages, followed by one Request and one ACK.

5\. Both observed DHCP Offers originated from the same server MAC address.

6\. The dnsmasq server log and lease file agreed with the packet capture.

7\. No competing DHCP server was observed in this isolated lab capture.



\## Security Observations

\- Unauthorized DHCP servers can potentially distribute incorrect network configuration to clients.

\- Multiple DHCP Offers from different server identifiers or MAC addresses can indicate competing DHCP servers and require investigation.

\- DHCP server identity and offered network parameters should be verified during network security monitoring.

\- DHCP snooping and trusted switch ports can help prevent unauthorized DHCP server responses.

\- The repeated Discover and Offer messages in this capture do not independently indicate rogue DHCP activity.



\## Evidence

Screenshots are stored in the `screenshots` directory:



1\. `01-dhcp-dora-overview.png`

2\. `02-dhcp-lab-evidence-183630.png`

3\. `03-dhcp-lab-evidence-185150.png`



DHCP server logs and lease information are stored in:



`evidence/kali/`



\## Capture File

The original PCAPNG file is stored locally in:



`evidence/kali/dhcp-dora-capture.pcapng`



The repository `.gitignore` excludes `.pcapng` files to reduce accidental exposure of raw network traffic.



\## Scope and Limitations

This was a controlled educational exercise using isolated DHCP network namespaces. The capture demonstrated DHCP address allocation and server identification. It did not demonstrate or confirm an actual rogue DHCP server.



The results apply only to the observed lab environment and do not represent a comprehensive assessment of a production DHCP infrastructure.



\## Skills Practiced

\- DHCP protocol analysis

\- DHCP DORA process investigation

\- Wireshark packet inspection

\- TShark command-line filtering

\- DHCP server configuration analysis

\- DHCP lease investigation

\- MAC and IP address identification

\- Network namespace lab setup

\- Rogue DHCP detection concepts

\- Security evidence collection and documentation

