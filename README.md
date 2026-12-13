# Multi-Block Campus Network Design & OSPF Simulation

An enterprise multi-block campus network architecture designed and simulated in **Cisco Packet Tracer**, connecting Academic Blocks (C & D) and Administrative Blocks (A & B) via Cisco ISR 4331 routers and single-area OSPF.

## Video Walkthrough
- **Full Technical Walkthrough (YouTube):** https://youtu.be/o2XlhHNMows?si=OfZrQ3HPxyQZ7w7Q

## Network Topology
![Campus Network Topology](topology.png)

## Architecture Highlights
- **Core Routing:** 4x Cisco ISR 4331 routers using Layer 3 `NIM-ES2-4` switch modules and dedicated transit VLANs (`97–99`).
- **Dynamic Routing:** Single-area **OSPF (Area 0)** over `/30` point-to-point serial/Ethernet backbone links with Cisco Express Forwarding (CEF).
- **Subnetting & Host Allocation:** 12 isolated `/24` subnets following a standardized addressing convention:
  - `.1` — Default Gateway
  - `.2` — HOD / Department Head (Static)
  - `.3 – .6` — Faculty & Staff (Static)
  - `.11 – .18` — Labs & Classrooms (DHCP)
- **Verification:** End-to-end ICMP ping, traceroute validation, DHCP lease assignment, and OSPF neighbor convergence across all four blocks.

## Verification Screenshots
### OSPF Routing & Convergence
![OSPF Verification](ospf-routes.png)

### DHCP & Connectivity Testing
![Connectivity Verification](dhcp-test.png)

## How to Run
1. Download the `.pkt` file from this repository.
2. Open it in **Cisco Packet Tracer** (v8.2 or later recommended).
3. Wait ~30 seconds (or click **Fast Forward Time**) for OSPF adjacencies and spanning-tree ports to converge.
