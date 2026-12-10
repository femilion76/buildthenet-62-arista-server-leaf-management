# Arista EOS Out-of-Band Management in a Management VRF

_Level: intermediate — Network Security & Firewalls — Arista EOS · Out-of-Band Management · VRFs · Device Hardening · Credential Hardening_

**Status: In progress.** A work-in-progress snapshot; the project is not complete.

Snapshot taken 2026-12-10. Built in a simulation — no physical or production equipment was involved.

## Scenario

An audit at Tessera Cloud found that LEAF-01, an Arista server leaf, has its Management1 port in the same routing table as production traffic, a guessable enable password and only a shared admin login. Fix all three: rename the switch to the standard, put Management1 in a management VRF on the OOB network (172.16.100.0/24, where the NOC jump host sits), set a proper enable password and create a named admin account.

### Why it matters

Out-of-band management is only out-of-band if it has its own routing table. In the default VRF, the management subnet is a connected route that production traffic can be routed into, and a default route out of Management1 would attract data-plane traffic too. A management VRF keeps the two apart, which is why EOS and most data-centre designs use one.

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | Rename the switch ARISTA-LEAF-01 and set an enable password of at least 10 characters that is not a vendor default. | Passed | Sandbox check |
| 2 | Create VRF MGMT and put Management1 in it with 172.16.100.10/24. | Not yet passing | Sandbox check |
| 3 | Prove the separation: NOC-JUMP reaches 172.16.100.10, the default routing table has no route to 172.16.100.0/24, and VRF MGMT does. | Not yet passing | Sandbox check |
| 4 | Create the named admin account netops with privilege 15, stored as a secret rather than a plain password. | Not yet passing | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| ARISTA-LEAF-01 | Ethernet1 | 10.20.0.1/24 | 255.255.255.0 | routed |  |
| NOC-JUMP | Eth0 | 172.16.100.50/24 | 255.255.255.0 | VLAN 1 | 172.16.100.1 |
| APP-SRV | Eth0 | 10.20.0.10/24 | 255.255.255.0 | VLAN 1 | 10.20.0.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [ARISTA-LEAF-01](configs/ARISTA-LEAF-01.txt)
- [OOB-SW](configs/OOB-SW.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/projects/proj-62-arista-server-leaf-management)
