# OPNsense Firewall Policy & DMZ Containment

This document summarizes the active stateful firewall policies enforced at the OPNsense edge gateway, along with the planned hardening roadmap for remaining internal segments. All rules are evaluated top-down (`first-match / quick`) with an implicit default-deny on every interface.

---

## 1. WAN Ingress & NAT (DNAT / Automatic SNAT)

* **Outbound NAT (SNAT):** Managed via OPNsense **Automatic Outbound NAT**, translating internal RFC1918 VLAN subnets to the WAN interface IP for internet egress.
* **Inbound Policy:** Default-deny all unsolicited WAN traffic except explicitly permitted VPN and DNAT service rules:

| Order | Type | Action | Protocol | Source | Destination | Target (Internal) | Port | Purpose |
|---|---|---|---|---|---|---|---|---|
| 1 | Filter | **Pass** | UDP | Any | `WAN Address` | `Firewall (Self)` | `51820` | WireGuard VPN remote administration ingress |
| 2 | **DNAT** | **Pass** | UDP | Any | `WAN Address` | `192.168.40.36` | `24642` | Inbound port forward to isolated VLAN 40 DMZ application VM |
| *Implicit* | Filter | **Block** | Any | Any | Any | — | Any | Default deny all other unsolicited WAN traffic |

---

## 2. VLAN 10 — Family Network (`192.168.10.0/24`) — *Enforced*

VLAN 10 follows a **least-privilege egress + RFC1918 containment** model: clients can reach the internet and explicitly whitelisted internal services, while lateral movement to other private subnets is blocked and logged.

| Order | Action | Protocol | Source | Destination | Port | Log | Purpose |
|---|---|---|---|---|---|---|---|
| 1 | **Pass** | TCP/UDP | `VLAN 10 Net` | `Firewall (Self)` | `53` | No | Local DNS resolution via OPNsense |
| 2 | **Block** | Any | `192.168.10.20` | `!RFC1918` | Any | No | Block IoT smart outlet (TP-Link) from outbound internet access |
| 3 | **Pass** | UDP | `VLAN 10 Client` | `192.168.40.36` | `24642` | No | Selective access to DMZ hosted application port |
| 4 | **Pass** | TCP | `VLAN 10 Client` | `192.168.40.36` | `8080` | **Yes** | Selective access to DMZ application management panel (AMP) |
| 5 | **Pass** | TCP | `VLAN 10 Net` | `192.168.30.14` | `1514–1515` | No | Wazuh agent enrollment and SIEM telemetry to VLAN 30 |
| 6 | **Pass** | ICMP | `VLAN 10 Net` | `VLAN 10 Gateway` | Echo Req | No | Allow Orbi AP gateway health-check ping |
| 7 | **Block** | Any | `VLAN 10 Net` | `RFC1918` Alias | Any | **Yes** | Block all other inter-VLAN / private-subnet lateral movement |
| 8 | **Pass** | Any | `VLAN 10 Net` | Any | Any | No | Allow outbound WAN/internet access |

---

## 3. VLAN 40 — DMZ Hosting (`192.168.40.0/24`) — *Containment Model*

Public-facing application VMs hosted on `PVE4` (tagged `VLAN 40`) are isolated from the rest of the network to contain blast radius in the event of an external compromise:

* **Inbound:** Permitted only on explicitly DNAT'd application ports from WAN and whitelisted internal admin/client ports.
* **Lateral Movement:** Blocked to all `RFC1918` internal subnets (`VLAN 10, 20, 30, 50, 99`).
* **Outbound:** Permitted to WAN for OS updates, package repos, and external service dependencies.

---

## 4. Isolated Segment (`opt9`) — *Enforced*

| Order | Action | Protocol | Source | Destination | Port | Purpose |
|---|---|---|---|---|---|---|
| 1 | **Pass** | TCP/UDP | Any | `Firewall (Self)` | `53` | Local DNS resolution |
| 2 | **Pass** | TCP/UDP | Any | Any | `67` | DHCP lease assignment |
| 3 | **Block** | Any | Any | Any | Any | Full isolation (no inter-VLAN or WAN egress) |

---

## 5. Planned Hardening Roadmap

The remaining internal VLANs currently use baseline allow rules during lab expansion and are scheduled for least-privilege lockdown:

* **VLAN 20 (Private / Admin):** Retain management access to `VLAN 30`, `VLAN 40`, and `VLAN 99`; restrict unnecessary protocols.
* **VLAN 30 (Proxmox Hosts):** Restrict egress to required updates, cluster corosync/management ports, and Wazuh SIEM; block initiation into `VLAN 10` and `VLAN 20`.
* **VLAN 50 (Test Network):** Enforce full `RFC1918` block (matching VLAN 10's containment pattern) for isolated malware/sandbox testing.
* **VLAN 99 (Management):** Block all outbound internet access and restrict inbound WebUI/SSH access exclusively to `VLAN 20` (Admin Workstation) and `WireGuard VPN`.
