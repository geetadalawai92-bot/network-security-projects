Nmap Port Scanning and Service Analysis

Objective
----------
To identify open TCP ports and understand the services running on a Windows system using Nmap.

Tool Used
----------
Nmap 7.993
Windows 11
Command Prompt
Scan Command
nmap -sV 127.0.0.1

Scan Results
------------
Port	State	Service
135	Open	Microsoft Windows RPC
445	Open	Microsoft-DS
7070	Open	RealServer? (Unconfirmed)

Security Observations
---------------------
Reviewed Windows RPC service exposure.
Identified SMB-related port 445.
Noted an uncertain service identification on port 7070.
Observed 997 closed TCP ports among the default 1,000 ports scanned.

Successfully performed a localhost TCP port scan and service identification using Nmap. Identified three open ports and documented their associated services for further security assessment.
