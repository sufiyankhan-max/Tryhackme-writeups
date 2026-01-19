# Kali Linux Fundamentals – TryHackMe

## Overview
This document summarizes my hands-on learning from the **Kali Linux Fundamentals** room on TryHackMe.  
The objective of this lab was to build a strong foundation in Linux concepts that are essential for ethical hacking and penetration testing.

All activities were completed in a **legal and authorized lab environment**.

---

## Objectives
- Understand the purpose of Kali Linux in cybersecurity
- Learn essential Linux commands for navigation and system interaction
- Explore the Linux file system structure
- Gain awareness of users and file permissions

---

## Introduction to Kali Linux
Kali Linux is a Debian-based operating system designed for:
- Penetration Testing  
- Security Auditing  
- Digital Forensics  

It includes widely used security tools such as:
- Nmap
- Metasploit Framework
- Burp Suite
- Hashcat

A solid understanding of Linux fundamentals is required before effectively using these tools.

---

## Linux File System Overview
Key directories explored during the lab:

| Directory | Description |
|---------|-------------|
| `/` | Root of the file system |
| `/home` | User home directories |
| `/etc` | System configuration files |
| `/bin` | Essential command binaries |
| `/var` | Logs and variable data |

Understanding the file system helps with system navigation, troubleshooting, and security awareness.

---

## Basic Linux Commands Practiced
The following commands were practiced during the lab:

```bash
pwd        # Display current directory
ls         # List directory contents
ls -la     # List files with permissions and hidden files
cd         # Change directory
mkdir      # Create a directory
rm         # Remove files or directories
whoami     # Display current user
```
## Users and Permissions

Linux uses a permission-based access control model:

r → read
w → write
x → execute

Example permission format:
rwx r-x r--

Understanding permissions is important for:
- Identifying misconfigurations
- Privilege escalation awareness
- Secure system usage

---

## Key Learnings
- Linux fundamentals are essential before using penetration testing tools
- File system knowledge improves efficiency and security understanding
- Permissions play a critical role in system security
- Strong fundamentals prevent blind or unsafe tool usage

---

## Ethical Considerations
- All work was performed on **TryHackMe labs only**
- No real-world systems were targeted
- No sensitive or private data was accessed

---

## Platform
- TryHackMe – Kali Linux Fundamentals

---

## Next Steps
- Continue practicing Linux commands daily
- Apply Linux knowledge while learning Nmap and Metasploit
- Maintain structured documentation on GitHub

---

## Author
Aspiring cybersecurity professional documenting hands-on learning and fundamentals.



