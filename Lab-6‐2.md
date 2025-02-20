# Lab 6-2 NAT Configuration - PAT

## NAT Configuration - PAT (Port Address Translation):

In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT.

For this lab,  we are going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

## Lab Topology

Use [NAT-PAT-Lab-2.pkt](https://champlain.instructure.com/courses/2409362/files/339507139?wrap=1)[ Download NAT-PAT-Lab-2.pkt]
(https://champlain.instructure.com/courses/2409362/files/339507139/download?download_frd=1) as starter file.

In this example our internal network is using the 192.168.0.0 network and we have one public ip addresses to use- 30.0.0.120.

Router1  is going to be the NAT device

![image](https://github.com/user-attachments/assets/ed7a5ad4-18fa-4d6c-89da-c183a97c7ce9)

## Configure Router Interfaces

On Router 1: FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8
```
Router>enable

Router#configure terminal

Router(config)#hostname R1

R1(config)#interface fastethernet 0/0

R1(config-if)#ip address 192.168.0.1 255.255.255.0

R1(config-if)#no shutdown

R1(config-if)#exit

R1(config)#interface serial 0/0/0

R1(config-if)#ip address 30.0.0.1 255.0.0.0

R1(config-if)#no shutdown

R1(config-if)#exit
```


On Router 2: FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8
```
Router>enable

Router#configure terminal

Router(config)#hostname R2

R2(config)#interface fastethernet 0/0

R2(config-if)#ip address 20.0.0.1 255.0.0.0

R2(config-if)#no shutdown

R2(config-if)#exit

R2(config)#interface serial 0/0/0

R2(config-if)#ip address 30.0.0.2 255.0.0.0

R2(config-if)#no shutdown

R2(config-if)#exit
```

## Configure Routing

On Router 1: Set the Default Route (or Gateway of Last Resort) to Router 2

```
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

At this point, there should be no connectivity between the PC's and the external networks/server. Ping will fail to 20.0.0.2












