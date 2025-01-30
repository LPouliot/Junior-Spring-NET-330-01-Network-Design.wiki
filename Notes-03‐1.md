# Dynamic Host Configuration Protocol (DHCP)

## What is DHCP?

How does a computer receive an IP address?

Statically:
* Manually entered by the administrator 

Dynamically:
* Automatically assigned by the network 

DHCP:
* **is used to automatically assign an IP address to a host**
* May include a lot more network information too

Key information that we need:
* IP Address
* Subnet Mask
* Default Gateway/Router
* DNS Server Address

## How does DHCP Work

The client (computer) has no idea what network it's even on

So it sends out a broadcast asking for help

If a **DHCP server** hears this broadcast, it will respond with an IP address that the client can use.

The DCHP employs a connectionless service model of UDP

It is implemented with two **known** UDP port numbers:
* Server port: _67_
* Client port: _68_

DHCP has two primary Operation Phases:
* **Initialization:** Client requests, reviews, receives, and confirms an IP address
* **Renewal:** Client asks to renew its "lease" of the IP address

## DHCP Header

Key Fields:
* Operation Code: Indicates if this is a request or a reply

* Hardware Type: Type of HW address

* Hardware Length: Length of HW address

* Transaction ID: Random number used to pair requests and replies (since UDP is connectionless)

* Client IP Address: Eventual client IP

* Your IP Address: Offered client IP

* Server IP Address: IP of DHCP server

* Gateway IP Address: Default gateway IP

* Client Hardware Address: Client's MAC


![image](https://github.com/user-attachments/assets/4dfb59d1-e575-4c85-bb35-e22db9664853)


## DHCP Initialization

**DORA: Four-step process**

1. Discover: Client attempts to discover a DHCP server

1. Offer: IP lease offer from server to client

1. Request: Client requests to use the IP lease sent by the server

1. Acknowledgement: Server sends acknowledgement to client that the lease was accepted. 


## DHCP Renewal

**DHCP Renewal:** Process for client to request continued use(renewal) of its lease.
* By default, this begins **50%** of the way through the current IP lease.
* The client sends DHCP Request packets directly to the server.
* If the server respond with a DHCP Acknowledgement, the IP lease is renewed and its time clock restarts.
* _The amount of time is up to you_ 

![image](https://github.com/user-attachments/assets/33a2bc0f-fabe-4be9-945a-687397047e3b)









