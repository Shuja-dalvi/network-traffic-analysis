\# Experiment 10 – Combined Network Assessment



\## Objective



To perform a combined Nmap assessment against the local Windows machine using TCP connect scanning, service/version detection, OS detection and port-state reasoning.



\## Lab Environment



\- Operating System: Windows 11

\- Scanning Tool: Nmap 7.993

\- Target: 127.0.0.1 (localhost)

\- Scan Type: TCP Connect Scan

\- Scope: Selected TCP ports on the local machine



\## Nmap Command



```powershell

nmap -sT -sV -O -Pn --reason -p 135,139,445,902,912,2179,3389,5040,7070,7680,16992 127.0.0.1
