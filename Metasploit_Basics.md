# Metasploit Framework – TryHackMe Lab Writeup

## Platform
**TryHackMe**

## Tool Used
**Metasploit Framework**

---

## Objective
The purpose of this lab was to understand how the Metasploit Framework is used in a real‑world penetration testing scenario.  
The main goals were:
- Identify a vulnerable service
- Exploit the vulnerability using Metasploit
- Gain access to the target system
- Perform basic post‑exploitation tasks

All activities were performed in a safe and legal TryHackMe lab environment.

---

## What is Metasploit?
Metasploit is a powerful penetration testing framework used by security professionals to:
- Find and exploit known vulnerabilities
- Deliver payloads
- Manage sessions on compromised systems
- Perform post‑exploitation tasks

It is one of the most commonly used tools in ethical hacking and red team operations.

---

## Lab Approach

### Step 1: Enumeration
The first step was to gather information about the target system, such as:
- Open ports
- Running services
- Possible vulnerabilities

Enumeration helps identify the attack surface of the target.

---

### Step 2: Starting Metasploit
Metasploit was launched using the following command:
```bash
msfconsole
```
Relevant exploit modules were searched based on the identified service.

### Step 3: Exploit Selection and Configuration

A suitable exploit was selected and configured:
```bash
use exploit/<module_path>
set RHOSTS <target_ip>
set LHOST <attacker_ip>
```
Correct configuration is required for successful exploitation.

### Step 4: Payload Selection

An appropriate payload was chosen to establish a session with the target:
```bash
set PAYLOAD <payload_name>
```
The payload allows interaction with the compromised system.
### Step 5: Exploitation
The exploit was executed:
```bash
run
```
After successful execution, a Meterpreter session was obtained.
### Post‑Exploitation

Basic post‑exploitation commands were executed to gather system information:
```bash
sysinfo
getuid
```
This confirmed successful access and user privileges on the target system.
### Results

~ Successfully exploited the target machine

~ Gained Meterpreter access

~ Understood the complete Metasploit attack workflow

~ Practiced real‑world penetration testing techniques


### key Learnings

~ How Metasploit modules work

~ Difference between exploits and payloads

~ Importance of enumeration

~ Safe exploitation in controlled environments

### Disclaimer

This write‑up is for educational purposes only.
All actions were performed on a legal TryHackMe lab machine.
## Author

~ Muhammad Sufyan

~ Aspiring Cyber Security / Penetration Tester

~ GitHub Portfolio Project

~ Unauthorized access to systems is illegal.
