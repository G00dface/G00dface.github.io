# [TEMPLATE — DRAFT] Packet Tracer Lab: `<Lab Title>`

> **Draft Template:** Copy this file to `labs/packet-tracer/<lab-slug>.md`, fill in your real details, and remove this notice before linking it from the homepage.

[← Back to Portfolio](/)

| Field | Details |
| :--- | :--- |
| **Status** | Draft / Template |
| **Topic / Focus** | `<e.g., Inter-VLAN Routing, OSPF, ACLs, DHCP>` |
| **Packet Tracer Version** | `<e.g., 8.2.x>` |
| **Date** | `<YYYY-MM-DD>` |
| **Project File (`.pkt`)** | `[Download .pkt](../../assets/pkt/<lab-slug>.pkt)` *(upload file to `assets/pkt/`)* |

---

## Objective & Topology Overview

Briefly describe what the topology demonstrates, the design requirements, and any constraints.

<!-- Optional: upload a topology screenshot to assets/img/<lab-slug>-topology.png and uncomment below:
![Topology Diagram](../../assets/img/<lab-slug>-topology.png)
-->

---

## VLAN & IP Addressing Table

| Device / VLAN | Interface / Name | IP Address / Mask | Default Gateway | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `VLAN <ID>` | `<Name>` | `<Subnet/CIDR>` | `<Gateway IP>` | `<Purpose>` |
| `<Router/Switch>` | `<G0/0/1>` | `<IP / Mask>` | `N/A` | `<Trunk / Uplink>` |
| `<PC/Host>` | `NIC` | `<IP / Mask or DHCP>` | `<Gateway IP>` | `<Assigned VLAN>` |

---

## Key CLI Commands

### Switch Configuration

```text
! Paste key switch commands here (VLANs, trunks, access ports, port security, SSH, etc.)
```

### Router Configuration

```text
! Paste key router commands here (subinterfaces, routing protocols, ACLs, NAT, etc.)
```

---

## Verification Commands & Outputs

- [ ] `<e.g., show vlan brief>`
- [ ] `<e.g., show interfaces trunk>`
- [ ] `<e.g., show ip route>`
- [ ] `<e.g., End-to-end ping / traceroute across VLANs or subnets>`

```text
! Paste trimmed, sanitized CLI verification output here
```

---

## Notes & Lessons Learned

* `<Issue encountered or design tradeoff>`
* `<What you would improve or test next>`
