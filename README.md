# Nmap Port Scanning

A practical cybersecurity lab using **Nmap (Network Mapper)** on Microsoft Windows. This assignment covers installation verification, local subnet host discovery, and TCP port/service scanning on localhost.

## Lab Environment

- **Operating system:** Microsoft Windows 10 (Build 10.0.19045.6466)
- **Nmap version:** 7.993
- **Subnet:** 192.168.1.0/24
- **Local target:** 127.0.0.1
- **Assignment date:** December 11, 2026

## Objectives

- Verify Nmap installation and compiled libraries.
- Discover active hosts on the authorized local subnet.
- Perform a TCP SYN scan and service/version detection on localhost.
- Interpret open and closed port states and detected services.

## Practical Tasks

### 1. Verify Nmap installation

```bash
nmap --version
```

The recorded environment reports Nmap 7.993 on Windows.

### 2. Discover active hosts on the local subnet

```bash
nmap -sn 192.168.1.0/24
```

The scan checked 256 addresses in the /24 subnet and identified 8 active hosts in 14.80 seconds.

### 3. Scan localhost ports and identify services

```bash
nmap -sS -sV -T4 127.0.0.1
```

The recorded scan found 4 open TCP ports and 996 closed TCP ports:

| Port | Detected service |
|---|---|
| 135/tcp | msrpc |
| 445/tcp | microsoft-ds? |
| 1001/tcp | webpush? |
| 5357/tcp | wsdapi? |

A question mark indicates that Nmap did not fully identify the service/version.

## Screenshots

### Nmap version and environment verification

![Nmap version verification](Screenshots/01-nmap-screenshot.png)

### Local subnet host discovery

![Subnet host discovery](Screenshots/02-nmap-screenshot.jpeg)

### Localhost TCP SYN and service scan

![Localhost port scan](Screenshots/03-nmap-screenshot.jpeg)

## Assignment Report

The detailed practical report is included as **Assignment 3 Nmap.docx**.

## Learning Outcomes

This exercise provides hands-on practice with Nmap installation verification, host discovery, TCP SYN scanning, service/version detection, and interpretation of network exposure on Windows.

## Safety and Authorization

All scans documented in this repository were performed on the student's own Windows machine and local lab network. Scan only systems and networks that you own or have explicit permission to test.

## References

- [Official Nmap Website](https://nmap.org/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
