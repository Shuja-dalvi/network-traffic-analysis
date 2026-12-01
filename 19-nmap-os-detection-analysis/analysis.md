\# Nmap OS Detection Analysis



\## 1. Objective



To understand how Nmap identifies operating systems using TCP/IP stack fingerprinting and to analyze the network packets generated during OS detection.



\## 2. Tools Used



\- Windows 11

\- Windows PowerShell 5.1

\- Nmap 7.993

\- Wireshark 4.6.10

\- Npcap 1.90



\## 3. Lab Environment



\- Target IP address: 10.59.66.201

\- Target device: Local Windows laptop

\- Network adapter: Wi-Fi 2

\- Capture interface: Npcap loopback interface

\- Operating system build: 26200.9974



\## 4. Nmap OS Detection



Command:



```powershell

nmap -O 10.59.66.201

```



\### Results



Nmap successfully identified the target as:



\- Device type: General purpose

\- Running OS: Microsoft Windows 11

\- OS CPE: cpe:/o:microsoft:windows\_11

\- OS details: Microsoft Windows 11 24H2 - 25H2

\- Network distance: 0 hops



Nmap also identified several open TCP ports:



\- 135 – MSRPC

\- 139 – NetBIOS-SSN

\- 445 – Microsoft-DS

\- 902

\- 912

\- 2179

\- 3389 – MS-WBT-Server

\- 7070

\- 16992



The scan reported 991 closed TCP ports.



\## 5. OS Detection with Aggressive Guessing



Command:



```powershell

nmap -O --osscan-guess 10.59.66.201

```



\### Results



The second scan also identified the target as Microsoft Windows 11, with estimated OS details of Windows 11 24H2 - 25H2.



The results were consistent with the first scan. Enabling `--osscan-guess` did not change the displayed OS identification in this test.



\## 6. Windows Version Verification



The following PowerShell command was used:



```powershell

Get-ItemProperty "HKLM:\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion" |

Select-Object ProductName,DisplayVersion,CurrentBuild,UBR

```



Observed results:



| Property | Value |

|---|---|

| ProductName | Windows 10 Pro |

| DisplayVersion | 25H2 |

| CurrentBuild | 26200 |

| UBR | 9974 |



\### Comparison



Nmap identified the system as Windows 11, while the registry ProductName field displayed Windows 10 Pro.



This demonstrates a difference between the Nmap OS fingerprint estimate and the registry product-name string. The result is documented as an observation rather than treating either value alone as definitive proof of the exact marketed OS edition.



\## 7. Wireshark Packet Analysis



Wireshark was used to capture TCP traffic associated with the OS detection scan.



Display filter:



```text

ip.addr == 10.59.66.201 \&\& tcp \&\& (tcp.flags.syn == 1 || tcp.flags.reset == 1)

```



The capture showed:



\- TCP SYN probes sent to different destination ports.

\- RST, ACK responses from closed ports.

\- SYN, ACK responses from open ports.

\- TCP connection probing involving ports such as 3389 and 445.



The capture interface was identified as the Npcap loopback interface, even though the target address was the laptop's Wi-Fi IPv4 address. The capture therefore represents locally handled traffic.



\## 8. TCP Fingerprinting Details



Packet 422 was examined in Wireshark. It was a SYN, ACK response from TCP port 3389.



Observed TCP details:



| Field | Observed value |

|---|---|

| Source port | 3389 |

| Destination port | 43094 |

| TCP flags | SYN, ACK |

| TCP window size | 64000 |

| Maximum Segment Size (MSS) | 65495 bytes |

| TCP options length | 4 bytes |

| SACK Permitted | Not present |



These fields provide examples of TCP characteristics that can be examined during network fingerprinting.



\## 9. Key Findings



1\. Nmap successfully identified the target as Microsoft Windows 11.

2\. The standard OS detection scan and aggressive guessing scan produced the same displayed OS identification.

3\. TCP SYN probes and RST, ACK responses were visible in Wireshark.

4\. Open ports returned SYN, ACK responses during the observed probing.

5\. TCP window size and MSS values were visible in packet details.

6\. The registry ProductName value differed from Nmap's OS identification.

7\. Wireshark provided packet-level evidence of TCP probing and responses.



\## 10. Conclusion



This lab demonstrated Nmap operating system detection using TCP/IP fingerprinting.



The practical exercise included standard OS detection, aggressive OS guessing, Windows version verification, and Wireshark packet analysis.



It provided experience understanding how TCP responses and packet characteristics can help identify an operating system and how OS fingerprinting results should be interpreted carefully.





