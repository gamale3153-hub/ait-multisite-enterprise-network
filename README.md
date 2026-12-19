# AIT Multi-Site Enterprise Network

A Cisco Packet Tracer simulation connecting a Dubai headquarters and an Abu Dhabi branch. The project brings departmental networks, shared services and a simulated WAN into one layered topology that can be explored device by device.

## Project at a glance

- **Two locations** — Dubai headquarters and the Abu Dhabi branch each have their own local network.
- **Layered design** — Edge routers connect the sites, Layer 3 cores route between VLANs and access switches connect floor devices.
- **Logical segmentation** — Departments and infrastructure services use separate VLANs and address ranges.
- **IPv4 and IPv6** — The addressing plan gives each site a recognizable block and each active VLAN its own subnet or prefix.
- **Shared services** — The lab includes DHCP, DNS, time synchronization, event logging and simulated external connectivity.

## Topology

```mermaid
flowchart LR
  subgraph Dubai[Dubai headquarters]
    D1[Access switches] --> D2[Layer 3 core] --> D3[Edge router]
  end
  subgraph Abu[Abu Dhabi branch]
    A3[Edge router] --> A2[Layer 3 core] --> A1[Access switches]
  end
  D3 --- W[Simulated WAN] --- A3
```

The access layer connects computers, phones, printers, wireless clients and other endpoints. The core provides local VLAN gateways. Traffic between locations follows the routed WAN path through the edge devices.

## Addressing plan

| Location | IPv4 block | VLAN range | IPv6 site prefix |
| --- | --- | --- | --- |
| Dubai | `10.10.0.0/16` | 100 series | `2001:DB8:10::/48` |
| Abu Dhabi | `10.20.0.0/16` | 200 series | `2001:DB8:20::/48` |

Active VLANs use individual IPv4 subnets and IPv6 prefixes. The site numbering makes it easier to identify where a device belongs as you move through the topology.

## Explore the simulation

1. Open `ait-multisite-enterprise-network.pkt` in Cisco Packet Tracer.
2. Locate the Dubai and Abu Dhabi sections and follow the links between access switches, cores and edge routers.
3. Select a client to view its addressing information, then compare it with the site plan.
4. Use Simulation mode to follow a packet through the model and observe the path between local and remote destinations.

## Project file

| File | Purpose |
| --- | --- |
| `ait-multisite-enterprise-network.pkt` | Packet Tracer topology and device configuration. |

## Simulation scope

This lab model illustrates enterprise network structure and traffic flow. The IPv6 documentation prefixes and external test addresses are reserved for simulation and are not live Internet allocations.
