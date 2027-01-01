# Nmap Port Scanning

A practical cybersecurity lab using **Nmap (Network Mapper)** on Microsoft Windows. This assignment demonstrates installation verification, local network host discovery, and TCP port/service scanning on localhost.

## Lab Environment

| Item | Details |
|---|---|
| Operating System | Microsoft Windows 10 (Build 10.0.19045.6466) |
| Nmap Version | 7.993 |
| Local Subnet | `192.168.1.0/24` |
| Localhost Target | `127.0.0.1` |
| Assignment Date | December 11, 2026 |

## Objectives

- Verify the Nmap installation and version.
- Discover active hosts on the authorized local subnet.
- Perform a TCP SYN scan and service/version detection on localhost.
- Understand open and closed port states and detected services.

## Practical Tasks and Commands

### 1. Verify Nmap Installation

```bash
nmap --version
```

The recorded environment reports Nmap version 7.993 on Windows.

### 2. Discover Active Hosts on the Local Subnet

```bash
nmap -sn 192.168.1.0/24
```

The scan checked 256 addresses in the /24 subnet and identified **8 active hosts** in 14.80 seconds.

### 3. Scan Localhost Ports and Detect Services

```bash
nmap -sS -sV -T4 127.0.0.1
```

The recorded scan found **4 open TCP ports** and **996 closed TCP ports**.

| Port | Detected Service |
|---|---|
| 135/tcp | msrpc |
| 445/tcp | microsoft-ds? |
| 1001/tcp | webpush? |
| 5357/tcp | wsdapi? |

A question mark indicates that Nmap's service identification was uncertain.

## Screenshots

The screenshots below document the commands and results from the practical lab.

### 1. Nmap Version and Environment Verification

![Nmap version verification](Screenshots/01-nmap-screenshot.jpeg)

### 2. Local Subnet Host Discovery

![Subnet host discovery](Screenshots/02-nmap-screenshot.jpeg)

### 3. Localhost TCP SYN and Service Scan

![Localhost port scan](Screenshots/03-nmap-screenshot.jpeg)

## Assignment Report

The detailed practical report is intended to be available in this repository as **Assignment 3 Nmap.docx**.

## Learning Outcomes

Through this practical, the student gained hands-on experience with:

- Nmap installation and version verification.
- Host discovery on a local subnet.
- TCP SYN port scanning.
- Service and version detection.
- Interpreting open and closed network ports.

## Safety and Authorization

All scans documented in this repository were performed on the student's own Windows machine and local lab network. Only scan systems and networks that you own or have explicit permission to test.

## References

- [Official Nmap Website](https://nmap.org/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
