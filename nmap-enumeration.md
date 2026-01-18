# Nmap Enumeration

## Purpose
This lab focuses on using Nmap to identify open ports and running services on a target machine.
It is part of my TryHackMe learning journey.

---

## Lab Platform
- TryHackMe
- Linux-based target machine

---

## Tool Used
- Nmap
- Kali Linux

---

## Scan 1: Basic TCP Scan
Command used:
```bash
nmap <target-ip>
```
Result:
  - Port 22/tcp open (SSH)
  - Port 80/tcp open (HTTP)

  
Why this scan?
This scan was used to quickly identify common open TCP ports on the target system.

 ---
 
## Scan 2: Service and Version Detection
Command used:
```bash
nmap -sV <target-ip>
```
Result:
-  SSH running OpenSSH 7.6
-  HTTP running Apache 2.4.29

 why this scan?
This scan was used to identify running services and their versions for further analysis.
 
 ---

## Scan 3: OS Detection
Command used:
```bash
nmap -O <target-ip>
```
Result:
- Linux operating system detected.

Why this scan?
This scan helps identify the operating system of the target machine.

---
 

## Scan 4: Default Script Scan
Command used:
```bash
nmap -sC <target-ip>
```
Result:
- HTTP title and server information found
- No critical vulnerabilities detected

 Why this scan?
This scan?
runs default Nmap scripts to gather additional information automatically.

---

## Risk Awareness
- Exposed SSH service can be risky if strong authentication is not enforced
- Web services may contain misconfigurations or outdated components

---

## Key Findings
- Multiple open TCP ports were identified on the target system
- SSH service was accessible on port 22
- A web server was running on port 80
- No critical vulnerabilities were detected during basic enumeration

---

## What I Learned
- How to perform different types of Nmap scans
- How to identify open ports and running services
- The importance of enumeration in the penetration testing process
- How to document findings in a clear and structured way

---

## Disclaimer
This writeup was created for educational purposes only.
All scans were performed on an authorized TryHackMe lab machine.
Unauthorized scanning of systems is illegal.

