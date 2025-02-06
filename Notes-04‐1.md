# Campus and Enterprise: Network Design Layers

## What do we need to plan for when designing a network:

Physical equipment:
* Switches 
* Routers
* Servers for central services (DHCP, DNS…)
* Cabling
* Wireless

Equipment placement and connectivity

IP Addressing and subnet design

Network security and segmentation

## Equipment Placement

**Hierarchical Internetworking Model:**

Multi-tier architecture divides enterprise networks into three or for layers: 

Border (not in all architectures)
* Connect to Internet (Routing/Layer 3)

Core
* Dumb and Fast (Switching/Layer 2)

Distribution: 
* Smart! (Routing/Layer 3)

Access (or Edge) layer
* Wireless AP’s and Switches
* Access VLANs (Layer 2)


## Access (Edge) Layer

End-stations and servers connect to the enterprise at the access layer.

Access layer devices are usually commodity _switching platforms (aka switches and wireless access points)_

This layer is also called the _desktop layer_ because it focuses on connecting client nodes, such as workstations to the network.

Layer 2 Technology like VLANs


## Distribution Layer

The distribution layer is the _smart_ layer in the three-layer model.

_Routing, filtering (internal firewalling), and QoS_ policies are managed at the distribution layer. 

Distribution layer devices also often manage individual branch-office WAN connections. 

Typically handled by Multi-Layer switches (aka – switches that route)
So, _“Layer 3 switches”_ meaning that they can also deal with IP addresses


## Core Layer

The core network provides _high-speed, highly-redundant_ forwarding services to move packets _between distribution-layer_ devices in different regions of the network.

Core switches and routers are usually _the most powerful, in terms of raw forwarding power,_ in the enterprise;

Core network devices manage the highest-speed connections, such as 10, 40, or 100 gbps.

However, _they are typically pretty dumb - just switching (layer 2)_

Often don’t need much configuration - just links the distribution layers to each other - and to the Border

AKA – the _network backbone_

## Border Layer

Simply – the network devices that connect an enterprise network to the Internet

Routers, border firewall, border load balancers, border IPS and other security devices

Layer 3 and up


## Campus Example

![image](https://github.com/user-attachments/assets/178ffeb3-68f7-45b8-b5b6-f7c231146ad5)


# Device: Layer


<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-761026df-7fff-fcb1-caaa-9772ae00eb45">
Device | Examples | What connects to it | What does it connect to | Layer
-- | -- | -- | -- | --
End-Station | Laptop,Desktop,Printer, Server… | Nothing | Switches, Wireless APs | Access
Edge Switch | 48-port Ethernet for classroom | End-Stations | Distribution Switch | Access
Distribution Switch | Layer 2/3 (MLS) switch. Multiport with Fiber | All Edge Switches in a building - region | Core Switch | Distribution
Core Switch | High Speed-chassis-based switch. Lots of Fiber | Multiple Distribution switches and other Core switches | Other Core Switches (for redundancy), Border | Core
Border Devices | Border Router,Firewall, IPS | Core Switches | Internet | Border

</b><!--EndFragment-->










