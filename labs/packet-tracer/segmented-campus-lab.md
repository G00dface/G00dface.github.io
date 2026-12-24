# Packet Tracer Lab: Segmented Small-Office Campus

[← Back to Portfolio](/)

| Field | Details |
| :--- | :--- |
| **Status** | Completed |
| **Topic / Focus** | Inter-VLAN Routing (ROAS), 802.1Q Trunking, DHCP, ACL Isolation, L2/SSHv2 Hardening |
| **Packet Tracer Version** | 9.2.0 |
| **Date** | 2026-12-21 |
| **Project File (`.pkt`)** | [Download .pkt](/assets/segmented-campus-lab.pkt) |

---

## Objective & Topology Overview

Design, configure, and harden a segmented small-office campus network using Cisco Catalyst 9200L switches (`SW1`, `SW2`) and a `PT8200` router (`R1`). The topology separates Staff, Guest, and Management traffic into dedicated VLANs with Router-on-a-Stick inter-VLAN routing, dynamic DHCP addressing for user subnets, SSHv2-only management, Layer 2 port security, and an extended ACL isolating Guest hosts from internal Staff and Management networks.

![Segmented Small-Office Campus Topology](/assets/segmented-campus-lab-topology.png)

---

## VLAN & IP Addressing Table

| Device / VLAN | Interface / Name | IP Address / Mask | Default Gateway | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `VLAN 10` | `Staff` | `192.168.10.0/24` | `192.168.10.1` | DHCP via `R1` (`.1`-`.10` excluded) |
| `VLAN 20` | `Guest` | `192.168.20.0/24` | `192.168.20.1` | DHCP via `R1` (`.1`-`.10` excluded); isolated via ACL |
| `VLAN 99` | `Management` | `192.168.99.0/24` | `192.168.99.1` | Static only (SVIs & Admin PC) |
| `VLAN 1000` | `Native` | `N/A` | `N/A` | Dedicated unused Native VLAN on 802.1Q trunks |
| `VLAN 999` | `Blackhole` | `N/A` | `N/A` | Unused access ports shut down & parked here |
| `R1` (`PT8200`) | `Gi0/0/0.10`, `.20`, `.99`, `.1000` | `.1` in each VLAN `/24` | `N/A` | Router-on-a-Stick uplink to `SW1` `Gi1/0/1` |
| `SW1` (`C9200L`) | `VLAN 99` (SVI) | `192.168.99.11/24` | `192.168.99.1` | SSHv2 management interface |
| `SW2` (`C9200L`) | `VLAN 99` (SVI) | `192.168.99.12/24` | `192.168.99.1` | SSHv2 management interface |
| `PC-Admin` | `FastEthernet0` | `192.168.99.10/24` | `192.168.99.1` | Static IP on `VLAN 99` (`SW1 Gi1/0/24`) |
| `PC-Staff-1 / 2` | `FastEthernet0` | `DHCP` (`.10.11`-`.12`) | `192.168.10.1` | `VLAN 10` (`SW1/SW2 Gi1/0/10`) |
| `PC-Guest-1 / 2` | `FastEthernet0` | `DHCP` (`.20.11`-`.12`) | `192.168.20.1` | `VLAN 20` (`SW1/SW2 Gi1/0/20`) |

---

## Key CLI Commands

### Switch Configuration (`SW1` Representative Hardening & Switching)

```text
! --- SSHv2 & Local Authentication ---
no ip domain lookup
service password-encryption
banner motd # Authorized Access Only - SW1 #
ip domain name g00dface.local
username admin algorithm-type scrypt secret <REDACTED>
enable algorithm-type scrypt secret <REDACTED>
crypto key generate rsa general-keys modulus 2048
ip ssh version 2

line console 0
  login local
  exec-timeout 5 0
  logging synchronous
line vty 0 15
  login local
  transport input ssh
  exec-timeout 5 0

! --- 802.1Q Trunks (R1 & SW2) ---
interface range gigabitethernet 1/0/1 - 2
  switchport mode trunk
  switchport trunk native vlan 1000
  switchport trunk allowed vlan 10,20,99
  switchport nonegotiate

! --- Access Port Hardening (Example: Staff Port) ---
interface gigabitethernet 1/0/10
  switchport mode access
  switchport access vlan 10
  switchport port-security
  switchport port-security maximum 2
  switchport port-security mac-address sticky
  switchport port-security violation restrict
  spanning-tree portfast
  spanning-tree bpduguard enable

! --- Park & Shut Down Unused Ports ---
interface range gigabitethernet 1/0/3 - 9, gigabitethernet 1/0/11 - 19, gigabitethernet 1/0/21 - 23
  switchport mode access
  switchport access vlan 999
  shutdown
```

### Router Configuration (`R1` ROAS, DHCP & Guest Isolation ACL)

