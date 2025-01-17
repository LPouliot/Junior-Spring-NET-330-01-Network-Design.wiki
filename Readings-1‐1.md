# Week 1 - Required Reading

## From the textbook:

"Introduction to Computer Networks and Cybersecurity"

By: Chwan-Hwa Wu; J. David Irwin

https://learning-oreilly-com.cobalt.champlain.edu/library/view/introduction-to-computer/9781466572133/ 

## Chapter 10:

## Sections:

10.1 - 10.3

10.6

10.9.1 - 10.9.5

***

# The Network Layer

The learning goals for this chapter are as follows:

> Understand the role of the network layer in the protocol stack and the issues involved in connection-oriented and connectionless service
>
> Learn the elements, and their functions, in the Internet Protocol version 4 (IPv4) header
>
> Learn the function of the Type of Service field in the IPv4 header
>
> Understand the various portions and functions of the IPv4 address
>
> Learn the function of the Dynamic Host Configuration Protocol (DHCP) server and its relationship with the IP address, subnet mask, DNS server and default gateway
>
> Understand the differences between unicast and multicast routing
>
> Explore the details involved in routing between LANs
>
> Understand the mapping operation performed by the Network Address Translation/Network Address Port Translation (NAT/NAPT)
>
> Understand the protocols for dynamically opening holes with NAPT for application protocols
>
> Learn the diagnostic operation of the Internet Control Message Protocol (ICMP)
>
> Understand the salient operations of mobile IP

***

# 10.1 Network Layer Overview

## 10.1.1 The Need for Network and Link Layers

Why do we need both the network and link layers? 
* Performance 
* Security 
* Cost

The switch cost is affected by the size of memory required for the switch table, and the performance depends on the time needed to search the switch table. 

When there is only one layer, either Network or Link, the size of the switch or routing table must be large enough to contain every host in the Internet, which would render the cost prohibitively high, the table would never converge, and the search time would be forever.

When there is only a Link layer and no Network layer, broadcast storms impact performance and security. With a router and layer 2 switch, the network can be split into subnets and address all of these problems. Each layer 2 switch only handles the switching of a subnet and each router only handles the switching among subnets. In this case, the sizes of the layer 2 switch table and layer 3 routing table, as well as the associated search time, are in the usable range.

This separation of link and network layers also reduces the cost. “Divide and conquer” is the methodology for handling packet switching. In order to ensure that the size of the routing tables is reasonable, the routers are separated into two categories: interior gateway and exterior gateway. The former is inside a domain while the latter is outside. Interior gateway routing is performed by campus class routers, while exterior gateway routing is accomplished by carrier class routers

Use of the network layer:
![image](https://github.com/user-attachments/assets/d59b484f-9e1e-43ab-8564-cf12becf2a91)


## 10.1.2 Network Layer Functions

Datagram Routing in the Internet:
> Datagrams move hop-by-hop through routers from a source subnet to a destination subnet.
>
> Routers handle the bottom three layers of the protocol stack and process both IP and MAC addresses.
>
> Source hosts encapsulate transport layer segments into datagrams, which move up and down the protocol stack during transit.

Role of Hosts and Routers:
>
> Network layer protocols are implemented in both hosts and routers.
> Client OS (e.x., Windows XP/7) supports one NIC without routing/forwarding capabilities.
>
> Server OS (e.x., Windows Server 2008) can be configured to route/forward between multiple NICs.

Routing and Forwarding:
* Routing:
> Routers maintain routing tables, learning routes through algorithms and communication with other routers.
>
> Routing tables map destination subnet IPs to the next hop interface IPs.

* Forwarding:
> Routers or layer 3 switches direct packets from input to output ports based on the routing table.
>
> This process is akin to travelers planning trips and switching flights at airports.

Network Layer Services:
> Provides both connectionless (e.g., IP over Ethernet) and connection-oriented (e.g., ATM virtual circuits) services.
>
> ATM is used for Internet backbone connections and as leased circuits for ISP access links between subscriber and provider edge routers.









