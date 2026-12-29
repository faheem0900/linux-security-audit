# Linux Security Audit

A practical defensive security audit of a Kali Linux virtual machine.

## Project Overview

This project involved inspecting the security configuration of a Kali Linux system, identifying potential weaknesses, analysing system behaviour, and documenting recommendations.

**Environment:** Kali Linux Rolling on Oracle VirtualBox (NAT networking).

## Objectives

- Audit Linux users and permissions.
- Inspect running system services.
- Examine network interfaces and routing.
- Investigate DNS resolution.
- Review firewall configuration.
- Check available package updates.
- Inspect SSH service configuration.
- Document security findings and recommendations.

## Tools and Technologies

- Kali Linux
- Linux Terminal
- systemctl
- iptables and nftables
- ss
- ip and nmcli
- resolvectl
- nslookup
- APT package manager
- Oracle VirtualBox

## Methodology

The assessment followed these steps:

1. Gather system information.
2. Inspect user accounts and privileges.
3. Examine running services.
4. Investigate network configuration and DNS.
5. Inspect firewall rules.
6. Review available package updates.
7. Check SSH service status.
8. Document findings and recommendations.

## Key Findings

1. **User privileges:** Identified unrestricted sudo permissions for the primary user.
2. **Firewall:** No restrictive default policies were observed in the inspected iptables chains.
3. **Package updates:** Identified 489 available package upgrades.
4. **SSH:** Confirmed SSH was inactive and disabled.
5. **PostgreSQL:** Confirmed the PostgreSQL service was inactive.
6. **DNS:** Investigated an initial DNS resolution failure; subsequent DNS queries succeeded.

## Security Recommendations

- Apply the principle of least privilege to administrative accounts.
- Establish an appropriate host firewall policy.
- Review and apply suitable package updates.
- Keep unnecessary services disabled.
- Monitor DNS resolution and investigate recurring failures.

## Project Report

[View the Full Linux Security Audit Report](Linux_Security_Audit_Report.pdf)

## Learning Outcomes

Through this project, I gained practical experience in:

- Linux system administration.
- User and privilege auditing.
- Network troubleshooting.
- DNS investigation.
- Firewall inspection.
- Service management.
- Security analysis and documentation.

## Disclaimer

This project was conducted on my own Kali Linux virtual machine for educational and defensive cybersecurity purposes. No exploitation or unauthorized access was performed.

---

**Project Type:** Defensive Security Audit  
**Platform:** Kali Linux  
**Environment:** Oracle VirtualBox
