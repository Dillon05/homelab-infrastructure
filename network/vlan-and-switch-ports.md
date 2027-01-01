# VLAN Segmentation & Switch Port Map

This document details the Layer 2/3 VLAN architecture and physical switch port assignments across the OPNsense edge gateway, Office 5-port Netgear switch, Core 24-port Aruba switch, and Desk 5-port Netgear switch.

## VLAN Table

| VLAN ID | Name | Subnet | Gateway | Policy Summary |
|---|---|---|---|---|
| **10** | Family Network | `192.168.10.0/24` | `192.168.10.1` | General household and Orbi Wi-Fi clients; selective allow rules to VLAN 30 |
| **20** | Private Network | `192.168.20.0/24` | `192.168.20.1` | Admin workstation and Firewalla WAN handoff |
| **30** | Host Network | `192.168.30.0/24` | `192.168.30.1` | Proxmox VE hypervisors (`PVE1`, `PVE3`–`PVE9`) and Ruckus AP (`AP1`) |
| **40** | DMZ Hosting | `192.168.40.0/24` | `192.168.40.1` | Public-facing application VMs; WAN DNAT + outbound internet only; inter-VLAN blocked |
| **50** | Test Network | `192.168.50.0/24` | `192.168.50.1` | Isolated lab and sandbox testing |
| **99** | Management | `192.168.99.0/24` | `192.168.99.1` | Dedicated infrastructure management (switches, PDU) |

---

## Switch Interconnect & Port Assignments

*Legend: `U` = Untagged (Access / Native VLAN), `T` = Tagged (802.1Q Trunk)*

### 1. Office Switch — Netgear 5-Port Managed (Upstream)

| Port | Connected Device | Mode | VLANs |
|---|---|---|---|
| `1` | Unused | — | Unpatched |
| `2` | Orbi Wi-Fi AP | Access | `10U` |
| `3` | Family Desktop PC | Access | `10U` |
| `4` | Downlink to Aruba 24-Port Core (`Port 24`) | Trunk | `10T, 20T, 30T, 40T, 50T, 99T` |
| `5` | Uplink to OPNsense Gateway (LAN) | Trunk | `10T, 20T, 30T, 40T, 50T, 99T` |

---

### 2. Core Switch — Aruba 24-Port Managed

| Port | Connected Device | Mode | VLANs |
|---|---|---|---|
| `3` | `PVE3` (Proxmox Host) | Access | `30U` |
| `4` | **`PVE4` (Proxmox Host + DMZ VM)** | **Hybrid** | **`30U` (Host Mgmt), `40T` (DMZ Guest)** |
| `5` | `PVE5` (Proxmox Host) | Access | `30U` |
| `6` | `PVE6` (Proxmox Host) | Access | `30U` |
| `7` | `PVE7` (Proxmox Host) | Access | `30U` |
| `8` | `PVE8` (Proxmox Host) | Access | `30U` |
| `9` | `PVE9` (Proxmox Host) | Access | `30U` |
| `14` | Ruckus AP (`AP1`) | Access | `30U` |
| `15` | Downlink to Desk Netgear Switch (`Port 5`) | Trunk | `10T, 20T, 30T, 40T, 50T, 99T` |
| `18` | Admin Workstation | Access | `20U` |
| `20` | Rack PDU | Access | `99U` |
| `24` | Uplink to Office Netgear Switch (`Port 4`) | Trunk | `10T, 20T, 30T, 40T, 50T, 99T` |
| `1–2, 10–13, 16–17, 19, 21–23` | Unused | — | Unpatched |

---

### 3. Desk Switch — Netgear 5-Port Managed (Downstream)

| Port | Connected Device | Mode | VLANs |
|---|---|---|---|
| `1` | `PVE1` (Proxmox Host) | Access | `30U` |
| `2`–`3` | Unused | — | Unpatched |
| `4` | Firewalla (WAN) → Eero Segment | Access | `20U` |
| `5` | Uplink to Aruba 24-Port Core (`Port 15`) | Trunk | `10T, 20T, 30T, 40T, 50T, 99T` |

---

## Design Notes

* **End-to-End 802.1Q Trunking:** All inter-switch links (`OPNsense → Office Netgear P5 → Office Netgear P4 → Aruba P24` and `Aruba P15 → Desk Netgear P5`) carry all six VLANs (`10, 20, 30, 40, 50, 99`) tagged for consistent segmentation across rooms.
* **Hybrid Trunking (`Aruba Port 4` → `PVE4`):** Passing `VLAN 30` untagged and `VLAN 40` tagged over a single physical NIC keeps the Proxmox hypervisor management interface on the Host Network while isolating public-facing DMZ workloads inside `VLAN 40` via a VLAN-aware Linux bridge (`vmbr0`).
* **Out-of-Band / Management Separation:** Power distribution (`Rack PDU` on `Aruba Port 20`) and switch management are isolated onto `VLAN 99`.
* **Secondary Isolated Segment:** The Firewalla appliance connects via `VLAN 20` on `Desk Netgear Port 4` and provides an isolated downstream NAT/Wi-Fi segment via Eero.
