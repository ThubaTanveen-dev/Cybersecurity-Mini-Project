# Linux and Nmap Command Reference

## 1. Introduction

This document contains basic Linux and Nmap commands planned for the authorised cybersecurity practice environment.

These commands are intended for system information gathering and defensive network assessment.

## 2. Basic Linux Commands

### Display the current user

```bash
whoami
```

Purpose: Displays the username of the currently logged-in user.

### Display the current directory

```bash
pwd
```

Purpose: Displays the present working directory.

### Display Linux system information

```bash
uname -a
```

Purpose: Displays kernel and system information.

### Display IP configuration

```bash
ip addr
```

Purpose: Displays network interfaces and their assigned IP addresses.

## 3. Nmap Commands

Nmap is a network discovery and security auditing tool.

### Display Nmap version

```bash
nmap --version
```

Purpose: Checks whether Nmap is installed and displays its version.

### Display Nmap help

```bash
nmap --help
```

Purpose: Displays available options and usage information.

### Scan the authorised lab target

```bash
nmap -sV <AUTHORISED_TARGET_IP>
```

Purpose: Identifies accessible services and attempts to determine their versions.

Replace the placeholder with the IP address of the assigned lab target only.

## 4. Evidence Collection

The following information will be recorded during the practical assessment:

- Linux environment details.
- Nmap version.
- Authorised target IP address.
- Discovered open ports.
- Identified services and versions.
- Relevant scan observations.

## 5. Safety Requirements

- Only scan the authorised Metasploitable 2 lab machine.
- Never scan public networks or unrelated devices.
- Do not perform exploitation.
- Do not run password brute-force scripts.
- Keep the target isolated according to the internship instructions.

## 6. Project Status

Command reference prepared. Practical execution and scan outputs are pending.
