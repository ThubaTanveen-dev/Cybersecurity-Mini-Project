# SECURITY ASSESSMENT
## Reconnaissance, Scanning and Vulnerability Analysis

**Internship:** EWB Tech – Cybersecurity Internship  
**Role:** Junior Security Analyst  
**Project:** Security Assessment – Mini Project  
**Student:** Thuba  
**Target Environment:** Metasploitable 2 (Isolated Practice Lab)  
**Project Status:** In Progress

---

# 1. Introduction

Cybersecurity is the practice of protecting computer systems, networks and data from unauthorised access, damage and security threats.

A security assessment is performed to identify weaknesses in a system, understand possible risks and recommend suitable security improvements.

This project focuses on reconnaissance, network scanning and vulnerability analysis using an authorised and isolated practice environment.

# 2. Objectives

The main objectives of this project are:

- To understand the fundamentals of network reconnaissance.
- To identify hosts and services in an authorised lab environment.
- To understand open ports and their associated services.
- To analyse potential security vulnerabilities.
- To classify findings according to their risk levels.
- To recommend appropriate security improvements.

# 3. Scope and Safety Rules

The assessment is restricted to the assigned Metasploitable 2 practice environment.

The following rules will be followed:

- Testing will only be performed on the authorised lab target.
- No scanning of public websites or unrelated networks.
- No testing of personal or third-party devices.
- No exploitation of identified vulnerabilities.
- Findings will be documented for educational and defensive purposes.

# 4. Methodology

The project follows these stages:

1. Understanding the project scope and safety requirements.
2. Setting up the authorised practice environment.
3. Performing passive reconnaissance.
4. Conducting host discovery and service identification.
5. Analysing identified services for potential vulnerabilities.
6. Assessing risks and prioritising findings.
7. Preparing the final security assessment report.

# 5. Tools and Technologies

The following tools and technologies are planned for the assessment:

| Tool | Purpose |
|---|---|
| Linux | Practice environment |
| Nmap | Network discovery and service identification |
| Metasploitable 2 | Intentionally vulnerable practice target |
| Web browser | Passive reconnaissance |
| GitHub | Project documentation and submission |

# 6. Passive Reconnaissance

Passive reconnaissance involves collecting publicly available information without directly interacting with or scanning the target system.

The project includes research on the official Nmap website.

**Research evidence and observations:** To be added after completing the research.

# 7. Network Scanning

Network scanning will be performed only against the authorised practice target.

The following information will be recorded:

- Target IP address.
- Discovered open ports.
- Identified services.
- Service versions, where available.

**Scan results:** Pending practical assessment.

# 8. Vulnerability Analysis

Potential vulnerabilities will be analysed based on the services discovered during scanning.

Each finding will include:

- Finding title.
- Affected service.
- Supporting evidence.
- Potential security impact.
- Risk level.
- Recommended remediation.

**Verified findings:** To be added after practical assessment.

# 9. Risk Assessment

Findings will be prioritised according to their potential impact and likelihood.

| Risk Level | Description |
|---|---|
| Critical | Immediate and severe security concern |
| High | Significant security weakness |
| Medium | Moderate security concern |
| Low | Limited security impact |

# 10. Recommendations

General security recommendations include:

- Disable unnecessary services.
- Remove default credentials.
- Apply security updates.
- Restrict access to sensitive services.
- Use secure communication protocols.
- Monitor systems and review security configurations regularly.

Specific recommendations will be added based on verified findings.

# 11. Conclusion

This project aims to provide practical understanding of network reconnaissance, service identification and vulnerability analysis.

The assessment will help develop foundational cybersecurity skills and demonstrate the importance of identifying, prioritising and addressing security weaknesses.

The final conclusions will be updated after the practical assessment is completed.

---

**Project Status:** Practical testing and evidence collection pending.
## Practical Execution and Findings

### 1. Practice Environment
The practical activities were conducted using the EWB Tech Linux Practice Studio.

Environment details:
- Operating System: Alpine Linux v3.22
- Hostname: practice
- User: student
- Kernel: Linux 6.12.123-0-virt
- Architecture: i686

### 2. Commands Executed
The following Linux commands were used for system and network reconnaissance:

- `whoami` – Identified the current user.
- `hostname` – Identified the system hostname.
- `uname -a` – Displayed kernel and system information.
- `cat /etc/os-release` – Identified the operating system.
- `ip addr show` – Inspected network interfaces.
- `ip route` – Inspected routing information.
- `netstat -an` – Checked network connections.
- `id` – Displayed user and group information.

### 3. Practical Observations
- The practice machine was running Alpine Linux v3.22.
- Only the loopback interface was visible.
- The loopback interface was in a DOWN state.
- No routing entries were displayed.
- No active network connections were displayed.
- DNS configuration file was unavailable.

### 4. Limitations
The practice environment provided limited network functionality. External network scanning and vulnerability testing could not be completed in this environment.

### 5. Practical Conclusion
The practical exercise demonstrated basic Linux system identification and network reconnaissance techniques. It also helped identify the limitations of the available testing environment.

The observations documented above apply only to the EWB practice machine.
