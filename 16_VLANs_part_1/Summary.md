# Lab 16: VLANs Part 1

* **Source Material**: Jeremy's IT Lab (CCNA Day16)
* **Objective**: Setup a VLAN to prevent broadcast pings from reaching the entire network and instead stay within each VLAN.

## Topology Overview

A fully functioning subnet system network of 3 LANs inside seperate VLANs (Engineering [10], HR [20], Sales [30]).

### VLAN-setup:
* **Media configuration**: Each interface is connected using a straight through copper twisted cable since we connect PC - Switch - Router.
* **IPv4 address**: We use private IPv4 addresses to connect the devices, a range of 64 hosts have already been preassigned for us, 
                    so no need to calculate the network bits.
* **VLAN setup**: VLAN configuration is setup inside the switch, while only the default gateway setup is necessary inside the router to setup a VLAN.
* **Naming**: Naming a VLAN is a quick and easy way to make each connection more meaningful and easier to understand.

## Verification Notes & Observations
  - >show vlan brief: is a quick command to see which interface is connected to which VLAN
  - Observation: Initially all switchports are assigned to the default VLAN 1.
  - >interface range "interface-type" n/n: can be useful when manually configuring several interfaces that require the same configuration such as VLAN. 

* Verified solution:
  >ping "broadcast-address": the last address of the subnet/network is the broadcast address, which broadcasts a packet to all devices 
                              connected to the same network. When having a VLAN, we seperate the network to several smaller virtual networks, 
                              so that only the devices connected to the same virtual network recieves the packet.
