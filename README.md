# Metasploitable 2 Penetration Testing Report

## Introduction / Executive Summary

This project demonstrates a complete penetration testing assessment performed in a controlled lab environment using Metasploitable 2, an intentionally vulnerable Linux machine designed for cybersecurity practice.

The primary objective of this assessment was to identify vulnerabilities, enumerate services, exploit security weaknesses, and perform post-exploitation activities in an ethical lab setup. The project showcases practical penetration testing methodology and hands-on cybersecurity skills using industry-standard tools.

This assessment helped improve practical understanding of:

* Network Reconnaissance
* Service Enumeration
* Vulnerability Assessment
* Exploitation Techniques
* Post-Exploitation
* Linux Security Concepts
* Password Hash Analysis

---

# Scope & Objectives

## Scope

This penetration testing assessment was conducted within a controlled and isolated virtual lab environment for educational and cybersecurity learning purposes. The scope of the project focused on identifying vulnerabilities, analyzing exposed services, exploiting known weaknesses, and performing post-exploitation activities on the Metasploitable 2 target machine.

The assessment included:

* Network reconnaissance and host discovery
* Service and version enumeration
* Vulnerability identification
* Exploitation of vulnerable services
* Remote shell access and system interaction
* Linux directory and user enumeration
* Password hash extraction and analysis
* Post-exploitation activities within the target system
* Documentation of findings and security observations

The engagement was limited strictly to the following systems:

System	Role
Kali Linux	Attacker Machine
Metasploitable 2	Target Machine

All activities were performed in a legal offline lab environment using intentionally vulnerable systems. No public, production, or unauthorized systems were targeted during this assessment.

## Objectives
The primary objective of this penetration testing assessment was to simulate a real-world ethical hacking engagement within a controlled lab environment and gain practical experience in offensive cybersecurity techniques.

The objectives of this project included:

* Identify active hosts within the local network
* Perform network scanning and service enumeration
* Detect vulnerable and outdated services running on the target machine
* Analyze system exposure and potential attack vectors
* Exploit identified vulnerabilities using penetration testing tools
* Gain remote shell access to the target system
* Perform post-exploitation activities and system enumeration
* Extract and analyze password hashes
* Demonstrate practical usage of tools such as Nmap, Metasploit, and John the Ripper
* Improve Linux command-line and cybersecurity assessment skills
* Document the penetration testing process in a professional security report format
* Develop hands-on ethical hacking experience in a safe and legal lab environment
---

# Lab Environment

| Component               | Details                                   |
| ----------------------- | ----------------------------------------- |
| Attacker Machine        | Kali Linux                                |
| Target Machine          | Metasploitable 2                          |
| Virtualization Platform | VirtualBox / VMware                       |
| Network Type            | Host-Only / NAT                           |
| Tools Used              | Nmap, Metasploit, Netcat, John the Ripper |

---

# Methodology

The penetration testing process followed a structured methodology:

1. Reconnaissance
2. Enumeration
3. Vulnerability Identification
4. Exploitation
5. Post-Exploitation

Each phase was conducted systematically to simulate a real-world penetration testing workflow.

---

# Reconnaissance

Initial reconnaissance was performed to identify active hosts and discover exposed services inside the lab network.

## Host Discovery

```bash
nmap -sn 192.168.56.0/24
```
<img width="663" height="825" alt="image" src="https://github.com/user-attachments/assets/2a2893e2-97cf-4136-bdab-1acc12ec2b14" />

## Service Detection

```bash
nmap -sV -A <TARGET_IP>
```
<img width="686" height="444" alt="image" src="https://github.com/user-attachments/assets/1885fe43-5e42-4e47-8975-ba42766b51c1" />

The scan identified multiple open ports and outdated services running on the target machine.

---

# Enumeration

Several services were analyzed during the enumeration phase:

* FTP Service
* SSH Service
* Telnet
* Samba
* Apache Web Server
* MySQL
* DistCC
* UnrealIRCd

Service banners, versions, and configurations were reviewed to identify known vulnerabilities and attack vectors.
<img width="1082" height="583" alt="image" src="https://github.com/user-attachments/assets/91b3dae9-f1f8-4f2a-9ea6-0421bde852cc" />

---

# Exploitation

Exploitation activities were performed using Metasploit Framework and manual techniques.

## Metasploit Initialization

```bash
msfconsole -q
```
<img width="985" height="447" alt="image" src="https://github.com/user-attachments/assets/52aca9a3-d960-4c7f-9f4c-84e74519b6ea" />

## Example Exploits Used

* distcc_exec
* unreal_ircd_3281_backdoor
* vsftpd_234_backdoor

Successful exploitation provided remote shell access to the target system.
<img width="995" height="345" alt="image" src="https://github.com/user-attachments/assets/55839d88-b647-4146-93d4-30e5f4702d3d" />

---

# Post-Exploitation

After gaining access, several post-exploitation activities were performed:

* User Enumeration
* Linux Directory Navigation
* System Information Gathering
* Password Hash Extraction
* Password Hash Cracking
<img width="574" height="697" alt="image" src="https://github.com/user-attachments/assets/06e9946d-2250-4cf5-b783-12101160a84d" />

## Example Commands

```bash
pwd
ls
cd /var
cat /etc/passwd
cat /etc/shadow
```
<img width="589" height="225" alt="image" src="https://github.com/user-attachments/assets/5ca99132-51f0-443a-8fba-3f4fcd8262c0" />
<img width="800" height="830" alt="image" src="https://github.com/user-attachments/assets/ee1ec42d-5ded-42b9-b095-c1466a692d0e" />
<img width="584" height="616" alt="image" src="https://github.com/user-attachments/assets/d8899e45-998b-4eff-9725-798b17a75723" />
<img width="696" height="285" alt="image" src="https://github.com/user-attachments/assets/5915b0ec-a577-4aec-be1a-d6af0ec8ad76" />

## Password Hash Cracking

```bash
john --show hashes.txt
```
<img width="390" height="176" alt="WhatsApp Image 2026-05-09 at 7 16 33 PM" src="https://github.com/user-attachments/assets/57590c3d-a7c2-4580-9040-e8057f37e495" />

---

# Findings & Severity

| Vulnerability              | Severity | Status     |
| -------------------------- | -------- | ---------- |
| Weak FTP Configuration     | High     | Exploited  |
| DistCC Vulnerability       | Critical | Exploited  |
| UnrealIRCd Backdoor        | Critical | Exploited  |
| Weak Password Hashes       | High     | Cracked    |
| Multiple Outdated Services | High     | Identified |

---

# Skills Demonstrated

* Ethical Hacking
* Penetration Testing
* Linux Navigation
* Vulnerability Assessment
* Network Scanning
* Exploitation
* Post-Exploitation
* Password Auditing
* Cybersecurity Reporting

---

# Conclusion / Learning Outcomes

This project provided hands-on experience in penetration testing and vulnerability assessment within a legal lab environment.

Key learning outcomes include:

* Understanding real-world penetration testing workflow
* Performing reconnaissance and enumeration effectively
* Identifying and exploiting vulnerable services
* Conducting post-exploitation activities responsibly
* Improving Linux system navigation skills
* Developing cybersecurity documentation and reporting practices

The assessment strengthened practical ethical hacking skills and improved confidence in working with offensive security tools.

---

# Disclaimer

This project was conducted in a legal and isolated lab environment strictly for educational and ethical cybersecurity learning purposes. No unauthorized systems or real-world targets were involved.

---

`cybersecurity` `ethical-hacking` `penetration-testing` `linux` `metasploit` `nmap` `john-the-ripper` `vulnerability-assessment`
