# Project 1 – Secure RHEL Server Configuration

## Objective
Harden a RHEL 10 server by implementing secure user access, sudo policies, SSH hardening, firewalld rules, and SELinux enforcement.

## Steps Performed
1. Created administrative users and configured sudo access.
2. Hardened SSH by disabling root login and enforcing key-based authentication.
3. Configured firewall using firewalld.
4. Enabled and enforced SELinux in enforcing mode.

## Commands Used
```bash
sudo useradd adminuser
sudo visudo
sudo systemctl enable firewalld
sudo systemctl start firewalld
sudo setenforce 1
