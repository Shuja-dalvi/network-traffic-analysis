\# TCP Connection Termination Analysis



\## 1. Objective



To analyze how a TCP connection is terminated using Wireshark and understand the role of FIN and ACK flags during connection closure.



\## 2. Tools Used



\- Wireshark

\- Windows PowerShell

\- TCP protocol



\## 3. Traffic Generation



The following command was used to generate TCP traffic:



```powershell

curl.exe https://example.com

```



The traffic was captured using Wireshark on the active network interface.



\## 4. Wireshark Display Filter



The following display filter was used to identify TCP FIN packets:



```wireshark

tcp.flags.fin == 1

```



The following filter was used to inspect the complete TCP conversation:



```wireshark

tcp.stream eq 10

```



\## 5. Observed Packet Sequence



The following packet sequence was observed in TCP stream 10:



1\. ACK

2\. FIN, ACK

3\. FIN, ACK

4\. ACK



The FIN flag indicates that a device is initiating the closure of its sending direction. The ACK flag acknowledges received TCP data or control information.



\## 6. Analysis



The captured packets demonstrate the TCP connection termination process.



\- \*\*ACK:\*\* Acknowledges received TCP information.

\- \*\*FIN:\*\* Indicates that a device wants to close its sending direction.

\- \*\*FIN, ACK:\*\* Combines the FIN and ACK flags in one TCP segment.



Both endpoints participate in closing the TCP connection. The observed FIN and ACK packets provide evidence of this termination process.



\## 7. Conclusion



Wireshark was used to inspect TCP connection termination and identify FIN and ACK flags.



This exercise helped develop practical knowledge of TCP connection closure and packet-level network analysis.

