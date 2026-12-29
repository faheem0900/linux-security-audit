# Linux Security Audit

A practical defensive security audit of a Kali Linux virtual machine using Linux administration and security inspection commands.

## Project Overview

The purpose of this project was to inspect the security configuration of a Kali Linux system, identify potential security weaknesses, understand system behaviour, and recommend improvements.

The assessment was conducted in Oracle VirtualBox using NAT networking.

## Objectives

- Inspect Linux users and permissions.
- Review running system services.
- Examine network interfaces, routes and DNS.
- Inspect firewall configuration.
- Review available package updates.
- Check SSH service status.
- Document security observations and recommendations.

## Tools and Technologies

- Kali Linux
- Linux Terminal
- systemctl
- iptables and nftables
- ss
- ip and nmcli
- resolvectl
- APT package manager
- Oracle VirtualBox

## Key Findings

1. **User privileges:** Identified unrestricted sudo permissions for the primary user.
2. **Firewall:** Inspected firewall rules and found no restrictive default iptables policies.
3. **Package updates:** Identified 489 available package upgrades.
4. **SSH:** Confirmed the SSH service was inactive and disabled.
5. **PostgreSQL:** Confirmed the PostgreSQL service was inactive.
6. **DNS:** Investigated an initial DNS resolution issue and verified that subsequent queries succeeded.

## Methodology

The project followed a practical inspection process:

1. Gather system information.
2. Inspect users and permissions.
3. Examine running services.
4. Investigate network configuration and DNS.
5.
