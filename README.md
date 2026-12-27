# Cisco Packet Tracer Labs

Two networking labs built and tested in **Cisco Packet Tracer**. Each lab has the working `.pkt` file and a short report with the design, configuration and test results.

> University course labs (ECE5306, Selected Topics in Networks), November and December 2026.

## Lab 1: VLANs, trunking, STP and inter-VLAN routing

[`01-vlan-stp-inter-vlan-routing`](01-vlan-stp-inter-vlan-routing) · [Report](01-vlan-stp-inter-vlan-routing/report.pdf)

A campus network with three departments (Computer Science, Electrical Engineering, Business Administration) on two switches and one router.

- Three VLANs (10, 20, 30), each with its own /24 network
- 802.1Q trunks and router-on-a-stick for routing between VLANs
- Two parallel links between the switches, with STP blocking one of them

| Test | Result |
|---|---|
| Same VLAN across the two switches | 4 of 4 replies, TTL 128 |
| Between VLANs, through the router | 3 of 4 replies, TTL 127 (the first is lost while ARP resolves) |
| Active link shut down | 5 pings lost, then STP opened the second link |

## Lab 2: Gateway redundancy with HSRP

[`02-hsrp-gateway-redundancy`](02-hsrp-gateway-redundancy) · [Report](02-hsrp-gateway-redundancy/report.pdf) · [Screenshots](02-hsrp-gateway-redundancy/screenshots.pdf)

Two routers share one virtual gateway, so the PCs stay connected when a router fails.

| Device | Address | Role |
|---|---|---|
| R1 | 192.168.1.2 | Active (priority 150, preempt) |
| R2 | 192.168.1.3 | Standby (priority 100) |
| Virtual router | 192.168.1.1 | Gateway used by the PCs |

| Test | Result |
|---|---|
| R1 interface shut down | R2 became active and 1 of 4 pings was lost |
| PC settings after the failure | No change: same gateway IP and same virtual MAC |
| R1 returns | R1 became active again because of `preempt` |

## How to open the labs

Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) 9.0.1 or newer, open the `.pkt` file, and wait until the links are green.

A larger project that uses all of these ideas together is in [enterprise-campus-network](https://github.com/asser16/enterprise-campus-network).

## Author

**Asser Abdelsamad**, Computer Engineering student, Arab Academy for Science, Technology & Maritime Transport (AAST), Alexandria.

**Credits:** Claude (Anthropic) helped with the configuration and the reports.
