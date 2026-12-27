# Proxmox-Homelab

A Proxmox-based homelab built for hands-on cybersecurity skill development — SOC tooling, IAM, and infrastructure hardening.

## Why I Built This

I have 9+ years of enterprise IT experience, and I built this lab to practice security and infrastructure work hands-on. It gives me a place to deploy, break, and fix services covering network security, remote access, storage, monitoring, and single sign-on. Documenting each build here turns that experience into a record of what I can actually do.

## Stack

- Proxmox VE
- pfSense
- AdGuard Home
- WireGuard
- Nginx Proxy Manager
- TrueNAS
- Authentik
- Uptime Kuma
- Vaultwarden
- BookStack

## Related Projects

- [soc-lab](https://github.com/RakeemSec/soc-lab) — the dedicated, network-segmented SOC lab for detection engineering and IR practice

## Repository Structure

| Folder | Contents |
| --- | --- |
| `/authentik` | Authentik identity provider: SSO setup, providers, applications, and flows |
| `/networking` | Network design: pfSense, VLANs, firewall rules, DNS, and reverse proxy configs |
| `/docs` | General documentation, write-ups, and guides for the lab |
