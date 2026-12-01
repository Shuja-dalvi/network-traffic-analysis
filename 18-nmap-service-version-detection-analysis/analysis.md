Nmap Service and Version Detection Analysis



1\. Objective



To understand how Nmap identifies services and attempts to detect service versions running on open TCP ports.



2\. Tools Used



Windows 11



Windows PowerShell 5.1



Nmap 7.993



Wireshark 4.6.10



Npcap



3\. Lab Environment



Target IP: 127.0.0.1



Target TCP port: 5012



Test service: Custom PowerShell HTTP server



HTTP response banner: Lab18-TestServer/1.0



4\. Test Server



A custom HTTP test server was created using PowerShell and .NET TCP listener functionality.



The server listened on 127.0.0.1:5012 and returned an HTTP 200 OK response containing these headers:



Server: Lab18-TestServer/1.0



Content-Type: text/plain



Content-Length: 37



Connection: close



The server response was verified using Invoke-WebRequest, which returned HTTP status code 200.



5\. Nmap Service Detection



Command:



nmap -sV -p 5012 127.0.0.1



Result:



Nmap identified port 5012 as open but did not identify the custom service using its standard service detection probes.



The output showed:



5012/tcp open nsp?



Nmap also reported that one service remained unrecognized despite returning data.



6\. Intensive Version Detection



Command:



nmap -sV --version-all -p 5012 127.0.0.1



Result:



The intensive version detection scan also failed to identify the custom service through Nmap's built-in service fingerprints. The HTTP response was still received by Nmap.



7\. HTTP Server Header Detection



Command:



nmap -sV --script +http-server-header -p 5012 127.0.0.1



Result:



The NSE script successfully extracted the HTTP Server header:



Lab18-TestServer/1.0



This demonstrated that an NSE script can retrieve useful service information even when standard version detection does not recognize the service.



Note: The extracted banner is a custom test-server identifier, not proof of a commercial server product or verified software version. The nsp label is Nmap's service label for the port, not the actual server software.



8\. Wireshark Analysis



Wireshark was used to capture loopback traffic involving TCP port 5012.



Display filter:



tcp.port == 5012



The capture included TCP connection activity and HTTP response traffic from the local test server.



Screenshots are included in the screenshots folder.



9\. Key Findings



Nmap service detection uses probes and response fingerprints to identify services.



The standard -sV scan did not recognize the custom test service.



The --version-all option performed more intensive probing but did not identify the service.



The http-server-header NSE script successfully extracted the custom HTTP Server header.



Wireshark helped inspect the network communication between Nmap and the local test server.



10\. Conclusion



This lab demonstrated Nmap service and version detection using a custom local HTTP test server.



It showed that service detection results depend on the responses received and the fingerprints available to Nmap. NSE scripts can provide additional information when standard service detection is insufficient.



The lab also provided practical experience capturing and examining service-detection traffic using Wireshark.

