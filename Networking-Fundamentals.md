# Networking Fundamentals — Security-Focused Lab Writeup

## Overview
This writeup documents the successful completion of the **Networking Fundamentals** lab on **TryHackMe**.  
The objective of this lab was to build a strong understanding of core networking concepts and apply them from a **cybersecurity and penetration testing perspective**.

Networking fundamentals are critical for reconnaissance, enumeration, vulnerability assessment, and accurate attack surface mapping during security assessments.

---

## Lab Environment
- **Platform:** TryHackMe
- **Operating System:** Linux-based lab machines
- **Focus Area:** Networking fundamentals with security relevance

---

## Learning Objectives
- Understand how data is transmitted across networks
- Learn the role of protocols, ports, and services
- Analyze network communication from an attacker’s perspective
- Build a solid foundation for scanning, enumeration, and exploitation workflows

---

## Networking Models

### TCP/IP Model
The TCP/IP model explains how data travels from a source host to a destination host across a network.  
It consists of four layers, each responsible for a specific role in network communication.

#### Application Layer
- Provides network services to user applications
- Common protocols include **HTTP, HTTPS, FTP, SMTP, and DNS**
- Frequently targeted during web and service-based attacks

#### Transport Layer
- Responsible for end-to-end communication between hosts
- Manages ports, segmentation, and delivery mechanisms

**Protocols:**
- **TCP (Transmission Control Protocol)**  
  Reliable, connection-oriented communication with error handling and retransmission
- **UDP (User Datagram Protocol)**  
  Connectionless, faster communication without delivery guarantees

#### Internet Layer
- Handles logical addressing and routing
- Uses IP addresses to deliver packets between networks

#### Network Access Layer
- Manages physical transmission of data
- Includes Ethernet communication and MAC addressing

---

## Protocols, Ports, and Services
Understanding protocols and their associated ports is essential during enumeration, as exposed services define the potential attack surface.

**Common services observed during reconnaissance include:**
- **HTTP (80)** – Web services
- **HTTPS (443)** – Secure web services
- **FTP (21)** – File transfer services
- **SSH (22)** – Secure remote access
- **DNS (53)** – Domain name resolution

Identifying running services helps prioritize targets and select appropriate enumeration techniques.

---

## Transport Layer Analysis

### TCP
- Reliable and ordered data delivery
- Uses a three-way handshake
- Supports retransmission and error correction
- Commonly used for services where data integrity is critical

### UDP
- Connectionless and faster than TCP
- No retransmission or error checking
- Commonly used for real-time and lightweight services

Understanding TCP and UDP behavior is essential for accurately interpreting scan results and service responses.

---

## IP Addressing and Network Communication
- IP addresses uniquely identify hosts on a network
- Communication occurs using source and destination IP addresses
- Knowledge of IP addressing supports effective network mapping and enumeration

---

## Hands-on Tasks Performed
During this lab, the following practical tasks were performed:
- Analyzed network communication flow within the lab environment
- Identified open ports and associated services
- Differentiated TCP and UDP behavior during enumeration
- Applied networking concepts to reconnaissance scenarios
- Interpreted how exposed services contribute to the attack surface

---

## Attacker’s Perspective
From a penetration tester’s perspective, networking fundamentals enable:
- Identification of exposed services and entry points
- Accurate interpretation of Nmap and enumeration results
- Selection of appropriate attack vectors
- Reduction of false positives before exploitation
- Improved decision-making during vulnerability assessment

Strong networking knowledge directly enhances exploitation efficiency.

---

## Security Perspective
Networking fundamentals are used in security assessments to:
- Detect unnecessary or misconfigured services
- Understand service behavior under different protocols
- Map attack surfaces accurately before exploitation
- Support vulnerability analysis and risk assessment

---

## Key Takeaways
- Strong networking fundamentals are essential for cybersecurity roles
- Protocol and port awareness improves reconnaissance accuracy
- Understanding data flow enhances enumeration effectiveness
- A solid foundation is required before exploitation and advanced attacks

---

## Skills Developed
- Networking fundamentals
- Protocol and port analysis
- Reconnaissance mindset
- Security-focused thinking
- Technical documentation and reporting

---

## Next Steps
- Apply networking concepts during advanced service enumeration
- Correlate TCP/UDP behavior with real Nmap scan results
- Analyze how exposed services translate into real attack paths
- Use networking knowledge to support web application and exploitation testing

---

## Conclusion
The **Networking Fundamentals** lab strengthened my understanding of how networks operate and how these concepts support reconnaissance and enumeration in penetration testing.

This knowledge provides a strong base for advanced topics such as web application security, vulnerability analysis, and exploitation techniques.

---

## Disclaimer
This writeup is for **educational purposes only**.  
All activities were performed in authorized TryHackMe lab environments.

