# Homelab Infrastructure & Network Architecture

Documentation, network topology, switch/VLAN configurations, and troubleshooting write-ups for my self-hosted virtualization and networking lab. Built to mirror production enterprise practices—focusing on Layer 2/3 segmentation, DMZ containment, out-of-band management isolation, and packet-level diagnostics.

## Network Topology

![Network Topology](diagrams/network-topology.png)

> *High-level Layer 2/3 topology: OPNsense edge gateway, Aruba 24-port core switch, downstream Netgear switches, 9-node Proxmox VE cluster, and isolated VLAN 40 DMZ.*

---

## Core Architecture & Hardware

| Layer | Hardware / Platform | Role |
|---|---|---|
| **Edge Firewall / Router** | Dell OptiPlex 5070 running **OPNsense** | Primary gateway, inter-VLAN routing, stateful firewall, SNAT/DNAT, DHCP/DNS, WireGuard VPN |
| **Core Switching** | **Aruba 24-Port Managed Switch** | 802.1Q trunking, access port segmentation, hybrid trunking (`30U/40T` to PVE4) |
| **Access / Edge Switching** | **Netgear Managed Switches** | Downstream room/rack distribution |
| **Wireless** | **Orbi & Ruckus APs** | Segmented Wi-Fi SSIDs mapped to internal VLANs |
| **Isolated Segment** | **Firewalla / Eero** | Segregated home/secondary network segment |
| **Compute / Virtualization** | **9-Node Proxmox VE Cluster** (`PVE1`–`PVE9`) | Linux/Windows VMs, LXC containers, application hosting, lab workloads |
| **Containers & Ingress** | **Debian + Docker / Portainer**, **Caddy** | Reverse proxy, TLS termination, self-hosted services (Nextcloud, Jellyfin, Wazuh) |

---

## VLAN & Subnet Segmentation

*All internal networks use private `192.168.XX.0/24` addressing routed and filtered at OPNsense.*

| VLAN ID | Name | Subnet | Purpose & Policy |
|---|---|---|---|
| **10** | `Family Network` | `192.168.10.0/24` | Primary client devices; selective allow rules to VLAN 30 (services & Wazuh) |
| **20** | `My Devices / Admin` | `192.168.20.0/24` | Admin workstation access |
| **30** | `Servers / Proxmox` | `192.168.30.0/24` | Proxmox cluster hosts (`PVE1`–`PVE9`), core infrastructure, Wazuh SIEM |
| **40** | `DMZ` | `192.168.40.0/24` | Public-facing application VMs; WAN DNAT inbound + outbound internet only; inter-VLAN lateral movement blocked |
| **50** | `Testing/Quarantine` | `192.168.[XX].0/24` | `For testing purposes and quarantine rules` |
| **99** | `Management` | `192.168.99.0/24` | Dedicated switch, AP, hypervisor, and PDU management isolation |

---

## Key Engineering Highlights

* **DMZ Containment (VLAN 40):** Public-facing VMs are isolated in VLAN 40 with explicit WAN DNAT rules and outbound internet access while blocking all RFC1918/inter-VLAN lateral movement.
* **Hybrid Trunking (`PVE4`):** Configured a hybrid switch port (`VLAN 30 Untagged` for Proxmox host management, `VLAN 40 Tagged` for DMZ guest traffic) to cleanly separate hypervisor management from exposed workloads over a single physical uplink.
* **Packet-Level Troubleshooting:** Diagnose cross-VLAN routing drops, WAN DNAT failures, and hypervisor firewall blocks using OPNsense live logs, `tcpdump`, and Wireshark.
* **Remote Access:** Administer internal infrastructure remotely over **WireGuard VPN** rather than exposing management interfaces to the WAN.

---

## Repository Navigation

* [`diagrams/`](diagrams/) — Network topology diagrams (`network-topology.png`).
* [`network/vlan-and-switch-ports.md`](network/vlan-and-switch-ports.md) — Aruba 24-port switch port map, trunk/access assignments, and VLAN table.
* [`network/firewall-and-dmz-rules.md`](network/firewall-and-dmz-rules.md) — Sanitized OPNsense firewall and DMZ containment policies.
* [`troubleshooting/vlan40-dnat-packet-capture.md`](troubleshooting/vlan40-dnat-packet-capture.md) — Case study isolating WAN DNAT and hypervisor firewall drops via packet capture.
