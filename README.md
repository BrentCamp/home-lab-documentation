# Home Lab Network Documentation

A fully segmented, enterprise-style home lab network designed and maintained 
by Brent Camp. Built to mirror real-world network architecture principles 
including defense in depth, least privilege, and traffic isolation across 
defined trust zones.

---

## Network Topology

![Home Lab Topology](home-lab-topology.png)

---

## Hardware Inventory

| Device | Role |
|---|---|
| Protectli FW4A | Firewall/Router running pfSense CE |
| Cisco C1000-8FP-2G-L | Managed Layer 2/3 Switch |
| Ubiquiti U7 Lite | Wireless Access Point |
| Lenovo ThinkCentre | Proxmox Virtualization Host |

---

## VLAN Architecture

| VLAN | Name | Purpose |
|---|---|---|
| 10 | Home | Trusted end-user devices |
| 20 | Lab | Proxmox host and virtual machines |
| 30 | IoT/Guest | Untrusted and guest devices |
| 40 | DMZ | Isolated externally accessible services |
| 50 | Security Lab | Isolated penetration testing environment |
| 99 | Management | Network device management interfaces only |

---

## Virtual Machines (Proxmox)

| VM | Purpose |
|---|---|
| Wazuh SIEM | Centralized log aggregation, security event monitoring, and alerting |
| Kali Linux | Penetration testing and offensive security practice |
| Metasploitable | Intentionally vulnerable target for controlled exploitation in VLAN 50 |
| Uptime Kuma | Service uptime monitoring with real-time alerting and status page |

---

## Firewall Policy

- Default-deny inter-VLAN traffic
- Management access restricted to VLAN 99 only
- VLAN 20 (Lab) permitted access to specific internal services
- Mullvad VPN tunneled through pfSense for egress privacy
- Tailscale deployed for secure remote access

---

## Security Design Principles

- **Least Privilege** — devices only access what they need
- **Defense in Depth** — multiple layers of control across VLANs
- **Segmentation** — trust zones isolate failure and attack blast radius
- **Fail-Safe Defaults** — deny by default, permit by exception
- **Simplicity over Complexity** — clean rule sets that are auditable

---

## Threat Model

This design accounts for unauthorized lateral movement, misconfigured 
devices, and exposure of management interfaces. Each VLAN represents a 
defined trust boundary with explicit inter-zone policies enforced at 
the firewall level.

---

## Monitoring & Alerting

Uptime Kuma monitors internal services and sends real-time up/down 
alerts. Wazuh aggregates logs across the environment and generates 
security event alerts for anomalous activity.

---

## Future Improvements

- Centralized automated configuration backups
- Certificate-based authentication
- Zero-trust network access concepts
- pfBlockerNG DNSBL expansion
