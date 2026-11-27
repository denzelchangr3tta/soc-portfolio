# Week 1, Day 4: DNS, DHCP and ARP

My study notes on DNS, DHCP and ARP: how a laptop gets an address, finds the gateway and turns a name into an IP, and what a SOC analyst looks for in each. Includes my own lab results. Part of my SOC analyst (Level 1) roadmap, Phase 1: Foundations.

**Date:** 26 November 2026

> Privacy note: this repo is public. My MAC address and my public IP address are not shown, and the gateway's MAC address is partly hidden (`aa-bb-cc-xx-xx-xx` style). I did not commit my raw captures, because they contain other people's devices.

## Contents

1. [Objectives](#1-objectives)
2. [Keep it simple](#2-keep-it-simple)
3. [DNS: names to addresses](#3-dns-names-to-addresses)
4. [DNS through a SOC lens](#4-dns-through-a-soc-lens)
5. [DNS over HTTPS (DoH)](#5-dns-over-https-doh)
6. [DHCP: getting an address](#6-dhcp-getting-an-address)
7. [ARP: finding the MAC](#7-arp-finding-the-mac)
8. [What happens when I open google.com](#8-what-happens-when-i-open-googlecom)
9. [Lab: my own DHCP, ARP and DNS](#9-lab-my-own-dhcp-arp-and-dns)
10. [Mistakes I made and what fixed them](#10-mistakes-i-made-and-what-fixed-them)
11. [Quick reference](#11-quick-reference)

## 1. Objectives

- Explain what DNS does and name four record types.
- Say the four DHCP steps (DORA) and what a lease holds.
- Explain how ARP finds a MAC address.
- Say what DNS tunnelling, a rogue DHCP server and ARP spoofing look like.
- Put DHCP, ARP, DNS and TCP in order for one web visit.

Rule for today: do **not** run `ipconfig /release`. It cuts my connection. `ipconfig /renew` is optional.

## 2. Keep it simple

Three questions run the whole day:

| Protocol | The question it answers |
|---|---|
| DHCP | **"What is my address?"** |
| ARP | **"Who has this IP on my network?"** |
| DNS | **"What is the IP for this name?"** |

## 3. DNS: names to addresses

People remember names like google.com. Computers need IP addresses. DNS is like a phone book that turns one into the other. It uses port 53, mostly UDP.

### What happens when I look up a name

| # | Step | Plain words |
|---|---|---|
| 1 | My own cache | "Have I looked this up recently?" If yes, done. |
| 2 | My DNS server (resolver) | My laptop asks it. On my Wi-Fi this is 10.10.10.10. |
| 3 | Root servers | The resolver asks "who handles .com?" |
| 4 | TLD servers | They say "ask the servers for google.com". |
| 5 | Authoritative servers | They hold the real answer: the IP address. |
| 6 | Answer and cache | The resolver gives me the answer and remembers it for the TTL (time to live). |

### Record types worth knowing

| Record | What it holds | Example use |
|---|---|---|
| A | An IPv4 address for a name | google.com to 142.x.x.x |
| AAAA | An IPv6 address for a name | Same name, newer address type |
| CNAME | An alias that points to another name | www.example.com to example.com |
| MX | The mail server for a domain | Where email for @gmail.com goes |
| NS | The name servers for a domain | Who is authoritative |
| PTR | A name for an IP address (reverse lookup) | What nslookup did first in my capture |
| TXT | Free text | Email security records. Also abused for data hiding. |

### Answer codes

- **NOERROR:** answered.
- **NXDOMAIN:** that name does not exist. Lots of NXDOMAIN from one device is worth a look.

### DNS uses UDP, not a handshake

DNS normally uses **UDP port 53**: no handshake, one question and one answer, and the client simply asks again if the packet is lost. It uses **TCP port 53** only for big answers and zone transfers.

## 4. DNS through a SOC lens

Almost everything a device does starts with a DNS lookup, so DNS logs show where a device tried to go, even when the traffic itself is encrypted.

| What I see | What it could mean | What I ask |
|---|---|---|
| Hundreds of queries per minute to one domain, with long random-looking names like `x7k2q9m1...example` | DNS tunnelling: data hidden inside DNS names | Which device is sending those? Is that domain known to anyone? |
| A device sending DNS straight to an outside resolver such as 8.8.8.8 | Bypassing the approved DNS server, so filtering and logging is skipped | Is it an app or a user? Is that allowed here? |
| Many NXDOMAIN answers in a short time | Malware guessing names (a domain generation algorithm), or a broken program | Which program is on that device? |
| Lots of TXT queries or very large DNS answers | Possible data hiding or exfiltration | How big and how often? |
| A lookup for a brand new or odd-looking domain right before a connection | A phishing link or command and control | Who owns the domain and how old is it? |
| DNS over TCP port 53 in large amounts | Zone transfer or tunnelling | Is the source a DNS server? |

### Commands I used

| Command | What it does |
|---|---|
| `nslookup google.com` | Asks my DNS server for the A record. Shows which server answered. |
| `nslookup -type=MX gmail.com` | Asks for the mail servers of a domain. |
| `ipconfig /displaydns` | Shows the DNS names my laptop has cached. Needs an **Administrator** Command Prompt. |
| `ipconfig /flushdns` | Clears my own DNS cache. Also needs Administrator. |

## 5. DNS over HTTPS (DoH)

DoH sends DNS lookups inside encrypted HTTPS on port 443, so they do not show up in port 53 logs and can bypass the network's DNS server. It is good for privacy, but a SOC must watch for it.

- Normal DNS: a plain UDP packet on port 53 that the network can see, log and filter.
- DoH: the same question inside an HTTPS connection to a DNS service on the internet, which looks like normal web traffic.
- Why a SOC cares: DNS filtering can be skipped, and malware can use it to hide where it connects.

## 6. DHCP: getting an address

A new device has no IP address. DHCP gives it one, plus everything else it needs to work: mask, gateway and DNS server. It runs over UDP: the server listens on **port 67** and the client uses **port 68**.

### DORA

| My PC (port 68) | Direction | DHCP server (port 67) |
|---|---|---|
| **D**iscover | to the server | "Is there a DHCP server? I need an address." Sent as a broadcast. |
| **O**ffer | to my PC | "You can have 10.10.10.238 for a while." |
| **R**equest | to the server | "Yes please, I accept the address." |
| **A**CK | to my PC | "Confirmed. Here are the details and the lease time." |

What the server hands out:

- An IP address and the subnet mask
- The default gateway
- The DNS server
- The lease time: how long I may keep the address

### The lease

| When | What happens |
|---|---|
| Lease obtained | I got the address |
| Halfway through the lease (50%) | The laptop asks the same server to renew |
| About 87.5% through | If that failed, it asks any DHCP server |
| Lease expires | The address is given up, and the server may give it to another device |

I saw Lease Obtained and Lease Expires in my `ipconfig /all` on Day 1.

### Why a SOC cares

An alert gives an IP and a time. The DHCP log says which MAC held that IP at that moment. The MAC leads to the device and the owner.

### Rogue DHCP server

A second device (like a home router plugged in) answers DISCOVER with a wrong gateway or DNS and silently redirects traffic.

## 7. ARP: finding the MAC

On a local network, frames are delivered by MAC address, not IP. ARP is how a device finds the MAC that goes with an IP address on its own subnet.

| My laptop | Direction | Gateway |
|---|---|---|
| ARP request | to everyone (broadcast) | "Who has 10.10.10.10? Tell 10.10.10.238." |
| ARP reply | back to me only | "10.10.10.10 is at aa-bb-cc-dd-ee-ff." |

Key facts:

- ARP lives between Layer 2 and Layer 3: it links an IP address to a MAC address.
- The request goes to the broadcast MAC `ff-ff-ff-ff-ff-ff`, so everyone on the subnet hears it.
- The answers are stored in the ARP cache for a short time. I see it with `arp -a`.
- ARP only works **inside one subnet**. For a device outside (like google.com) my laptop does ARP for the gateway, then hands the packet to it.

**Day 2 meets Day 4:** my laptop decides "same subnet or not" with the subnet mask. Same subnet means ARP for the target. Different subnet means ARP for the gateway. My network 10.10.8.0/21 runs from 10.10.8.0 to 10.10.15.255, so 10.10.16.5 would go through the gateway.

### ARP spoofing (poisoning)

An attacker on the same subnet sends fake ARP replies saying "the gateway's IP is at my MAC". Victims then send traffic to the attacker, who passes it on and reads it. This is a man in the middle attack, and it is a Layer 2 attack.

| What I might see | What it means |
|---|---|
| The gateway's MAC address changes | Something else is answering for the gateway |
| Two different IP addresses with the same MAC in the ARP table | One device claiming several identities |
| Many unrequested ARP replies in a short time | Possible poisoning |
| Two devices claiming the same IP | An address conflict or an impersonation. Day 1 question: does the MAC match a known device? |

## 8. What happens when I open google.com

| # | Step | What happens | Protocol |
|---|---|---|---|
| 1 | Get an address | The laptop joins Wi-Fi and asks for an IP, mask, gateway and DNS server. | DHCP, UDP 67/68 |
| 2 | Find the gateway | The laptop works out that google.com is not on its subnet, so it ARPs for the gateway's MAC. | ARP |
| 3 | Find the IP | The laptop asks its DNS server for the IP of google.com. | DNS, UDP 53 |
| 4 | Connect | The laptop opens a connection to that IP on port 443: SYN, SYN-ACK, ACK. | TCP, port 443 |
| 5 | Secure it | The browser and server agree encryption keys. | TLS |
| 6 | Ask for the page | The browser sends the request and gets the page. | HTTPS |

Which layer is each one:

| Protocol | Layer |
|---|---|
| ARP | Layer 2 and 3. Finds a MAC on the local network. |
| DHCP, DNS | Layer 7 protocols that run over UDP at Layer 4. |
| TCP | Layer 4. Connects to the right program with the handshake. |

If one step breaks:

| Symptom | Likely broken step |
|---|---|
| Address starts with 169.254 | DHCP failed |
| I can ping 8.8.8.8 but not google.com | DNS |
| I cannot even ping the gateway | Wi-Fi, DHCP gave the wrong details, or ARP is failing |
| I reach the server, but the connection never opens | TCP: a firewall, or the service is down |

## 9. Lab: my own DHCP, ARP and DNS

### Part 1: DHCP details (`ipconfig /all`)

| Item | Result |
|---|---|
| DHCP server | 10.10.10.10 |
| DNS server | 10.10.10.10 |
| Lease obtained | Wednesday, 25 November 2026 21:35:27 |
| Lease expires | Thursday, 26 November 2026 23:55:22 |
| Lease length | about 26 hours and 20 minutes |

- My router is the DHCP server, the DNS server and the gateway, all at 10.10.10.10.
- Lease Obtained shows when I last got or renewed the address.

### Part 2: ARP cache (`arp -a`)

```
10.10.10.10     48-a9-8a-xx-xx-xx     dynamic
10.10.15.255    ff-ff-ff-ff-ff-ff     static
```

- The first line is my gateway and its MAC. I hid the last three pairs.
- The second line is the **broadcast address of my subnet**. It is the same 10.10.15.255 I calculated on Day 2 for 10.10.8.0/21. A broadcast address always maps to `ff-ff-ff-ff-ff-ff`.

### Part 3: DNS (`nslookup`)

`nslookup google.com` and `nslookup -type=MX gmail.com` both answered from:

```
Server:  router.lan
Address: 10.10.10.10
```

So my DNS server at 10.10.10.10 has the name **router.lan**, which nslookup found with a PTR lookup first.

MX result for gmail.com (a **non-authoritative answer**, meaning my resolver answered it from its cache and not from Google's own servers):

```
gmail.com   MX preference = 5,  mail exchanger = gmail-smtp-in.l.google.com
gmail.com   MX preference = 10, mail exchanger = alt1.gmail-smtp-in.l.google.com
gmail.com   MX preference = 20, mail exchanger = alt2.gmail-smtp-in.l.google.com
gmail.com   MX preference = 30, mail exchanger = alt3.gmail-smtp-in.l.google.com
gmail.com   MX preference = 40, mail exchanger = alt4.gmail-smtp-in.l.google.com
```

The **lowest preference number is tried first**. If the mail server with preference 5 is down, senders try 10, then 20, and so on.

### Part 4: DNS cache (`ipconfig /displaydns`, Administrator)

My cache had many entries, so I only kept a few examples here. The rest show my browsing, which I do not need in a public repo.

| Name | Record type | Answer | TTL |
|---|---|---|---|
| fonts.gstatic.com | A (type 1) | 192.178.54.131 | 105 seconds |
| c.pki.goog | CNAME (type 5) | pki-goog.l.google.com, which has an A record 142.251.216.67 | 58 seconds |
| stun.cloudflare.com | AAAA (type 28) | an IPv6 address | 5,841 seconds |

What I learned from it:

- The record type shows as a number: **1 = A, 5 = CNAME, 12 = PTR, 28 = AAAA**.
- A CNAME points to another name, and that name then has its own A record.
- One name can have **many A records** (a big site returned about a dozen addresses). The server spreads the traffic.
- Big sites use very **short TTLs** (under a minute) so they can change addresses quickly. Local names on my own machine can have TTLs of days.
- The cache also held local names added by Docker. Those are not from the internet.

### Part 5: ARP and DHCP in Wireshark

I captured my Wi-Fi for about 9.5 seconds (promiscuous mode off). The capture held 227 packets: **89 ARP packets**, **2 DHCP packets** and 136 other IP packets.

**ARP**

- Every one of the 89 ARP packets was an **ARP request**, sent to the broadcast address `ff:ff:ff:ff:ff:ff`. I saw **no ARP replies**. A reply goes back to one device only, so it never reaches my laptop. That matches the rule: **a request is a broadcast, a reply is not**.
- 69 of the 89 requests were the same question: **"Who has 10.10.12.240?"**, asked by **10 different devices**, again and again over the whole capture. Nobody's reply was visible to me.
- 10.10.12.240 sits inside my own /21 subnet (10.10.8.0 to 10.10.15.255), so devices ARP for it directly instead of using the gateway.
- The gateway 10.10.10.10 also asked "Who has 10.10.10.161?", and other devices asked about a few more addresses.
- My own laptop (10.10.10.238) did not appear. It already had its entries cached, so it had nothing to ask.
- What this suggests: many devices keep looking for one address, so that device is probably **offline or gone**, and the requests repeat until it answers. A SOC question would be: is 10.10.12.240 a known device that is down, or an address nobody owns?

**DHCP**

- Both DHCP packets were a **Request** (not a full DORA), sent from `0.0.0.0` to `255.255.255.255`, UDP **port 68 to port 67**.
- The source is 0.0.0.0 because the sender has **no address yet**, and the destination is a broadcast because it does not know the server's address.
- They were another device on the network, not mine. It asked to keep a particular address and sent the request **twice, about 1.2 seconds apart**, which means no ACK came back in time, so it asked again.
- A Request without a Discover before it is a device that **already had an address** and is checking whether it can still use it, for example after rejoining Wi-Fi.
- I did not see an Offer or an ACK, because those replies were not sent to me.

I did not commit the `.cap` files. They hold other people's device names and MAC addresses, and the repo is public. Only the summary above is committed.

## 10. Mistakes I made and what fixed them

| Mistake | Fix |
|---|---|
| Said DNS uses TCP port 53 because it cannot afford to drop packets | DNS uses **UDP** port 53. The client asks again if a packet is lost. TCP is only for big answers and zone transfers. |
| Ran `ipconfig /displaydns` in a normal Command Prompt | It needs an **Administrator** Command Prompt ("requires elevation"). |
| Wrote the DHCP offer as 10.10.10.228 | My address is 10.10.10.**238**. Reread every address before committing. |
| Several spelling slips (cash, replay, generated algorithm, command like) | Cache, reply, domain generation algorithm, command and control. |
| Wrote `nslookup -type.MX` | It is `nslookup -type=MX`. |
| Saved the same capture twice (`ARP.cap` and `dhcp.cap` were identical, 227 packets each) | Filter first with `arp` or `dhcp`, then **File > Export Specified Packets > Displayed**. |

## 11. Quick reference

- DHCP: **Discover, Offer, Request, Acknowledge**. Server UDP 67, client UDP 68. The lease renews at 50%.
- ARP: **"Who has this IP?"** is a broadcast, the reply is back to one device. Only works inside one subnet.
- DNS: names to IPs. UDP 53 normally, TCP 53 for big answers and zone transfers. Record types: A, AAAA, CNAME, MX, NS, PTR, TXT.
- DoH hides DNS inside HTTPS on port 443, so port 53 logs miss it.
- A SOC uses the DHCP log to turn an **IP and a time** into a **MAC**, and then into a device and an owner.
- Web visit order: DHCP, ARP, DNS, TCP handshake, TLS, HTTPS.
- Signs of ARP spoofing: gateway MAC changes, two IPs with one MAC, many unrequested ARP replies.
- Commands: `ipconfig /all`, `arp -a`, `nslookup`, `ipconfig /displaydns` (Administrator).
