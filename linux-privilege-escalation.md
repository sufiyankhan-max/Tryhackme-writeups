# Linux Privilege Escalation (TryHackMe)

## 📌 Overview
This document contains my hands-on practice and learning of **Linux Privilege Escalation** based on multiple **TryHackMe labs**.  
The goal was to escalate from a low-privileged user to root by identifying common Linux misconfigurations and vulnerabilities.

All techniques were practiced ethically in a controlled lab environment.

---

## 🎯 Objectives
- Understand Linux privilege escalation concepts
- Perform effective system enumeration
- Identify misconfigured permissions and services
- Escalate privileges to root access

---

## 🛠 Tools Used
- linpeas.sh
- sudo
- find
- ps
- crontab
- bash
- nano / vim

---

## 🔍 Enumeration

### System Information
```bash
uname -a
id
whoami
```
### User and Group Details
```bash
cat /etc/passwd
groups
```
### Running Processes
```bash
ps aux
```
### 🚀 Privilege Escalation Techniques

### 1️⃣ Sudo Misconfiguration
Checking sudo permissions:
```bash
sudo -l
```
If a command can be executed as root without password:
```bash
sudo /bin/bash
```
✅ Root access achieved.

### 2️⃣ SUID Binaries
Finding SUID files:
```bash
find / -perm -4000 -type f 2>/dev/null
```
Some SUID binaries can be exploited to gain elevated privileges if misconfigured.

### 3️⃣ Cron Jobs
Checking scheduled cron jobs:
```bash
cat /etc/crontab
```
If a root cron job runs a writable script, it can be modified to execute a shell.

### 4️⃣ Writable /etc/passwd
If /etc/passwd has write permissions:
```bash
openssl passwd password123
```
A new root user can be added manually.

### 5️⃣ LinPEAS Automation
Using LinPEAS for automated enumeration:
```bash
chmod +x linpeas.sh
./linpeas.sh
```
📌 Helped identify potential privilege escalation paths quickly

### 🧠 What I Learned

~ Importance of proper Linux permission management.

~ How small misconfigurations lead to full system compromise.

~ Manual and automated enumeration techniques.

~ Real-world post-exploitation concepts.

### 🌍 Real-World Relevance

~ Linux privilege escalation is a critical skill in:

~ Penetration Testing.

~ Red Team Operations.

~ Capture The Flag (CTF) challenges.

~ Securing Linux servers.

### ✅ Conclusion

Through TryHackMe labs, I successfully practiced multiple Linux privilege escalation techniques in a safe and legal environment, improving my understanding of Linux post-exploitation attacks.

### 📎 Platform

TryHackMe
