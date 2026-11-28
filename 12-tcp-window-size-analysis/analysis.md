\# TCP Window Size Analysis



\## 1. Objective



To analyze TCP Window Size using Wireshark and understand how TCP flow control manages the amount of data a receiver can accept.



\## 2. Tools Used



\- Wireshark

\- Windows PowerShell

\- TCP protocol



\## 3. Traffic Generation



The following command was used to generate TCP traffic:



```powershell

curl.exe https://example.com

```



The network traffic was captured using Wireshark on the active network interface.



\## 4. Wireshark Display Filter



The following display filter was used to identify TCP packets:



```wireshark

tcp

```



\## 5. Observations



Two TCP packets were inspected in Wireshark.



| Parameter | Packet 1 | Packet 2 |

|---|---:|---:|

| Window Size Value | 255 | 253 |

| Calculated Window Size | 255 bytes | 253 bytes |

| Window Size Scaling Factor | -1 | Not recorded |



\## 6. Analysis



TCP Window Size is used for flow control. It indicates how much data the receiver is advertising that it can accept.



The following observations were made:



\- The first packet advertised a window size of 255 bytes.

\- The second packet advertised a window size of 253 bytes.

\- The calculated window size changed between the two observed packets.

\- Wireshark displayed a Window Size Scaling Factor of -1 for the first inspected packet.



The advertised window can change as the receiver's available buffer space changes. Window scaling can also affect the effective window size when negotiated during the TCP connection setup.



\## 7. Conclusion



Wireshark was used to inspect TCP Window Size and understand its role in TCP Flow Control.



This practical exercise demonstrated how TCP packets advertise receive window values and how these values can vary between packets.

