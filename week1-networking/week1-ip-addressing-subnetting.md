# Week 1, Day 2: IP Addressing and Subnetting

My study notes on IPv4 addresses, binary, subnet masks, CIDR and subnetting by hand. Part of my SOC analyst (Level 1) roadmap, Phase 1: Foundations.

**Date:** 24 and 25 November 2026
**Method credit:** the lookup table method comes from Professor Messer's "seven second subnetting" video. I redrew the table myself.

## Contents

1. [Why this matters in a SOC](#1-why-this-matters-in-a-soc)
2. [IPv4 and binary](#2-ipv4-and-binary)
3. [Private, public and special addresses](#3-private-public-and-special-addresses)
4. [Subnet masks and CIDR](#4-subnet-masks-and-cidr)
5. [The four steps](#5-the-four-steps)
6. [Counting usable hosts](#6-counting-usable-hosts)
7. [Finding the prefix for a number of hosts](#7-finding-the-prefix-for-a-number-of-hosts)
8. [Worked examples](#8-worked-examples)
9. [Same network or not](#9-same-network-or-not)
10. [Mistakes I made and what fixed them](#10-mistakes-i-made-and-what-fixed-them)
11. [Quick reference](#11-quick-reference)

## 1. Why this matters in a SOC

Every alert has IP addresses in it. The address tells me what kind of device it is and which network it lives on.

| What I see in an alert | What the address tells me |
|---|---|
| Source is 10.x, 172.16 to 172.31 or 192.168 | Internal device. Find the owner with the DHCP lease log and the time. |
| A public address on either side | Outside traffic. Check its reputation and owner. |
| An internal device talking to another subnet | A boundary is being crossed. Is it allowed? |
| A 169.254.x.x address | DHCP failed for that device. Usually a fault, not an attack. |
| A rule like "block 10.10.8.0/21" | A firewall rule that covers 2,046 addresses at once. |

Networks are split into subnets on purpose (users, servers, guests). The boundaries are where I look for things that should not happen.

## 2. IPv4 and binary

An IPv4 address is 32 bits, written as four numbers from 0 to 255. Each number is one octet, made of 8 bits.

An octet is **one number made of 8 switches**. Each switch is a bit, either 1 (on) or 0 (off). The place values show what each switch is worth when it is on:

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---|---|---|---|---|---|---|

The value of the octet is the sum of the place values that are on. So 64 is **not** "64 bits" and not "64% on". It is the total I get from adding the worth of the switches that are on.

Examples:

| Number | Add up | Binary |
|---|---|---|
| 192 | 128 + 64 | `11000000` |
| 168 | 128 + 32 + 8 | `10101000` |
| 10 | 8 + 2 | `00001010` |
| 238 | 128 + 64 + 32 + 8 + 4 + 2 | `11101110` |
| 255 | all on | `11111111` |
| 0 | all off | `00000000` |

To convert a number to binary I go left to right and ask "does this place value fit in what is left?". For 77:

- 128 does not fit, so 0
- 64 fits, so 1, and 13 is left
- 32 and 16 do not fit, so 0 and 0
- 8 fits, so 1, and 5 is left
- 4 fits, so 1, and 1 is left
- 2 does not fit, so 0
- 1 fits, so 1

77 is `01001101`.

## 3. Private, public and special addresses

Three blocks are reserved for private networks and are never routed on the internet. Everything else that is not special is public.

| Block | Range | Typical use |
|---|---|---|
| 10.0.0.0/8 | 10.0.0.0 to 10.255.255.255 | Large organisations. My Wi-Fi address is here. |
| 172.16.0.0/12 | 172.16.0.0 to 172.31.255.255 | Medium networks |
| 192.168.0.0/16 | 192.168.0.0 to 192.168.255.255 | Home routers, small offices, VirtualBox host-only |

Special addresses:

| Address | Meaning |
|---|---|
| 127.0.0.1 | Loopback. A machine talking to itself. |
| 169.254.x.x | Self-assigned when DHCP failed. The device has no real address. |
| 0.0.0.0 | "This" or "any" address. Seen in routes and listening ports. |

## 4. Subnet masks and CIDR

The number after the slash says how many bits at the front of the address are the **network**. The rest are the **host**. I do not have to count bits. I use one lookup table.

| 1st octet | 2nd octet | 3rd octet | 4th octet | Mask value | Block size |
|---|---|---|---|---|---|
| /1 | /9 | /17 | /25 | 128 | 128 |
| /2 | /10 | /18 | /26 | 192 | 64 |
| /3 | /11 | /19 | /27 | 224 | 32 |
| /4 | /12 | /20 | /28 | 240 | 16 |
| /5 | /13 | /21 | /29 | 248 | 8 |
| /6 | /14 | /22 | /30 | 252 | 4 |
| /7 | /15 | /23 | /31 | 254 | 2 |
| /8 | /16 | /24 | /32 | 255 | 1 |

How to read it:

- The **column** tells me which octet matters.
- The **row** gives me the mask value and the block size.
- Row 8 (/8, /16, /24, /32) is special. The octet is fully network, so there is no block maths. The octets after it are 0 for the network and 255 for the broadcast.

The mask value is the worth of the network switches that are on. For example 240 is 128 + 64 + 32 + 16, so four switches are network and four are host. That is why the block size is 16.

A full subnet mask is written with 255 in every full network octet, then the mask value, then 0s. So /21 is 255.255.248.0.

## 5. The four steps

1. **Find the column.** That tells me the octet that matters. Octets before it stay the same. Octets after it become 0 for the network address.
2. **Read the row.** That gives the mask value and the block size.
3. **Count up by the block size** (0, block, 2 x block, and so on) until I pass the number in that octet. Step back one. That is the network number.
4. **Broadcast.** Take the next block start, minus 1. Octets after it become 255.

Then:

- First usable address = network + 1
- Last usable address = broadcast - 1

Rules I keep forgetting:

- Keep counting until the **next** block start is bigger than my number. Do not stop early.
- If the octet is in the last block, there is no next block. I pretend it starts at 256, so the broadcast is 255.
- The broadcast address is not usable. The last usable address is always one below it.

## 6. Counting usable hosts

**Usable hosts = 2 to the power of the host bits, minus 2.**

- Host bits = 32 minus the prefix.
- The minus 2 removes the network address and the broadcast address, because no device can use them.

| Prefix | Host bits | Addresses | Usable hosts |
|---|---|---|---|
| /24 | 8 | 256 | 254 |
| /27 | 5 | 32 | 30 |
| /26 | 6 | 64 | 62 |
| /28 | 4 | 16 | 14 |
| /22 | 10 | 1,024 | 1,022 |
| /21 | 11 | 2,048 | 2,046 |
| /20 | 12 | 4,096 | 4,094 |
| /19 | 13 | 8,192 | 8,190 |

Shortcut with the table:

- Fourth octet masks (/25 to /30): usable hosts = block size minus 2.
- Third octet masks (/17 to /24): addresses = block size x 256, then minus 2.

Special cases:

| Prefix | Host bits | Addresses | Notes |
|---|---|---|---|
| /30 | 2 | 4 | 2 usable. Common for links between two devices. |
| /31 | 1 | 2 | Both usable. Point to point links between routers. |
| /32 | 0 | 1 | Exactly one host. Used in firewall rules, for example "block 203.0.113.7/32". |

/32 does not hold a network and a broadcast address. It has no host bits, so it is one single address.

## 7. Finding the prefix for a number of hosts

This is the reverse question: what is the smallest subnet that fits N hosts?

1. Add 2 to N (room for the network and broadcast addresses).
2. Find the smallest power of 2 that is at least that number. The power is the number of host bits.
3. Prefix = 32 minus host bits.
4. Check that the next size down is too small.

| Host bits | 2 to the power |
|---|---|
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |
| 6 | 64 |
| 7 | 128 |
| 8 | 256 |
| 9 | 512 |
| 10 | 1,024 |

My solved ones:

| Hosts | Plus 2 | Power of 2 | Host bits | Prefix |
|---|---|---|---|---|
| 50 | 52 | 64 | 6 | /26 |
| 100 | 102 | 128 | 7 | /25 |
| 200 | 202 | 256 | 8 | /24 |

Edge case: 62 hosts fits exactly in a /26 (62 + 2 = 64). 63 hosts needs a /25, because 63 + 2 = 65 is over 64. One extra host pushes me up a whole size. Always add the 2 first.

## 8. Worked examples

### Example 1: 165.245.12.88/20 (from the video)

- Column: third octet (the 12)
- Row 4: mask 240, block size 16
- Count up by 16: 0, 16. The 12 is below 16, so step back to 0
- Network: **165.245.0.0**
- Broadcast: next block is 16, minus 1, so **165.245.15.255**
- Usable: 165.245.0.1 to 165.245.15.254 (4,094 hosts)

### Example 2: my own laptop, 10.10.10.238/21

- Column: third octet (the 10)
- Row 5: mask 248, block size 8
- Count up by 8: 0, 8, 16. 16 is too big, so step back to 8
- Network: **10.10.8.0**
- Broadcast: **10.10.15.255**
- Usable: 10.10.8.1 to 10.10.15.254 (2,046 hosts)
- My gateway 10.10.10.10 is inside that range, so it is on the same network.

### Practice problems I solved

| Address | Subnet mask | Block | Network | Broadcast | First usable | Last usable | Hosts |
|---|---|---|---|---|---|---|---|
| 192.168.3.200/26 | 255.255.255.192 | 64 | 192.168.3.192 | 192.168.3.255 | 192.168.3.193 | 192.168.3.254 | 62 |
| 10.30.100.77/19 | 255.255.224.0 | 32 | 10.30.96.0 | 10.30.127.255 | 10.30.96.1 | 10.30.127.254 | 8,190 |
| 172.20.50.200/21 | 255.255.248.0 | 8 | 172.20.48.0 | 172.20.55.255 | 172.20.48.1 | 172.20.55.254 | 2,046 |
| 192.168.7.45/28 | 255.255.255.240 | 16 | 192.168.7.32 | 192.168.7.47 | 192.168.7.33 | 192.168.7.46 | 14 |
| 10.5.200.9/22 | 255.255.252.0 | 4 | 10.5.200.0 | 10.5.203.255 | 10.5.200.1 | 10.5.203.254 | 1,022 |

Notes on these:

- 192.168.3.200/26: the number is in the last block (192), so the broadcast is 255.
- 10.5.200.9/22: 200 is exactly a multiple of 4, so the network is 10.5.200.0.

### Splitting one network into four

A /24 cut into four /26 subnets gives four blocks of 64:

| Subnet | Range |
|---|---|
| 192.168.1.0/26 | .0 to .63 |
| 192.168.1.64/26 | .64 to .127 |
| 192.168.1.128/26 | .128 to .191 |
| 192.168.1.192/26 | .192 to .255 |

This is how a company separates departments.

## 9. Same network or not

Two addresses are on the same subnet only if they give the **same network address**. If they do not, traffic has to go through the gateway (a router).

Example: is 10.10.16.5 on my network? My network is 10.10.8.0/21, which ends at 10.10.15.255. So no. Traffic to 10.10.16.5 would leave through my gateway, 10.10.10.10.

## 10. Mistakes I made and what fixed them

| Mistake | Fix |
|---|---|
| Called the subnet mask a "MAC address" | The MAC address is Layer 2 hardware. The subnet mask is a Layer 3 setting. |
| Wrote the broadcast address as the last usable address | Last usable is always broadcast minus 1. |
| Stopped the count-up too early (172.20.50.200 gave network 16) | Keep counting until the next block start is bigger than my number. |
| Misread a /21 as a /20 | Copy the prefix carefully. It changes every answer. |
| Typed 172.200.48.1 instead of 172.20.48.1 | Reread every address before sending. A typo points at a different network. |
| Thought 64 in an octet meant "64 bits" or "64% on" | It is the sum of the place values that are on. |
| Thought /32 holds only a network and a broadcast address | /32 has no host bits and is one single address. |

## 11. Quick reference

- 32 bits per address, 8 bits per octet, 4 octets.
- Place values: 128, 64, 32, 16, 8, 4, 2, 1.
- Private blocks: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.
- Network = largest block start not above my number, other octets after it are 0.
- Broadcast = next block start minus 1, other octets after it are 255.
- First usable = network + 1. Last usable = broadcast - 1.
- Usable hosts = 2^(32 minus prefix) minus 2.
- Smallest prefix for N hosts: add 2, pick the power of 2, 32 minus the host bits.
