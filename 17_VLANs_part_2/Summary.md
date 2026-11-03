# Lab 17: VLANs Part 2

* **Source Material**: Jeremy's IT Lab (CCNA Day17)
* **Objective**: Setup a VLAN with trunking to reduce number of interfaces used, optimizing physical space.

## Topology Overview

A fully functioning subnet system network of 3 LANs inside seperate VLANs (Engineering [10], HR [20], Sales [30]).

### VLAN-setup:
* **VLAN setup**: Unlike previous lab, this time we use 2 switches, allowing trunking between each switch to allow certain traffic to be sent between each other.
* **sub interfaces**: sub interfaces of the router are used to reduce the amount of interfaces used for communicating between each VLAN.

## Verification Notes & Observations
  - >show interface trunk: confirms trunk status and active VLAN filtering
    >show vlan brief: confirms the vlan configuration between switch and PC
    >show ip interface trunk: confirms sub interface status
    >show ip route: Shows which connected routes are active

* Verified solution:
  >ping "ip-address": Confirms proper connection between devices.

## Extra
>switchport trunk native vlan "number": Allows for configuring port for untagged packets.
I set native vlan to 1001 between both switches so any untagged packages don't get lost.
