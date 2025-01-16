#  Week 1 Notes | IP Addressing Review

## Sending a Letter vs. Sending a Packet

### Letter

**Look up recipient address**
* `Phone Book? Other Directory?`
* `Get zip code and street address`

**Put in addressed envelope**
* `Write recipient and return address on envelope`

**Put letter in mailbox**

**Mail carrier picks letter up**
* `Takes letter to local post office`

**Post Office sorts and sends to next PO facility**
* `Uses zip code`

**How does PO know where to send next?**
* `Postal Service has “routing lists”`

**Ends up at local PO of recipient**

**Mail Carrier delivers to recipient**
* `Uses street address`

=
### Network Data

**Look up recipient address**
* `Domain Name System (DNS)`
* `Convert Hostname to IP address`

**Add “headers” to data (encapsulate)**
* `Prepend bits for recipient and sender IP address to data`

**Send packet to network interface controller (NIC)**

**Transmits onto network**
* `Sent to local router (aka Default Gateway)`

**Router sends packet to next router**
* `Uses Network part of IP address`

**How does router know where to send next?**
* `“Routing table” of IP networks`

**Ends up at local router of recipient**

**Router and switches send to recipient**
* `Uses Host part of IP address and MAC address`

## OSI Model

Open Systems Interconnection (OSI) is a network protocol framework that uses 7 layers

The 7 layers define the different stages that data must go through to travel from one device to another over a network

![image](https://github.com/user-attachments/assets/2b456c95-eedc-4b19-b977-2a84233abff1)

![image](https://github.com/user-attachments/assets/f67f8e53-2714-4a87-8ffa-95fc4fc117cb)

## OSI Model – Letter Analogy

Application Layer (Layer 7)
* Network: The data that the computer is sending/receiving
> “I would like to view the webpage [www.google.com](http://www.google.com/)”

* Letter: The body of the letter
> “To whom it may concern, I would like to commend your organization for the excellent service I received….”

Presentation Layer (Layer 6)
* Network: Compression, encryption, other encoding
* Letter: Is it in code, abbreviated (texting?)

Session Layer (Layer 5)
* Network: Session set up and teardown
* Letter: Tracking Number

Transport Layer (4)
* Network: Port numbers tell receiver what application the data is for
> Port 80 – HTTP web traffic
>
> Port 25 – SMTP e-mail
>
> Port 22 - SSH

* Letter: Internal routing info on envelope
> Suite 36
>
> Dept. C9

Network Layer (3)
* Network: IP addresses of sender and receiver
* Letter: Street address and zip code of sender and receiver

Data Link Layer (2)
* Network: Defines how the packets get onto the media
> When is it safe to send – prevent collisions
>
> Is the recipient ready to receive
* Letter: How do you get it to the postal service?
> Carrier pick up from your mailbox
>
> Take it to Post Office
>
> Drop it in mailbox

Physical Layer (1)
* Network: Physically send the bits over media
> Copper wires
>
> Fiber optic
>
> Radio waves
* Letter: What service to use
> USPS
>
> UPS
>
> FedEx

## Network Addressing

**3 components to a computers network address**

1. Network ID: First part of IP Address
* Think ZIP Code

1. Host ID: Second part of IP Addres
* Think street address

1. MAC Address: Unique to every network adapter
* Also like a street address


## Network Addressing: IP Address

32-bit number

Typically displayed as four 8-bit numbers with dots in between 
* called dotted decimal notation
* Each 8-bit number is called an octet

Binary IP Address:
* 10000001101010100001001011011100

Translated to dotted decimal:
* 129.170.18.220

IP Address includes both the Network ID (zip code) **and** Host ID (street address)

Net ID is always at the beginning

Tricky bit:
* IP address is always 32 bits but…
* Net ID can be different lengths – anywhere from 8 to 30 bits.
* Host ID is whatever is left over
* Subnet Mask – defines how many bits are in the Net ID















