# Subnetting Practice Lab

## Goal
To practise subnetting: given an IP address and a CIDR notation, calculate a network that fits a required number of users, then configure it on devices in Cisco Packet Tracer.

## What I practised
- Starting from different IP addresses and CIDR notations
- Designing a network for **20 users** each time
- Calculating, for each network:
  - Network ID
  - Broadcast address
  - Usable host range

## Calculations
| Starting IP / CIDR | Subnet mask | Network ID | Broadcast | Host range |
|---|---|---|---|---|
| 192.168.20.0/26 | 255.255.255.254 | 192.168.20.160 | 192.168.20.191 | 192.168.20.161 - 192.168.20.190 |
| 192.168.10.0/27 | 255.255.255.254 | 192.168.10.0 | 192.168.10.31 | 192.168.10.1 - 192.168.10.30 |

## Packet Tracer setup

- Tools: Cisco Packet Tracer
- Devices: 2 switches and 40 PCs (PC0 to PC39), each switch connected to 20 PCs

<img width="1920" height="1080" alt="toplology" src="https://github.com/user-attachments/assets/87093ecb-a4f3-4d80-b3e8-7326a4870cd9" />


## Steps
1. Calculated the network ID, broadcast address and host range.
2. Chose one network from my calculations.
3. Built the topology in Packet Tracer.
4. Manually assigned an IP address and subnet mask to each PC.
5. Tested connectivity by pinging from PC0 to PC1 (same switch) and from PC20 to PC21 (other switch) using the Command Prompt in Packet Tracer.

## Results
The pings worked. PCs on the same switch could reach each other, and PCs on different switches could reach each other too, with 0% packet loss.

Ping from PC0 to different PCs on the same switch:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f5665dfe-b996-43ab-ae59-6661f985d066" />

Ping from PC20 to different PCs on the other switch:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/49290205-d29e-40fc-92a6-1245c64f1ae1" />



## Files
- `first subnetting.pkt`: the Packet Tracer file (needs Cisco Packet Tracer to open)