```text
! --- Subinterfaces ---
interface gigabitethernet 0/0/0
  no ip address
  no shutdown
interface gigabitethernet 0/0/0.10
  encapsulation dot1q 10
  ip address 192.168.10.1 255.255.255.0
interface gigabitethernet 0/0/0.20
  encapsulation dot1q 20
  ip address 192.168.20.1 255.255.255.0
  ip access-group GUEST_ISOLATION in
interface gigabitethernet 0/0/0.99
  encapsulation dot1q 99
  ip address 192.168.99.1 255.255.255.0
interface gigabitethernet 0/0/0.1000
  encapsulation dot1q 1000 native

! --- DHCP Pools ---
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool STAFF_POOL
  network 192.168.10.0 255.255.255.0
  default-router 192.168.10.1
  dns-server 8.8.8.8
ip dhcp pool GUEST_POOL
  network 192.168.20.0 255.255.255.0
  default-router 192.168.20.1
  dns-server 8.8.8.8

! --- Guest Isolation ACL ---
ip access-list extended GUEST_ISOLATION
  deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
  deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
  permit ip any any
```

---

## Verification Commands & Outputs

- [x] `show vlan brief` (VLANs 10, 20, 99, 999, 1000 active; unused copper ports parked in VLAN 999)
- [x] `show interfaces trunk` (802.1Q trunks active on `Gi1/0/1-2` with Native VLAN 1000 and allowed VLANs 10, 20, 99)
- [x] `show port-security` (Sticky MACs learned on active access ports in `Restrict` mode)
- [x] `show ip interface brief` & `show ip dhcp binding` (All subinterfaces `up/up` and 4 DHCP leases issued)
- [x] `show access-lists` & SSHv2 tests (Admin SSH verified to `SW1`, `SW2`, and `R1`; Guest pings to Staff & Management denied)

```text
SW1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig1/0/1    on           802.1q         trunking      1000
Gig1/0/2    on           802.1q         trunking      1000

Port        Vlans allowed on trunk
Gig1/0/1    10,20,99
Gig1/0/2    10,20,99

SW1#show port-security
Secure Port MaxSecureAddr CurrentAddr SecurityViolation Security Action
               (Count)       (Count)        (Count)
---------------------------------------------------------------------------
Gig1/0/10       2             1              0           Restrict
Gig1/0/20       2             1              0           Restrict
Gig1/0/24       2             1              0           Restrict

R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   unassigned      YES unset  up                    up
GigabitEthernet0/0/0.10 192.168.10.1   YES manual up                    up
GigabitEthernet0/0/0.20 192.168.20.1   YES manual up                    up
GigabitEthernet0/0/0.99 192.168.99.1   YES manual up                    up
GigabitEthernet0/0/0.1000 unassigned   YES unset  up                    up

R1#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.11    0001.64E8.0D86          --                      Automatic
192.168.10.12    0002.4AE8.6321          --                      Automatic
192.168.20.11    00D0.BA8D.0106          --                      Automatic
192.168.20.12    0030.A3E8.DE76          --                      Automatic

R1#show access-lists
Extended IP access list GUEST_ISOLATION
    10 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 (4 match(es))
    20 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255 (4 match(es))
    30 permit ip any any (8 match(es))
```

---

## Notes & Lessons Learned

* **Stopping Guest Traffic at the Door:** Applying the `GUEST_ISOLATION` ACL *inbound* on `Gi0/0/0.20` drops unauthorized pings or scans to Staff and Management before the router even bothers making a forwarding decision. Guests still get internet access via the `permit ip any any` at the end, without ever being able to poke around internal subnets or switch SVIs.
* **Port Security Without the Help Desk Headaches:** I went with `violation restrict` and a max of 2 sticky MACs instead of the default `shutdown` mode. In a real office, err-disabling a port every time someone plugs in a personal laptop or swaps a desk phone just buries the help desk in tickets. `restrict` drops the rogue frames and logs the event while keeping the port alive for the legitimate user.
* **Getting Everything Off VLAN 1:** Leaving default VLAN 1 active on trunks and unused ports is an easy win for an attacker. Moving management to VLAN 99, setting an unused native VLAN (1000) with `nonegotiate`, and parking every unused copper port in a shut-down blackhole VLAN (999) means nobody can just walk into an empty office, plug into a wall jack, and land on the corporate network.
* **Single Point of Failure Trade-off:** Router-on-a-Stick keeps hardware costs down for a small office, but that single `Gi0/0/0` uplink to `SW1` is both a bottleneck and a single point of failure. In production, the next step would be replacing ROAS with Layer 3 switching (SVIs on a core switch) or adding an EtherChannel/HSRP pair.
* **IOS XE Syntax Differences:** The Catalyst 9200L (`C9200L-24T-4G-E`) in Packet Tracer 9.2.0 uses space-separated IOS XE commands (`no ip domain lookup` and `ip domain name`) rather than the hyphenated legacy IOS syntax, and requires `crypto key generate rsa general-keys modulus 2048` to generate 2048-bit keys cleanly.
* **Local Authentication Validation:** Using `login local` with hashed `secret` credentials on both Console and VTY lines eliminates weak Type 7 line passwords and enforces SSHv2-only remote management across all devices.
