# Week 1, Day 3: Ports, TCP, UDP and the Handshake

My study notes on ports, TCP versus UDP, the three-way handshake and how to read connections like a SOC analyst. I also captured my own handshake and DNS lookup in Wireshark. Part of my SOC analyst (Level 1) roadmap, Phase 1: Foundations.

**Date:** 25 and 26 November 2026

> Privacy note: this repo is public. My MAC address and my public IP address are not shown. The IP addresses below are private (10.x) or public servers I connected to.

## Contents

1. [Objectives](#1-objectives)
2. [Ports](#2-ports)
3. [Ports worth knowing](#3-ports-worth-knowing)
4. [TCP and UDP](#4-tcp-and-udp)
5. [The three-way handshake](#5-the-three-way-handshake)
6. [Reading connections like an analyst](#6-reading-connections-like-an-analyst)
7. [Lab: my own connections](#7-lab-my-own-connections)
8. [Lab sheet](#8-lab-sheet)
9. [Mistakes I made and what fixed them](#9-mistakes-i-made-and-what-fixed-them)
10. [Quick reference](#10-quick-reference)

## 1. Objectives

- Explain what a port is in plain words.
- Tell TCP from UDP and name two protocols for each.
- Draw SYN, SYN-ACK, ACK and say what each means.
- Read a line of `netstat -ano`.
- Say what a port scan looks like in a log.

## 2. Ports

An IP address finds the **device**. A port finds the **program** on that device. Think of a block of flats: the IP address is the street address and the port is the flat number.

My laptop runs many programs that use the network at the same time: a browser, Teams, Windows Update. Each connection gets its own port number so the replies land in the right program.

Port facts:

- A port is a number from 0 to 65535 (16 bits).
- A **server** listens on a fixed, well known port, for example 443 for HTTPS.
- A **client** uses a random high port for each connection, for example 51734.

The three ranges:

| Range | Name | Used for |
|---|---|---|
| 0 to 1023 | Well known | Standard services like 22, 80 and 443 |
| 1024 to 49151 | Registered | Applications, such as databases (3306) |
| 49152 to 65535 | Dynamic | The client picks one from here for each connection |

### A socket and a connection

An IP address plus a port is a **socket**. A connection is identified by four things, and these are exactly what I read in a log:

```
10.10.10.238:51734  to  142.250.185.78:443
```

Source IP, source port (random), destination IP, destination port (the service). Plus the protocol, TCP or UDP.

## 3. Ports worth knowing

| Port | Service | Protocol | Note for a SOC |
|---|---|---|---|
| 22 | SSH | TCP | Remote command line. Brute force target. |
| 23 | Telnet | TCP | Remote access with no encryption. Should not be used. |
| 53 | DNS | UDP (mostly), TCP | Name lookups |
| 67, 68 | DHCP | UDP | Server 67, client 68 |
| 80 | HTTP | TCP | Web, no encryption |
| 135 | RPC Endpoint Mapper | TCP | Helps Windows clients find which dynamic ports RPC and DCOM services use. Seen on my own laptop. |
| 443 | HTTPS | TCP | Web with encryption |
| 445 | SMB | TCP | Windows file sharing. Often abused. |
| 3389 | RDP | TCP | Windows remote desktop. Often attacked. |

## 4. TCP and UDP

Both live at Layer 4 and both use ports. They differ in how careful they are.

- **TCP is the phone call.** You call, the other person answers, you talk, and you can tell if the line dropped. Nothing is assumed. Every part is confirmed.
- **UDP is the postcard.** You post it and move on. No answer, no confirmation. It is fast and light, but if it gets lost, nobody tells you.

| Feature | TCP | UDP |
|---|---|---|
| Connection | Set up first with a handshake | None, just send |
| Reliable? | Yes. Lost data is sent again. | No guarantee |
| Order | Data arrives in order | Can arrive out of order |
| Speed and overhead | Slower, more overhead | Faster, less overhead |
| Data unit name | Segment | Datagram |
| Used by | Web, SSH, email, RDP, SMB | DNS lookups, DHCP, NTP, video calls, streaming |

Which one, and why:

| Situation | Pick | Reason |
|---|---|---|
| Loading a web page | TCP | Missing pieces would break the page |
| A DNS lookup | UDP | One small question and one small answer. Fast. |
| A video call | UDP | A late packet is useless anyway, so there is no point waiting for it |
| Copying a file over SMB | TCP | Every byte must arrive |

**Careful:** DNS is mostly UDP port 53, but it switches to TCP port 53 for large answers and zone transfers. A lot of DNS over TCP, or very large DNS traffic, is worth a second look.

## 5. The three-way handshake

Before TCP sends any real data, both sides agree to talk. It takes three packets: **SYN, SYN-ACK, ACK**.

| Client | Direction | Server (a website, port 443) |
|---|---|---|
| SYN | to the server | I want to connect. Here is my starting number. |
| SYN-ACK | to the client | Got it. I agree, and here is my starting number. |
| ACK | to the server | Got yours too. We are connected. |

Memory trick: "Hello? (SYN) Hello, I hear you (SYN-ACK) Good, I hear you too (ACK)."

Flags I will see in logs:

| Flag | Meaning |
|---|---|
| SYN | Start a connection |
| ACK | I received it |
| FIN | I am finished, close politely |
| RST | Reset. Refuse or kill the connection now. |
| PSH | Pass this data on now |
| URG | Urgent data (rarely used) |

### Closing the connection

A polite close uses FIN and ACK in each direction. A sudden close uses a single **RST**. Seeing many RSTs usually means the other side is refusing connections, for example because the port is closed.

## 6. Reading connections like an analyst

One line of `netstat -ano`, then the program from its PID:

```
netstat -ano
tasklist | findstr <PID>
```

```
TCP   10.10.10.238:63855   35.186.224.26:443   ESTABLISHED   4660
```

That gives: protocol, local address and port, remote address and port, state, and the PID. PID 4660 is **Spotify.exe**.

Connection states I will see:

| State | Meaning |
|---|---|
| LISTENING | A program is waiting for connections on this port |
| SYN_SENT | This machine sent a SYN and is waiting for the reply |
| ESTABLISHED | The handshake is done and the connection is open |
| TIME_WAIT | Closed recently, the system is waiting a short time to tidy up |
| CLOSE_WAIT | The other side closed. This machine has not closed yet. |

UDP lines have no state, because UDP has no connection.

What attacks look like at this layer:

| Pattern in the logs | What it is | First question |
|---|---|---|
| One source sends SYNs to many ports on one host | Port scan | Is this an approved scanner? |
| One source sends SYNs to one port on many hosts | Sweep for one service (for example 3389) | Who owns the source address? |
| A huge number of SYNs, handshakes never finish | SYN flood (a denial of service) | Many sources or one? Is the server still up? |
| A machine is LISTENING on an unusual port | Maybe a backdoor, maybe a developer tool | Which program owns the PID? |

How a scan reads: the reply tells the story.

| Reply | Meaning |
|---|---|
| SYN-ACK back | Port is **open**. A service is listening. |
| RST back | Port is **closed**. Nothing is listening. |
| No reply | Port is **filtered**. A firewall is probably dropping it. |

## 7. Lab: my own connections

### Established connections and listeners (my own laptop)

```
TCP   10.10.10.238:63855   35.186.224.26:443   ESTABLISHED   4660
TCP   10.10.10.238:52702   34.160.81.0:443     ESTABLISHED   4660
TCP   0.0.0.0:135          0.0.0.0:0           LISTENING
TCP   0.0.0.0:445          0.0.0.0:0           LISTENING
```

- Both ESTABLISHED lines belong to PID 4660, which is **Spotify.exe**, talking to servers on port 443 (HTTPS).
- Port 135 is the Microsoft RPC Endpoint Mapper. Port 445 is SMB, Windows file sharing. Both are normal on a Windows laptop, but they are exactly the ports attackers like, so it is good to know they are open.
- The address `0.0.0.0` means "any address", so these programs listen on every network interface.

### Testing a TCP connection

```
Test-NetConnection google.com -Port 443
```

This performs a TCP connection. `TcpTestSucceeded` said **True**.

### My own handshake in Wireshark

I captured only my own laptop on Wi-Fi (promiscuous mode off) and filtered with:

```
ip.addr == 192.178.54.46 && tcp
```

| No. | Time | From | To | Info |
|---|---|---|---|---|
| 6527 | 49.016930 | 10.10.10.238 | 192.178.54.46 | 58749 to 443 **[SYN]** Seq=0 |
| 6528 | 49.046530 | 192.178.54.46 | 10.10.10.238 | 443 to 58749 **[SYN, ACK]** Seq=0 Ack=1 |
| 6529 | 49.046638 | 10.10.10.238 | 192.178.54.46 | 58749 to 443 **[ACK]** Seq=1 Ack=1 |
| 6530 | 49.049259 | 10.10.10.238 | 192.178.54.46 | **[FIN, ACK]** Seq=1 Ack=1 |
| 6531 | 49.054357 | 192.178.54.46 | 10.10.10.238 | **[ACK]** Seq=1 Ack=2 |
| 6532 | 49.079311 | 192.178.54.46 | 10.10.10.238 | **[FIN, ACK]** Seq=1 Ack=2 |
| 6533 | 49.079369 | 10.10.10.238 | 192.178.54.46 | **[ACK]** Seq=2 Ack=2 |

What I learned from it:

- Packets 6527 to 6529 are the three-way handshake. Packets 6530 to 6533 are the polite close with FIN and ACK in each direction.
- `Len=0` in every packet, because `Test-NetConnection` only tests the connection and sends no data.
- Seq=0 and Ack=1 are **relative** numbers. Wireshark counts from 0 to keep them readable. The real numbers are large and random.
- My source port **58749** is a high dynamic port. The server port is **443** (HTTPS).
- The SYN went at 49.0169 and the SYN-ACK came back at 49.0465, about **30 ms**. That is roughly the round trip time to the server.

### My own DNS lookup in Wireshark

Filter: `dns`. Then `nslookup google.com` in Command Prompt.

| What I saw | Detail |
|---|---|
| Protocol and server port | **UDP**, port **53** |
| My source port (packet 504) | **54928** |
| Server | 10.10.10.10 (my gateway, which is also my DNS server) |
| First query | A **PTR** query: nslookup asked for the name of the DNS server 10.10.10.10 |
| Then | An **A** query (IPv4 address) and an **AAAA** query (IPv6 address) for google.com |

DNS is one question and one answer with no handshake, which is why it uses UDP.

One thing worth noting: later in the capture my laptop sent a lookup for a `login.microsoft` address **twice**, once to my normal DNS server 10.10.10.10 and once straight to **8.8.8.8** (Google's public DNS). On my own laptop this is probably Windows or an app, so it is harmless. But in a company, a device sending DNS to an outside resolver instead of the approved internal one is a pattern analysts look at.

## 8. Lab sheet

| Item | My answer |
|---|---|
| ESTABLISHED line: local port | 63855 (10.10.10.238:63855) |
| Remote IP and port | 35.186.224.26:443 |
| Program for that PID | Spotify.exe (PID 4660) |
| TcpTestSucceeded | True |
| Handshake packet 1 flags | SYN |
| Handshake packet 2 flags | SYN, ACK |
| Handshake packet 3 flags | ACK |
| My source port | 58749 |
| DNS: protocol and server port | UDP, port 53 |
| DNS source port | 54928 |

## 9. Mistakes I made and what fixed them

| Mistake | Fix |
|---|---|
| Wrote DNS as port 54 in the ports table | DNS is port **53**. |
| Wrote SSH as "Random command line" | SSH is a **remote** command line. |
| Typed the Wireshark filter `tcp.flags.syn = 1` | Wireshark needs a double `==`. A single `=` turned the filter bar red. |
| Left the placeholder `SERVER-IP` in the filter | Replace it with a real server IP from my own capture. |
| Had the attack table rows out of order | Each pattern needs its own "what it is" and "first question". |
| Several spelling slips (replay, lone, het) | Reread every note once before committing. |

## 10. Quick reference

- A port finds the program. A port is 0 to 65535. Servers use fixed ports, clients use random high ones.
- TCP is a phone call (handshake, reliable, ordered). UDP is a postcard (no connection, fast, no guarantee).
- Handshake: **SYN, SYN-ACK, ACK**. Close: **FIN, ACK** in each direction, or a single **RST**.
- netstat states: LISTENING, SYN_SENT, ESTABLISHED, TIME_WAIT, CLOSE_WAIT.
- Scan replies: SYN-ACK is open, RST is closed, no reply is filtered.
- A connection is identified by source IP, source port, destination IP, destination port and the protocol.
- Wireshark filters: `tcp.flags.syn == 1`, `ip.addr == x.x.x.x && tcp`, `dns`.
