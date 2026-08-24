# 🖥️ Home Lab Setup — Cybersecurity Portfolio Project

## Overview
Built an isolated multi-VM cybersecurity home lab using VirtualBox 
to simulate real-world attack and defense scenarios. This lab forms 
the foundation for all subsequent security projects including SIEM 
deployment, packet analysis, and vulnerability assessment.

## Lab Architecture

| VM | OS | Role | Network |
|---|---|---|---|
| Kali Linux | Debian-based | Attack & Analysis machine | Host-only + NAT |
| Windows 10 | Windows 10 Eval | Target endpoint | Host-only only |
| Metasploitable2 | Ubuntu 8.04 | Vulnerable target server | Host-only only |

**Network:** 192.168.56.0/24 (Host-only — fully isolated from internet)  
**Metasploitable2 IP:** 192.168.56.102  
**Hypervisor:** Oracle VirtualBox

## Network Diagram
[My Laptop]
|
[VirtualBox Host-Only Network: 192.168.56.0/24]
|
┌───────────────────────────────┐
| | |
[Kali] [Windows 10] [Metasploitable2]
.101 .103 .102

## What I Built
- Configured VirtualBox with Host-only networking to isolate 
  all VMs from the internet
- Installed Kali Linux with dual adapters — NAT for updates, 
  Host-only for lab communication
- Set up Windows 10 Evaluation as a realistic enterprise endpoint
- Imported Metasploitable2 as an intentionally vulnerable target
- Verified full network connectivity between all 3 VMs via ping
- Took snapshots of all VMs at clean state for easy reset

## Screenshots

### VirtualBox — All 3 VMs Running
![VirtualBox VMs](VMs.png)


### Metasploitable2 — ifconfig showing IP
![Metasploitable2 ifconfig](metasploitable2.png)

### Kali — Ping verification to Metasploitable2
![Kali Ping](kali.png)

## Tools Used
- Oracle VirtualBox
- Kali Linux (latest)
- Windows 10 Enterprise Evaluation
- Metasploitable2

## Key Concepts Demonstrated
- Network segmentation and isolation
- Virtual machine configuration and management
- Host-only networking for safe malware/attack simulation
- Multi-OS lab environment setup

## What I Learned
Setting up this lab gave me hands-on understanding of how 
enterprise networks are segmented. Keeping Metasploitable2 
isolated from the internet is the same principle as keeping 
vulnerable legacy systems behind firewall rules in production 
environments — exposure control through network segmentation.

## Skills Demonstrated
`VirtualBox` `Network Segmentation` `Kali Linux` `Linux CLI` 
`Windows Server` `Lab Environment Design` `Cybersecurity`
