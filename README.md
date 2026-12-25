# Secure Network Design: FunOlympic Games 2024

An academic project for CET333 Product Development, BSc (Hons) Network Systems Engineering (2024).
It is a network design simulated in Cisco Packet Tracer for a fictional multi-site sporting event with online broadcasting.

## Problem

Connect four sites (FunOlympic HQ, Stadium of Delight, Aquatics Palace and FunOlympic Village),
keep user groups separated, and protect the broadcast platform.

## Design

- Each site has access switches for its user groups, a site switch and a router.
- The site routers meet at a central switch, which reaches the cloud through a firewall.
- VLANs separate groups such as athletes, venue management, venue security and merchandise vendors.
- Private IP addressing, with a subnet for each group.
- A central broadcast server for live streaming.

## Open the simulation

Open `network-design.pkt` in Cisco Packet Tracer.

## Limitations and next steps

- This is a simulation and was not deployed on physical equipment.
- The central switch and single firewall are single points of failure. A redundant pair of each would be my next change.
- Broader testing under peak load and failure conditions is still needed.
