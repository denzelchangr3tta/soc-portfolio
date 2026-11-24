# Week 1: Networking Fundamentals

My notes for Week 1 of my SOC analyst roadmap. Covers the OSI and TCP/IP models, encapsulation, the three addresses, and my first hands-on network commands.

| | |
| --- | --- |
| **Phase** | 1, Foundations |
| **Week** | 1 of 12 |
| **Started** | Monday 23 November 2026 |
| **Deliverable due** | Saturday 28 November 2026, 23:59 |
| **Status** | In progress (Day 1 notes done) |

> **Privacy note:** this repo is public, so the last three bytes of every MAC address below are hidden (`xx`). The first three bytes only identify the manufacturer.

## Contents

1. [Objectives](#1-objectives)
2. [Why this matters in a SOC](#2-why-this-matters-in-a-soc)
3. [The OSI model](#3-the-osi-model)
4. [TCP/IP and encapsulation](#4-tcpip-and-encapsulation)
5. [Three addresses, three jobs](#5-three-addresses-three-jobs)
6. [Reading traffic like an analyst](#6-reading-traffic-like-an-analyst)
7. [Ports worth knowing](#7-ports-worth-knowing)
8. [Hands-on lab: my own network](#8-hands-on-lab-my-own-network)
9. [DHCP leases and why analysts care](#9-dhcp-leases-and-why-analysts-care)
10. [Investigation practice](#10-investigation-practice)
11. [Self test](#11-self-test)
12. [Questions I asked](#12-questions-i-asked)
13. [Lab setup troubleshooting log](#13-lab-setup-troubleshooting-log)
14. [Corrections log](#14-corrections-log)
15. [Quick reference](#15-quick-reference)

---

## 1. Objectives

- [x] Name the 7 OSI layers in order and give one protocol or device for each
- [x] Explain how the 4-layer TCP/IP model maps onto OSI
- [x] Describe encapsulation and name the unit of data at each layer
- [ ] Run 6 Windows network commands and explain every line they print (`ipconfig`, `tracert` and `arp` done, `ping`, `nslookup` and `netstat` still to do)
- [x] Say which layer an alert is about

## 2. Why this matters in a SOC

Every alert you will ever triage describes traffic or a device. Is it a web request, a name lookup, a scan of many ports, or a strange device on the local network? Knowing the layer tells you what the alert is about, what the attacker is trying, and what evidence you can pull next.

## 3. The OSI model

Seven layers describe what happens when two devices talk. Each layer has one job and hands its result to the layer next to it.

| Layer | Name | Data unit | Examples | What I see as an analyst |
| --- | --- | --- | --- | --- |
| 7 | Application | Data | HTTP, HTTPS, DNS, SMTP, FTP, SSH | Phishing URLs, web attacks, odd DNS lookups |
| 6 | Presentation | Data | TLS, encryption, encoding, compression | Encrypted traffic hides content, certificate oddities |
| 5 | Session | Data | Opening, keeping and closing a conversation | Session hijacking, sessions that never close |
| 4 | Transport | Segment (TCP) or datagram (UDP) | TCP, UDP, port numbers | Port scans, SYN floods, unusual ports |
| 3 | Network | Packet | IP, ICMP, routers | Bad IP reputation, ping sweeps, spoofed addresses |
| 2 | Data Link | Frame | Ethernet, Wi-Fi, MAC addresses, switches | Rogue devices, ARP spoofing |
| 1 | Physical | Bits | Cables, radio signals, network cards | Unplugged or newly plugged in devices |

**Memory tricks**

- Top down (7 to 1): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
- Bottom up (1 to 7): **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

TLS is often placed at layer 6, but textbooks differ, and ARP is usually described as sitting between layers 2 and 3. Learn the layers first, the edge cases later.

## 4. TCP/IP and encapsulation

The OSI model is a teaching tool. The internet runs on the 4-layer TCP/IP model. I need both, because job interviews use OSI words and real tools use TCP/IP words.

| TCP/IP layer | OSI layers | Examples |
| --- | --- | --- |
| Application | 5, 6 and 7 | HTTP, DNS, SMTP, SSH |
| Transport | 4 | TCP and UDP |
| Internet | 3 | IP and ICMP |
| Network access (link) | 1 and 2 | Ethernet and Wi-Fi |

**The idea is four jobs:**

1. Carry the data over the local wire or air
2. Route it between networks
3. Deliver it to the right program
4. Speak the program's language

### Encapsulation: wrapping the data on the way out

Each layer adds its own header, like putting a letter in an envelope, then putting that envelope in a bigger envelope. The receiver unwraps them in reverse (de-encapsulation).

```text
Layer 7  Data     [ DATA ]
Layer 4  Segment  [ TCP header | DATA ]
Layer 3  Packet   [ IP header | TCP header | DATA ]
Layer 2  Frame    [ Ethernet header | IP header | TCP header | DATA | Trailer ]
Layer 1  Bits     1010011101...  (the whole frame sent as 1s and 0s)
```

## 5. Three addresses, three jobs

| Address | Layer | What it identifies | Does it change on the way? |
| --- | --- | --- | --- |
| MAC | 2 | The network card, on the local network only | Yes, it is rewritten at every router hop |
| IP | 3 | The device, from the source all the way to the destination | Normally no (NAT can change it) |
| Port | 4 | The program or service on that device | No |

To find who talked to whom, an analyst reads **source IP, destination IP, destination port and time**. Those four facts appear in almost every firewall, proxy and SIEM log I will meet.

## 6. Reading traffic like an analyst

When I see an alert I ask: "which layer is this about?" Then I know where to look.

| Layer | What can go wrong | First question to ask |
| --- | --- | --- |
| 7 Application | A user visits a phishing site, or a web server is probed with malicious requests | Which URL or domain, and is it known to be bad? |
| 4 Transport | One host tries many ports, or many hosts on one port, which is a scan | Is this an approved scanner, or an unexpected one? |
| 3 Network | Traffic to or from an address with a bad reputation, or a sweep with ICMP pings | Who owns this IP, and has it talked to us before? |
| 2 Data Link | Two devices claim the same IP, or an unknown device joins the network | Does the MAC address match a device we know? |

**Encrypted traffic still talks.** Even when the content is hidden by HTTPS, I can still see the IP addresses, ports, domain names, timing and how much data moved. A lot of detection work uses exactly that.

**Normal first, then strange.** I can only spot abnormal traffic if I know what my own machine normally does. That is why the lab starts with my own laptop.

## 7. Ports worth knowing

| Port | Service | What it is |
| --- | --- | --- |
| 22 | SSH | Remote command line |
| 53 | DNS | Name lookups |
| 80 | HTTP | Web traffic **without** encryption |
| 443 | HTTPS | Web traffic **with** encryption |
| 445 | SMB | Windows file sharing |
| 3389 | RDP | Windows remote desktop |

## 8. Hands-on lab: my own network

All commands were run in Command Prompt on my Windows laptop. They only look at the network, they change nothing. VPN was off for the lab.

| Command | Layers | What it does |
| --- | --- | --- |
| `ipconfig /all` | 2 and 3 | Shows my network card settings: IPv4 address, mask, gateway, DNS, MAC, DHCP |
| `ping <gateway>` | 3 | Sends ICMP messages and times the reply. If the IP works but the name fails, the problem is DNS |
| `tracert google.com` | 3 | Lists every router (hop) between me and the destination |
| `nslookup google.com` | 7 (DNS) | Asks my DNS server for the IP address of a name |
| `arp -a` | 2 and 3 | My local table of IP addresses and their MAC addresses |
| `netstat -ano` | 4 | Lists live connections, their state and the process ID |

### My device

| Field | Value |
| --- | --- |
| IPv4 address | 10.10.10.238 |
| Subnet mask | 255.255.248.0 (/21) |
| Default gateway | 10.10.10.10 |
| DNS servers | 10.10.10.10, then 8.8.8.8 and 8.8.4.4 as backups |
| DHCP server | 10.10.10.10 (same device as the gateway) |
| My MAC address | B4-8C-9D-xx-xx-xx |
| Gateway's MAC (`arp -a`) | 48-A9-8A-xx-xx-xx |
| Hops to google.com | 10 (30 is only the maximum `tracert` tries) |
| Is hop 1 my gateway? | Yes |
| One ESTABLISHED connection | To do: `netstat -ano`, find a line on port 443, then match the PID |

### Reading `ipconfig /all`

My real connection is the **Wireless LAN adapter WiFi**. Every adapter marked "Media disconnected" is not in use (Ethernet port, Wi-Fi Direct virtual adapters, two VPN adapters).

| Line | Meaning | Layer |
| --- | --- | --- |
| Description: Wi-Fi 6 adapter | The Wi-Fi card in my laptop | 1 |
| Physical Address | The card's MAC address | 2 |
| DHCP Enabled: Yes | My address was handed out automatically | 3 |
| IPv4 Address: 10.10.10.238 | My private address on this network | 3 |
| Subnet Mask: 255.255.248.0 | Which part of the address is the network (a /21) | 3 |
| Default Gateway: 10.10.10.10 | The router my traffic leaves through | 3 |
| DHCP Server: 10.10.10.10 | The device that gave me the address | 7 |
| DNS Servers | Where my PC asks "what is the IP for this name?" | 7 |

A few extra points:

- The **VirtualBox Host-Only adapter** (192.168.56.1) is the private network between my PC and my VMs.
- A mask of 255.255.248.0 is a /21. My local network spans 10.10.8.0 to 10.10.15.255, and my gateway sits inside that range. (Subnetting is Tuesday's topic.)
- The 10.x.x.x address is **private**. My **public** address, the one websites see, is different and I do not publish it.

### Reading `tracert google.com`

Each line is a hop. The three times are the round trip for three test packets. `tracert` sends packets with a limit on how many routers they may pass (the TTL), and each router that hits the limit reports back. That is how the list is built.

| Hop | Name and address | What it is |
| --- | --- | --- |
| 1 | `router.lan` 10.10.10.10 | My own gateway |
| 2 | 10.124.255.254 | Private address, an internal router on the university network |
| 3 | 192.168.54.6 | Private address, another internal router |
| 4 | 10.108.16.1 | Private address, another internal router |
| 5 | `fxgate2.nmmu.ac.za` 192.96.15.254 | First public address, where traffic leaves the campus network |
| 6 | `...cpt3-pe1.net.tenet.ac.za` 155.232.1.193 | TENET, the research and education network connecting South African universities |
| 7 | `...isd1-pe1.net.tenet.ac.za` 155.232.1.149 | TENET again (latency jumps from 13 ms to 28 ms, so probably a longer distance) |
| 8 | `...isd1-pe1.net.tenet.ac.za` 155.232.128.70 | TENET again |
| 9 | 72.14.211.150 | Google's network, no name shown |
| 10 | `tzjnba-ad-in-f14.1e100.net` 192.178.54.46 | A Google server, the destination (`1e100.net` is Google's infrastructure domain) |

```text
My laptop -> router.lan -> 3 internal campus routers -> NMU edge gateway -> 3 TENET routers -> Google network -> Google server
```

- **No `*` lines.** Every router answered, so nothing was wrong.
- **What is `fxgate2.nmmu.ac.za`?** The domain `nmmu.ac.za` belongs to Nelson Mandela University (formerly Nelson Mandela Metropolitan University). "gate" in the name suggests a gateway, probably a router or firewall at the edge of the campus network, because it is the first hop with a public address. I do not know what the "fx" stands for.
- **City names in the hop names are guesses.** `cpt3` is probably Cape Town, `isd1` and `jnb` probably Johannesburg.

### Responsible capture

My internet runs through a university-managed network, so I follow the acceptable use policy. In Wireshark (week 2) I only capture my own traffic and I do not scan other devices.

## 9. DHCP leases and why analysts care

DHCP hands out IP addresses (and settings like the gateway and DNS servers) automatically, for a limited time called a **lease**.

- **Lease obtained** is when my laptop was given the address.
- **Lease expires** is when it must hand the address back, unless it renews.
- Renewal is automatic. I watched my lease expiry move later when my laptop renewed, so I kept the same address.
- If a lease is not renewed, the device loses the address and may get a different one later.

**Why this is useful in an analysis:** IP addresses on a network like mine change over time, so an alert that says "10.10.10.238 did something suspicious at 14:05" is not enough. I must ask which device had that IP at that moment.

1. Note the exact time of the alert
2. Check the DHCP lease logs to see who held the IP at that time
3. The log gives a MAC address
4. Match the MAC to a device in the asset list, which gives the owner
5. Now I can isolate the device and investigate

The time matters because the same IP may belong to a different device an hour earlier or later, and I could blame the wrong person. DHCP logs also show when an unknown MAC joined the network, which helps spot a rogue device.

**Habit:** IP plus timestamp, then lease log, then MAC, then device and owner.

## 10. Investigation practice

For each scenario I write down: which layer, what is probably happening, and what I check next. Answers are hidden below each one. I try first.

### Scenario A

A firewall log shows one internal computer sending connection requests to many addresses on the same network in a very short time.

```text
10.0.0.15 -> 10.0.0.1 to 10.0.0.254   TCP port 445   254 attempts in 30 seconds
```

<details>
<summary>Answer</summary>

Layer 4 (and 3). One host is sweeping a whole network on port 445, Windows file sharing. That looks like reconnaissance or worm-like behaviour. Next I check whether 10.0.0.15 is an approved scanner, then look at which process on that computer is making the connections.

</details>

### Scenario B

A user says "the internet is down", but they can reach other things on the network.

```text
ping 8.8.8.8        Reply from 8.8.8.8: time=18ms
ping google.com     Ping request could not find host google.com
```

<details>
<summary>Answer</summary>

DNS, which is the application layer. The connection works because the IP address answers, but names do not resolve. Next I check the DNS server in `ipconfig /all`, try another DNS server, and see whether DNS is reachable on port 53.

</details>

### Scenario C

On a user's PC, `arp -a` shows the gateway address listed twice with different MAC addresses.

```text
192.168.1.1   aa-bb-cc-11-22-33   dynamic
192.168.1.1   de-ad-be-ef-00-01   dynamic
```

<details>
<summary>Answer</summary>

Layers 2 and 3. Two devices are claiming the gateway's IP, which can mean ARP spoofing. Next I find the real gateway MAC from a trusted source, such as the router's label or admin page, and trace the other MAC to its switch port.

</details>

## 11. Self test

| Question | Answer |
| --- | --- |
| Name the seven OSI layers, from 7 down to 1 | Application, Presentation, Session, Transport, Network, Data Link, Physical |
| What is the data unit at layer 4 when using TCP? | A segment (UDP uses a datagram) |
| Which device works mainly at layer 2? | A switch |
| Which address is rewritten at every hop, the MAC or the IP? | The MAC. The IP stays the same from end to end, apart from NAT |
| Which TCP/IP layer covers OSI layers 5, 6 and 7? | The Application layer |
| Which port is normally used for HTTPS? | 443 |
| At which layer is a port scan mostly seen? | Layer 4, the Transport layer |
| What does `tracert` show? | The routers (hops) between my PC and the destination, and the time to each |
| What is encapsulation? | Each layer wraps the data in its own header (and a trailer at layer 2) as it moves down, so it can travel from point A to point B. The receiver unwraps it in reverse |
| Why is HTTPS traffic still useful to a SOC analyst? | I can still see IP addresses, ports, domain names, timing and data volume. MAC addresses are visible only on the local network |

## 12. Questions I asked

**What is my IP address?**
My private address on the local network is 10.10.10.238. My public address, the one websites see, is different and can be found by searching "what is my IP". I do not post it publicly.

**Are "lease obtained" and "lease expires" the amount of time I get to keep the address?**
Yes. Lease obtained is when I got the address, and lease expires is when it ends unless it is renewed. The gap between them is the lease time, and the DHCP server decides it. See section 9.

**How is that useful in an analysis?**
It turns an IP address into a real device and owner, as long as I also have the time of the alert. See section 9.

**What is `fxgate2.nmmu.ac.za`?**
The first public hop on my route to Google, the edge gateway of the Nelson Mandela University network. See section 8.

**I am in residence, not on campus. Is it still the university network?**
Yes. Residence internet at a university usually runs through the university's own network, so my traffic goes through its routers even though I am not on campus. The acceptable use policy still applies.

**What is the Host key in VirtualBox?**
Right Ctrl by default. Host + F toggles full screen, Host + P pauses the VM, and pressing Right Ctrl alone releases a trapped mouse.

## 13. Lab setup troubleshooting log

Real problems I hit while building my VM lab, with the cause and the fix.

| Problem | Cause | Fix |
| --- | --- | --- |
| Ubuntu showed `vmwgfx seems to be running on an unsupported hypervisor` on boot | Graphics controller mismatch in VirtualBox | In the VM settings, Display: set Graphics Controller to VBoxSVGA, Video Memory to 128 MB, 3D acceleration off. The warning about the "recommended" controller can be ignored |
| VM paused with `VERR_DISK_FULL` (`BLKCACHE_IOERR`) during install | My C: drive ran out of space | Free space (cleanup, move large files), resume the VM. The half-finished install had to be deleted and redone |
| VirtualBox would not open: `Failed to acquire the VirtualBox COM object`, `Document is empty` | `VirtualBox.xml` was left at 0 bytes when the disk filled while it was being written | Deleted the empty file and renamed the good backup copy to `VirtualBox.xml` |
| Installer crashed with "Something went wrong" | Same full disk during the install | Removed the VM with "Delete all files", then recreated it |

**Lessons**

- Keep at least 20 GB free on the drive that holds the VMs, and never let it fill up.
- A full disk can corrupt VirtualBox's own settings file, not just the VM.
- Take a snapshot after a clean install so mistakes can be undone.
- Keep the installer ISO until the VM is built, and ideally longer in case of a rebuild.

**Lab decisions**

- **Ubuntu** (not Kali) for Linux log work and as a Wazuh agent in weeks 6 and 7. Kali is only for generating attack traffic later, if needed.
- **Windows 11 Enterprise evaluation ISO** from Microsoft (a trial installer, not a ready-made VM), built in week 3.
- **VirtualBox 7.1.6** on an x64 laptop.

## 14. Corrections log

Things I got wrong at first, fixed here so I do not repeat them.

- Layer 6 is **Presentation**, not "Preparation".
- UDP's data unit is a **datagram** (TCP uses a segment).
- A port scan is mostly seen at **layer 4 (Transport)**, not the Data Link layer.
- Port 80 is HTTP **without** encryption. Only 443 is HTTPS.
- Port 445 is **SMB** (Windows file sharing).
- My route to google.com was **10 hops**. The 30 that `tracert` prints is only the maximum.
- DHCP does not only renew addresses. It **hands out** addresses and settings automatically, on a lease, and the device renews it.
- Spelling fixes: Transport, Session and Data Link layer headings, "SMB", and "analyse".

## 15. Quick reference

**Layers and data units**

| 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- |
| Application | Presentation | Session | Transport | Network | Data Link | Physical |
| Data | Data | Data | Segment or datagram | Packet | Frame | Bits |

**Addresses**

| MAC | IP | Port |
| --- | --- | --- |
| Layer 2, the network card, local only, rewritten each hop | Layer 3, the device, end to end | Layer 4, the program or service |

**Ports:** 22 SSH, 53 DNS, 80 HTTP, 443 HTTPS, 445 SMB, 3389 RDP.

**Commands:** `ipconfig /all`, `ping`, `tracert`, `nslookup`, `arp -a`, `netstat -ano`.

**Analyst habits**

- Ask "which layer is this alert about?"
- Read source IP, destination IP, destination port and time.
- For any IP in an alert: IP plus timestamp, then lease log, then MAC, then device and owner.
- Learn what normal looks like on my own machine first.

**Next up:** IP addressing and subnetting (Tuesday 24 November).
